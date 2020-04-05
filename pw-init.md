## Name

`pw init` - Initialize or reinitialize `pw`.

## Synopsis

[`pw`](./pw) [`init`](#name) [_`USERNAME`_](#positional-arguments) [[_`PW_WIDE_FLAGS`_](#pw-wide-flags)]

## Description

`pw init` initializes or reinitializes the `pw` configuration by registering the user and creating authenticated certificates.

## Positional Arguments

_`USERNAME`_

The username for the newly initialized user. Ideally, this should be a complete email address for uniqueness, but this is not necessary.

## `pw` Wide Flags

These flags are available to all commands: [`--certificate`](./pw#global-flags), [`--certificate-authority`](./pw#global-flags), [`--configuration`](./pw#global-flags), [`--key`](./pw#global-flags), [`--no-colors`](./pw#global-flags), [`--one`](./pw#global-flags), and [`--yes`](./pw#global-flags). Unlike most other commands, however, the [`--certificate`](./pw#global-flags), [`--certificate-authority`](./pw#global-flags), [`--configuration`](./pw#global-flags), and [`--key`](./pw#global-flags) flags are _output locations_ instead of _input locations_.

## Example

```
pw init robert@durfee.io
```