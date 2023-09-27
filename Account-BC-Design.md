## Naive Requirements

- A user can sign in one of the roles: member or admin
- Identity aggregate issues and validate JWT token that also maintains roles
- Basic functionalities - sign up, sign in and sign out are required, and sign in is established by emails and password
- When entering my page, the user's information should be shown as follows
  - Name, birth year, email, preferred locale, role

## Ubiquitous Language and Specific Policy

`User` is everyone who uses this service regardless of the purpose. `User` has roles - `Member` and `Administrator`. `Member` means someone who signs up to use the system from the outside, and `Administrator` means someone who operates and develops the system. A `User` can have one or two roles, but only one can be chosen when signing in with an e-mail and password.

`Identity` is something that can prove who the requestor is. We'll use JWT, and the payload should have the role that a user chooses when signing in.

When requesting `Sign Up`, the user must provide this information: e-mail, password, name, birth year and preferred locale (country + language). E-mail is a key for `Sign in`, so it should be unique. The role is pre-defined as `Member` with the public `Sign Up` API. The password must be encrypted securely.

The user must provide e-mail and password information when requesting `Sign In`. When the password matches, our system responds with two JWT tokens: access token (with the role in the claim) and refresh token. The refresh token is persisted to detect refresh token reuse.

The user's refresh token is removed when requesting `Sign Out`.

## Sequence Diagram

If I were to design in the real world, I would use [DDD Crew's Bounded Context Canvas](https://github.com/ddd-crew/bounded-context-canvas) to dive deep. This is an examination for me so I will skip it. 

### Sign Up

This diagram illustrates the happy path of signing up.

```mermaid
sequenceDiagram
    actor Client
    participant User
    participant Identity
    participant Database

    Client ->>+ User: POST /account/user/signup-with-credential
    User ->> User: Validate
    User ->>+ Identity: POST /account/identity/register
    Identity ->> Database: Persist identity
    Identity ->>- User: OK
    User ->> Database: Persist user
    User ->>- Client: OK
```

If we want to use event sourcing for User aggregate (and not needed for Identity aggregate), the most straightforward flow could be like the one below.

```mermaid
sequenceDiagram
    actor Client
    participant User
    participant Identity
    participant Database
    participant Message Bus

    Client ->>+ User: POST /account/user/signup-with-credential
    User ->> User: Validate
    par Event Store
        User ->> Database: Persist<br>user is signed up event
        User ->> Message Bus: Emit<br>user is signed up event
    end
    User ->>- Client: OK

    Message Bus ->> Identity: Consume<br>user is signed up event
    Identity ->> Identity: Validate
    Identity ->> Identity: Register<br>identity
    par Event Store
        Identity ->> Database: Persist<br>identity
        Identity ->> Message Bus: Emit<br>identity registered event
    end

    Message Bus ->> User: Consume<br>identity registered event
    User ->> User: Validate
    par Event Store
        User ->> Database: Persiste<br>user is identified event
        User ->> Message Bus: Emit<br>user is identified event
    end
```

For its simplicity, let me try with the first scenario.