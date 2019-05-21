Before you start using Postmark CLI, you would need a [Postmark](https://postmarkapp.com/) account.

Getting started with [Postmark](https://postmarkapp.com/) in general is very easy. In order to start using full potential of Postmark CLI, you will need to:

* [Signup for a new account](https://account.postmarkapp.com/sign_up)
* Retrieve a **Server API token**, from one of the servers you created in your account
* Retrieve an **Account API token** (optional)
* Create a [sender signature](https://account.postmarkapp.com/signatures/new)

You will need tokens for authentication and sender signatures for sending email.
For example [email command](https://github.com/wildbit/postmark-cli/wiki/email-command) requires *Server API token*, while [server command](https://github.com/wildbit/postmark-cli/wiki/servers-command) requires *Account API token*.

Checkout [authentication](https://github.com/wildbit/postmark-cli/wiki/Authentication) section, to see how the tokens are used in command line interface.

To read more about tokens, check out our [developer docs](https://postmarkapp.com/developer/api/overview#authentication).