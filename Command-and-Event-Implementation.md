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

But I found some disadvantages. Firstly, commands are gathered in an `enum`, which means I have to do extra work to validate while building commands. For example, I have a `DepositMoney` command, and assume that `amount` property should have a value larger than 0. To do that, I should make an extra `struct` and link it into `enum` as follows.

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