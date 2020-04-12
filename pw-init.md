## Name

`pw init` - Initialize or reinitialize `pw`.

_(The `pw init` CLI command handler code can be found [here](../blob/master/cli/main.js#L568).)_

## Synopsis

[`pw`](./pw) [`init`](#name) [[_`PW_WIDE_FLAGS`_](#pw-wide-flags)]

## Description

`pw init` initializes or reinitializes the `pw` configuration by registering the user and creating authenticated certificates. 

This is an interactive command requiring email verification from the certificate authority.

## `pw` Wide Flags

These flags are available to all commands: [`--certificate`](./pw#global-flags), [`--certificate-authority`](./pw#global-flags), [`--configuration`](./pw#global-flags), [`--key`](./pw#global-flags), [`--no-colors`](./pw#global-flags), [`--one`](./pw#global-flags), and [`--yes`](./pw#global-flags). Unlike most other commands, however, the [`--certificate`](./pw#global-flags), [`--certificate-authority`](./pw#global-flags), [`--configuration`](./pw#global-flags), and [`--key`](./pw#global-flags) flags are _output locations_ instead of _input locations_.

## Example

```
pw init
```