## Context

Rust provides traits instead of interfaces. Both look similar, but the abstraction and dependency inversion approach differs. I'm new to Rust, so I researched how commands and events based on domain-driven design can be implemented and tried to find a proper way for this example project.

## Implementation

### Pure Implementation

I could implement commands and events by `enum` or `struct` purely. [This code](https://github.com/alexislozano/pokedex/blob/master/src/domain/create_pokemon.rs) shows how it works. The author structured source code based on vertical slicing architecture. A single file has all the things (command, event, executor, handler and test) and doesn't depend on any other crates of core implementation.

For example, `create_pokemon.rs` has a command (named request) and its response.

```rust
pub struct Request {
    pub number: u16,
    pub name: String,
    pub types: Vec<String>,
}

pub struct Response {
    pub number: u16,
    pub name: String,
    pub types: Vec<String>,
}
```

The command's executor is located in the same place.

```rust
pub fn execute(repo: Arc<dyn Repository>, req: Request) -> Result<Response, Error> {
    match (
        PokemonNumber::try_from(req.number),
        PokemonName::try_from(req.name),
        PokemonTypes::try_from(req.types),
    ) {
        todo!();
    }
}
```

This is very clean, neat and easy to start. However, it could break DDD rules easily according to who writes the code. As a result, each use case could be a small ball of mud. I want to create primary constraints to keep all things well-structured.

### Commands and Events in Enum, Executors in Aggregate

I found this in an external crate named [cqrs-es](https://docs.rs/cqrs-es/latest/cqrs_es/). This crate provides all required backbone for CQRS and ES by giving an `Aggregate` trait. (I don't mean I would use this crate. I don't want to use third-party external crates in my domain layer.)

Here are snippets of how to use it. The `Aggregate` trait has a frame holding command and event type and provides an interface to handle the commands and events.

```rust
pub enum BankAccountCommand {
    OpenAccount { account_id: String },
    DepositMoney { amount: f64 },
    // ..
}

pub enum BankAccountEvent {
    AccountOpened {
        account_id: String,
    },
    CustomerDepositedMoney {
        amount: f64,
        balance: f64,
    },
    // ..
}

pub struct BankAccount {
    opened: bool,
    balance: f64,
}

impl Aggregate for BankAccount {
    type Command = BankAccountCommand;
    type Event = BankAccountEvent;
    type Error = BankAccountError;
    type Services = BankAccountServices;

    async fn handle(
        &self,
        command: Self::Command,
        services: &Self::Services,
    ) -> Result<Vec<Self::Event>, Self::Error> {
        match command {
            BankAccountCommand::DepositMoney { amount } => {
                let balance = self.balance + amount;
                Ok(vec![BankAccountEvent::CustomerDepositedMoney {
                    amount: amount,
                    balance: balance,
                }])
            }
            BankAccountCommand::WithdrawMoney { amount } => {
                let balance = self.balance - amount;
                if balance < 0_f64 {
                    return Err(BankAccountError("funds not available".to_string()));
                }
                Ok(vec![BankAccountEvent::CustomerWithdrewCash {
                    amount: amount,
                    balance: balance,
                }])
            }
            _ => Ok(vec![]),
        }
    }

    fn apply(&mut self, event: Self::Event) {
        match event {
            BankAccountEvent::AccountOpened { .. } => self.opened = true,
            BankAccountEvent::CustomerDepositedMoney { amount: _, balance } => {
                self.balance = balance;
            }
            _ => (),
        }
    }
}
```

I like this approach because it could enforce the same DDD implementations in all places and simplify the aggregate's behaviour.

But I found some disadvantages. Firstly, commands are gathered in an `enum`, which means I have to do extra work to validate while building commands. For example, I have a `DepositMoney` command and assume that the `amount` property should have a value larger than 0. I should make an extra `struct` and link it into `enum` to do that.

```rust
#[derive(Debug)]
enum CommandError {
    Validation,
    Unknown,
}

#[derive(Debug)]
struct DepositMoney {
    account_id: String,
    amount: u32,
}

impl DepositMoney {
    fn new(account_id: String, amount: u32) -> Result<Self, CommandError> {
        if amount <= 0 {
            return Err(CommandError::Validation);
        }

        Ok(Self { account_id, amount })
    }
}

#[derive(Debug)]
enum Command {
    DepositMoney(DepositMoney),
    WithdrawMoney { account_id: String, amount: u32 },
}

fn main() {
    let deposit_money_command = DepositMoney::new("hello".to_string(), 0).unwrap();
    let command_1 = Command::DepositMoney(deposit_money_command);

    let command_2 = Command::WithdrawMoney {
        account_id: "hi".to_string(),
        amount: 0,
    };

    dbg!(command_1);
    dbg!(command_2);
}
```

The second disadvantage is similar to the first one. I have to implement command execution login in a single method (called `fn handle` in the example code). This limitation blocks implementing vertical slicing.

### Command and Event Trait, Executors for each Command in Aggregate

I found this in one of the CQRS and ES implementation codes [here](https://github.com/Freyskeyd/chekov/tree/master). It looks like this crate forked [cqrs-es](https://docs.rs/cqrs-es/latest/cqrs_es/) and modified to the author's taste. This crate provides skeleton traits for command, event and aggregate as follows.

```rust
pub trait Event: Send + Sync + Clone {}

pub trait EventApplier<E> {
    fn apply(&mut self, event: &E) -> Result<(), EventApplierError>;
}

pub enum EventApplierError {
    Unknown,
}

pub trait Command: Send + Sync {
    type Identifier;
    type Event: Event;

    fn get_identifier(&self) -> Self::Identifier;
}

pub trait CommandExecutor<T: Command>: Aggregate {
    fn execute(state: &Self, command: T) -> Result<Vec<T::Event>, CommandExecutorError>;
}

pub trait Aggregate {
    type Identifier;

    fn get_identifier(&self) -> Self::Identifier;
}
```

And I could implement command and its executors in an aggregate as follows.

```rust
pub enum AccountStatus {
    Initialised,
    Active,
    Deleted,
}

#[derive(Debug)]
pub struct Account {
    pub account_id: Uuid,
    pub name: String,
    pub status: AccountStatus,
}

impl Aggregate for Account {
    type Identifier = Uuid;

    fn get_identifier(&self) -> Self::Identifier {
        self.account_id
    }
}

pub struct DeleteAccount {
    pub account_id: Uuid,
}

impl Command for DeleteAccount {
    type Identifier = Uuid;
    type Event = AccountDeleted;

    fn get_identifier(&self) -> Self::Identifier {
        self.account_id
    }
}

pub struct AccountDeleted {
    pub account_id: Uuid,
}

impl Event for AccountDeleted {}

impl CommandExecutor<DeleteAccount> for Account {
    fn execute(
        _state: &Self,
        command: DeleteAccount,
    ) -> Result<Vec<AccountDeleted>, CommandExecutorError> {
        Ok(vec![AccountDeleted {
            account_id: command.account_id,
        }])
    }
}

impl EventApplier<AccountDeleted> for Account {
    fn apply(&mut self, _event: &AccountDeleted) -> Result<(), crate::frame::EventApplierError> {
        self.status = AccountStatus::Deleted;
        Ok(())
    }
}
```

Commands are defined in a different struct and should be implemented in the `Command` trait. Aggregate should implement `CommandExecutor<C>` for each command. This looks verbose but eliminates the two disadvantages of the previous approach. I could validate while building commands because commands are implemented in a separate struct. I could locate command and executor implementation for vertical slicing if I want to do that.

Commands are executed like this. The previous approach executes a command from the aggregate instance method, which is slightly different.

```rust
let account = Account::default();
Account::execute(&account, command);
```

## Conclusion

I'm still not sure which way executing a command is better. Both work very well, but this is a conceptual and theoretical issue .. 

```rust
// the second approach
account.execute(command);

// the third approach
Account::execute(&account, command);
```

I like the third approach's other aspects, so I'll do with it.

## Fixing Notes #1

I wanted to make an internal crate for governing aggregate, command and event structure. The reason was that I would expect the meta-programming design would be helpful to implement CQRS and ES later.

I struggled for several days and couldn't find a suitable design due to the Rust's trait characteristic. The method I want to achieve looks like this.

- Aggregate trait for all root aggregate implementation
- Command trait for all command implementation
- Event trait for all event implementation
- Aggregate has `pending_events` that has events generated during handling a command
  - This is impossible because Rust doesn't have an inheritance
- The `pending_events` should be the implementation of the event trait, so the aggregate trait should have the implementation of the event trait
  - This is impossible because Rust doesn't allow traits to be used in a definition of trait for now

The third option I chose firstly depends on the trait in trait, which is too complex or impossible for me. So, I'll try with the second option. The second option at least uses `enum` for commands and events, which means there is no need to implement trait of trait.