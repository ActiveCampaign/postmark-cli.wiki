Each command requires an [account or server token](https://postmarkapp.com/support/article/1008-what-are-the-account-and-server-api-tokens) depending on the level of access required.

You can authenticate by adding your token to the `POSTMARK_SERVER_TOKEN` or `POSTMARK_ACCOUNT_TOKEN` environment variables. If an environment variable is not supplied, you will be prompted for your token after running the command:

<img src="https://raw.githubusercontent.com/wildbit/postmark-cli/master/media/token-prompt.png" width="100%" style="max-width: 930px;">