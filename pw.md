_(The `pw` CLI code can be found [here](../blob/master/cli/main.js).)_

## Name

`pw` - Command-line interface for remote encrypted password storage.

## Synopsis

[`pw`](#name) _[`COMMAND`](#commands)_ [[`--certificate`](#global-flags)=_`CERTIFICATE`_] [[`--certificate-authority`](#global-flags)=_`CERTIFICATE_AUTHORITY`_] [[`--configuration`](#global-flags)=_`CONFIGURATION`_] [[`--key`](#global-flags)=_`KEY`_] [[`--no-colors`](#global-flags)] [[`--one`](#global-flags)] [[`--yes`](#global-flags)]

## Description

The `pw` CLI manages authentication and interaction with the [Passwords API](./Passwords-API).

## Global Flags

`--certificate`=_`CERTIFICATE`_

Location of the certificate to use for encryption and remote client authentication. If not specified, the certificate location is determined by reading the configuration file.

`--certificate-authority`=_`CERTIFICATE_AUTHORITY`_ 

Location of the certificate authority chain for remote server authentication. If not specified, the certificate authority chain location is determined by reading the configuration file.

`--configuration`=_`CONFIGURATION`_

Location of the configuration file. If not specified, the default configuration is `~/.pw/.pwrc`.

`--key`=_`KEY`_

Location of the key to use for decryption. If not specified, the key location is determined by reading the configuration file.

`--no-colors`

Do not use colors in the console output.

`--one`

Only display the first result.

`--yes`

Automatic `yes` to prompts; assume `yes` as answer to all prompts and run non-interactively.

## Commands

_`COMMAND`_ is one of the following:

[`init`](./pw-init)

Initialize or reinitialize `pw`.

[`create`](./pw-create)

Create account resources.

[`delete`](./pw-delete)

Delete account resources.

[`list`](./pw-list)

List account resources.

[`set-password`](./pw-set‐password)

Set password for account resources.

[`set-username`](./pw-set‐username)

Set username for account resources.