Command-line interface for remote encrypted password storage.

## Global Options

| Options |   |
|:--|---|
| [`certificate`](./Option:-certificate) | `--certificate <certificate>` <br><br> Location of certificate to use for encryption and remote authentication. |
| [`certificate-authority`](./Option:-certificate-authority) | `--certificate-authority <certificateAuthority>` <br><br> Location of certificate authority chain to validate remote connection. |
| [`configuration`](./Option:-configuration) | `--configuration <configuration>` <br><br> Location of the configuration file. |
| [`key`](./Option:-key) | `--key <key>` <br><br> Location of key to use for decryption and remote authentication. |
| [`no-colors`](./Option:-no‐colors) | `--no-colors` <br><br> Do not use colors in the console output. |
| [`one`](./Option:-one) | `--one` <br><br> Only display the first result.  |
| [`yes`](./Option:-yes) | `--yes` <br><br> Automatic yes to prompts; assume `yes` as answer to all prompts and run non-interactively. |

## Global Commands

| Commands |   |
|:--|---|
| [`delete`](./Command:-delete) | `delete [options]` <br><br> Delete account resources matching the provided options. |
| [`get`](./Command:-get) | `get [options]` <br><br> Return account resources matching the provided options.|
| [`insert`](./Command:-insert) | `insert [options] <domainName> <username> <password>` <br><br> Create an account resource using the provided data. |
| [`set-password`](./Command:-set‐password) | `set-password [options] <password>` <br><br> Set the password for account resources matching the provided options. |
| [`set-username`](./Command:-set‐username) | `set-username [options] <username>` <br><br> Set the username for account resources matching the provided options. |
