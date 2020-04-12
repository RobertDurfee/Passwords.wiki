## Name

`pw set-password` - sets the password for account resources.

_(The `pw set-password` CLI command handler code can be found [here](../blob/master/cli/main.js#L491).)_

## Synopsis

[`pw`](./pw) [`set-password`](#name) [_`PASSWORD`_](#positional-arguments) [[`--domain-name`](#flags)=_`DOMAIN_NAME`_] [[`--domain-name-ends-with`](#flags)=_`DOMAIN_NAME_SUFFIX`_] [[`--domain-name-contains`](#flags)=_`DOMAIN_NAME_PATTERN`_] [[`--username`](#flags)=_`USERNAME`_] [[`--username-starts-with`](#flags)=_`USERNAME_PREFIX`_] [[`--username-contains`](#flags)=_`USERNAME_PATTERN`_] [[`--created-at`](#flags)=_`CREATED_AT`_] [[`--created-before`](#flags)=_`CREATED_BEFORE`_] [[`--created-after`](#flags)=_`CREATED_AFTER`_] [[`--modified-at`](#flags)=_`MODIFIED_AT`_] [[`--modified-before`](#flags)=_`MODIFIED_BEFORE`_] [[`--modified-after`](#flags)=_`MODIFIED_AFTER`_] [[`--accessed-at`](#flags)=_`ACCESSED_AT`_] [[`--accessed-before`](#flags)=_`ACCESSED_BEFORE`_] [[`--accessed-after`](#flags)=_`ACCESSED_AFTER`_] [_[`PW_WIDE_FLAGS`](#pw-wide-flags)_]

## Description

`pw set-password` sets the password of one or more account resources.

## Positional Arguments

_`PASSWORD`_

The new password for the selected account resources.

## Flags

`--domain-name`=_`DOMAIN_NAME`_

Select account resources with domain name _`DOMAIN_NAME`_.

`--domain-name-ends-with`=_`DOMAIN_NAME_SUFFIX`_

Select account resources with domain names ending with _`DOMAIN_NAME_SUFFIX`_.

`--domain-name-contains`=_`DOMAIN_NAME_PATTERN`_

Select account resources with domain names that contain _`DOMAIN_NAME_PATTERN`_.

`--username`=_`USERNAME`_

Select account resources with username _`USERNAME`_.

`--username-starts-with`=_`USERNAME_PREFIX`_

Select account resources with usernames starting with _`USERNAME_PREFIX`_.

`--username-contains`=_`USERNAME_PATTERN`_

Select account resources with usernames that contain _`USERNAME_PATTERN`_.

`--created-at`=_`CREATED_AT`_

Select account resources created at _`CREATED_AT`_.

`--created-before`=_`CREATED_BEFORE`_

Select account resources created before _`CREATED_BEFORE`_.

`--created-after`=_`CREATED_AFTER`_

Select account resources created after _`CREATED_AFTER`_.

`--modified-at`=_`MODIFIED_AT`_

Select account resources modified at _`MODIFIED_AT`_.

`--modified-before`=_`MODIFIED_BEFORE`_

Select account resources modified before _`MODIFIED_BEFORE`_.

`--modified-after`=_`MODIFIED_AFTER`_

Select account resources modified after _`MODIFIED_AFTER`_.

`--accessed-at`=_`ACCESSED_AT`_

Select account resources accessed at _`ACCESSED_AT`_.

`--accessed-before`=_`ACCESSED_BEFORE`_

Select account resources accessed before _`ACCESSED_BEFORE`_.

`--accessed-after`=_`ACCESSED_AFTER`_

Select account resources accessed after _`ACCESSED_AFTER`_.

## `pw` Wide Flags

These flags are available to all commands: [`--certificate`](./pw#global-flags), [`--certificate-authority`](./pw#global-flags), [`--configuration`](./pw#global-flags), [`--key`](./pw#global-flags), [`--no-colors`](./pw#global-flags), [`--one`](./pw#global-flags), and [`--yes`](./pw#global-flags).

## Example

```
pw set-password examplePassword --domain-name=example.domain.name
```