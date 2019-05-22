Fetch a list of servers on an account. Authentication is done by [account token](https://github.com/wildbit/postmark-cli/wiki/Authentication).

<img src="https://raw.githubusercontent.com/wildbit/postmark-cli/master/media/servers-list.png" width="100%" style="max-width: 930px;">

### list [options]

```bash
$ postmark servers list [options]

# Options
--count, -c        Number of servers to return                        [number]
--offset, -o       Number of servers to skip                          [number]
--name, -n         Filter servers by name                             [string]
--json, -j         Return server list as JSON                        [boolean]
--show-tokens, -t  Show server tokens with server info               [boolean]
```
