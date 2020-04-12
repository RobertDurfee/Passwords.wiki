_(The REST `accounts` resource code can be found [here](../blob/master/api/main.js#L124).)_

## Resource: `account`

Represents an account resource.

An account resource includes the encrypted login information for a provided website. It also includes the necessary information for a client to decrypt that login information.

```
{
    "id": string,
    "createdTimestamp": string,
    "modifiedTimestamp": string,
    "accessedTimestamp": string,
    "key": string,
    "iv": string,
    "domainName": string,
    "username": string,
    "password": string
}
```

| Fields |   |
|:--|---|
| `id` | `string` <br><br> The unique identifier for the account resource. This identifier is defined by the server. |
| `createdTimestamp` | `string` <br><br> The time when the account resource was first created. |
| `modifiedTimestamp` | `string` <br><br> The time when the account resource was last modified. |
| `accessedTimestamp` | `string` <br><br> The time when the account resource was last accessed. |
| `key` | `string` <br><br> The AES encryption key used to encrypt the password field. This field is encrypted using the user's public key. |
| `iv` | `string` <br><br> The AES initialization vector used to encrypt the password field. |
| `domainName` | `string` <br><br> The domain name for the account resource. |
| `username` | `string` <br><br> The username for the account resource. |
| `password` | `string` <br><br> The password for the account resource. This field is encrypted using the AES encryption key in the `key` field. |

| Methods |   |
|:--|---|
| [`delete`](./Method:-accounts.delete) | Deletes the specified account resource. |
| [`get`](./Method:-accounts.get) | Returns the specified account resource. |
| [`insert`](./Method:-accounts.insert) | Creates an account resource using the data included in the request. |
| [`list`](./Method:-accounts.list) | Retrieves the list of account resources. |
| [`setPassword`](./Method:-accounts.setPassword) | Sets an account resource's password. |
| [`setUsername`](./Method:-accounts.setUsername) | Sets an account resource's username. |