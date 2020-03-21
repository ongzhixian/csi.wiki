# Road map for development

We are going to develop

1. Class libraries
2. Applications that consumes developed class libraries

## Class libraries

Topics for class libraries

1. Authentication

### Authentication

Under the topic of authentication, we now know we have the following 2 types of authentication schemes:

1. Username-password

This is the most widely seen authentication method where user would enter a username and password as their credentials for authentication.

2. Token

This is the other widely used method where user submit a token as their credentials for authentication. More commonly use when accessing an API.

#### Algorithm

The goal of authentication seeks to answer the following question:

    Is user-provide credentials same as the credentials stored in system?

#### Components

1. Credentials
2. Credentials Store

We already identified that we have 2 forms of authentication credentials format.
1 consisting of a username-password pair, the other simply a token.

We want to standardized a structure that can represent these formats that is extensible for other formats that may come.

```csharp
enum CredentialType
{
    UsernamePassword,
    JsonWebToken
}
```

```csharp

```

```csharp asd
interface ICredentials
```




## Applications

1. LookMeUp

This is a secrets providing web API.
