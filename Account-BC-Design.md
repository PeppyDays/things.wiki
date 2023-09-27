## Naive Requirements

- A user can sign in one of the roles: member or admin
- Identity aggregate issues and validate JWT token that also maintains roles
- Basic functionalities - sign up, sign in and sign out are required, and sign in is established by emails and password
- When entering my page, the user's information should be shown as follows
  - Name, birth year, email, preferred locale, role

## Ubiquitous Language and Specific Policy

`User` is everyone who uses this service regardless of the purpose. `User` has roles - `Member` and `Administrator`. `Member` means someone who signs up to use the system from the outside, and `Administrator` means someone who operates and develops the system. A `User` can have one or two roles, but only one can be chosen when signing in with an e-mail and password.

`Identity` is something that can prove who the requestor is. We'll use JWT, and the payload should have the role that a user chooses when signing in.

When requesting `Sign Up`, the user must provide this information: e-mail, password, name, birth year and preferred locale (country + language). E-mail is a key for `Sign in`, so it should be unique. The role is pre-defined as ' Member ' with the public `Sign Up` API. The password must be encrypted securely.

When requesting `Sign In`, the user must provide e-mail and password information. When the password matches, our system responds with two JWT tokens: access token (with the role in the claim) and refresh token. The refresh token is persisted to detect refresh token reuse.

When requesting `Sign Out`, the user's refresh token is removed.

## Sequence Diagram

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
    Identity ->>+ Database: Persist identity
    Database ->>- Identity: OK
    Identity ->>- User: OK
    User ->>+ Database: Persist user
    Database ->>- User: OK
    User ->>- Client: OK
```