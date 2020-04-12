REST API for remote encrypted password storage.

_(The REST API code can be found [here](../blob/master/api/main.js).)_

## Service: `api.passwords.durfee.io`

The Passwords API is provided by this service. It is recommended to use the provided [command-line interface](./pw). If your application needs to call this service using your own libraries, you should use the following information when making the API requests.

Note: If you use this service directly, you are responsible for managing password encryption. This service assumes provided information is already encrypted.

### Service Endpoint

The service endpoint is the base URL that specifies the network address of the API service. This service has the following endpoint and all URIs below are relative to this service endpoint:

```
https://api.passwords.durfee.io
```

## REST Resource: [`accounts`](./REST-Resource:-accounts)

| Methods |   |
|:--|---|
| [`delete`](./Method:-accounts.delete) | `DELETE /accounts/{resourceId}` <br><br> Deletes the specified account resource. |
| [`get`](./Method:-accounts.get) | `GET /accounts/{resourceId}` <br><br> Returns the specified account resource. |
| [`insert`](./Method:-accounts.insert) | `POST /accounts` <br><br> Creates an account resource using the data included in the request. |
| [`list`](./Method:-accounts.list) | `GET /accounts` <br><br> Retrieves the list of account resources. |
| [`setPassword`](./Method:-accounts.setPassword) | `POST /accounts/{resourceId}/setPassword` <br><br> Sets an account resource's password. |
| [`setUsername`](./Method:-accounts.setUsernane) | `POST /accounts/{resourceId}/setUsername` <br><br> Sets an account resource's username. |