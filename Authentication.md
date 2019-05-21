Each command requires an [account or server token](https://postmarkapp.com/support/article/1008-what-are-the-account-and-server-api-tokens) depending on the level of access required. 

Tokens can be passed in as environment variables: `POSTMARK_SERVER_TOKEN` and `POSTMARK_ACCOUNT_TOKEN`.

```bash
$ POSTMARK_SERVER_TOKEN=123 email raw [options]

$ POSTMARK_ACCOUNT_TOKEN=123 servers list [options]
```

If a token is not supplied as an environment variable, you will be prompted for the server or account token after running the command.

<img src="https://raw.githubusercontent.com/wildbit/postmark-cli/master/media/token-prompt.png" width="100%" style="max-width: 930px;">