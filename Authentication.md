Authentication
==============

1.1 Overview
------------

Under the topic of authentication, we now know we have the following 2 types of authentication schemes:

1.2 Authentication schemes
--------------------------

We currently identify 2 common ways of authenticating credentials:

1. Username-password
2. Token

#### 1.2.1. Username-password

This is the most widely seen authentication method where user would enter a username and password as their credentials for authentication.

#### 1.2.2. Token

This is the other widely used method where user submit a token as their credentials for authentication. More commonly use when accessing an API.

1.3 Algorithm
-------------

The goal of authentication seeks to answer the following question:

*Are user-provided credentials same as the credentials stored in system?*


1.4 Components
--------------

1. Credentials
2. Credentials Store

We already identified that we have 2 forms of authentication credentials format.
1 consisting of a username-password pair, the other simply a token.

We want to standardized a structure that can represent these formats that is extensible for other formats that may come.

