## Name

`pw create` - Create account resources.

_(The `pw create` CLI command handler code can be found [here](../blob/master/cli/main.js#L478).)_

## Synopsis

[`pw`](./pw) [`create`](#name) _[`DOMAIN_NAME`](#positional-arguments)_ _[`USERNAME`](#positional-arguments)_ _[`PASSWORD`](#positional-arguments)_ [_[`PW_WIDE_FLAGS`](#pw-wide-flags)_]

## Description

`pw create` facilitates the creation of account resources.

## Positional Arguments

_`DOMAIN_NAME`_

Domain name of the account resource to create.

_`USERNAME`_

Username of the account resource to create.

_`PASSWORD`_

Password of the account resource to create.

## `pw` Wide Flags

These flags are available to all commands: [`--certificate`](./pw#global-flags), [`--certificate-authority`](./pw#global-flags), [`--configuration`](./pw#global-flags), [`--key`](./pw#global-flags), [`--no-colors`](./pw#global-flags), [`--one`](./pw#global-flags), and [`--yes`](./pw#global-flags).

## Example

```
pw create example.domain.name exampleUsername examplePassword
```