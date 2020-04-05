## Name

`pw accounts create` - Create account resources.

## Synopsis

[`pw`](./pw) [`accounts`](./pw-accounts) [`create`](#name) _[`DOMAIN_NAME`](#positional-arguments)_ _[`USERNAME`](#positional-arguments)_ _[`PASSWORD`](#positional-arguments)_ [_[`PW_WIDE_FLAGS`](#pw-wide-flags)_]

## Description

`pw accounts create` facilitates the creation of account resources.

## Positional Arguments

_`DOMAIN_NAME`_

Domain name of the account resource to create.

_`USERNAME`_

Username of the account resource to create.

_`PASSWORD`_

Password of the account resource to create.

## `pw` Wide Flags

These flags are available to all commands: [`--certificate`](./pw#global-flags), [`--certificate-authority`](./pw#global-flags), [`--configuration`](./pw#global-flags), [`--key`](./pw#global-flags), [`--no-colors`](./pw#global-flags), [`--one`](./pw#global-flags), and [`--yes`](./pw#global-flags).

## Examples

```
pw accounts create example.domain.name exampleUsername examplePassword
```