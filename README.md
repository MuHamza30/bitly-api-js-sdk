
# Getting Started with Bitly API

## Introduction

Bitly's Postman Collection was last updated 5/01/22. Please visit our Developer Docs for the most up-to-date information: [https://dev.bitly.com/](https://dev.bitly.com/)

Contact Support:  
[https://bitly.is/API-support](https://bitly.is/API-support)

## Install the Package

Run the following command from your project directory to install the package from npm:

```bash
npm install bitly-api-sdk@1.0.0
```

For additional package details, see the [Npm page for the bitly-api-sdk@1.0.0 npm](https://www.npmjs.com/package/bitly-api-sdk/v/1.0.0).

## Test the SDK

To validate the functionality of this SDK, you can execute all tests located in the `test` directory. This SDK utilizes `Jest` as both the testing framework and test runner.

To run the tests, navigate to the root directory of the SDK and execute the following command:

```bash
npm run test
```

Or you can also run tests with coverage report:

```bash
npm run test:coverage
```

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| bearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The credential object for bearerAuth |

The API client can be initialized as follows:

```ts
import { Client, Environment } from 'bitly-api-sdk';

const client = new Client({
  bearerAuthCredentials: {
    accessToken: 'AccessToken'
  },
  timeout: 0,
  environment: Environment.Production,
});
```

## Authorization

This API uses the following authentication schemes.

* [`bearer (OAuth 2 Bearer token)`](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Organizationguid](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/organizationguid.md)
* [Campaignguid](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/campaignguid.md)
* [Groupguid](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/groupguid.md)
* [Webhookguid](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/webhookguid.md)
* [Custombitlink](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/custombitlink.md)
* [Custombitlinks](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/custombitlinks.md)
* [Channelguid](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/channelguid.md)
* [Organizations](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/organizations.md)
* [Campaigns](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/campaigns.md)
* [Preferences](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/preferences.md)
* [Bitlinks](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/bitlinks.md)
* [Groups](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/groups.md)
* [Clicks](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/clicks.md)
* [Bitlink](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/bitlink.md)
* [Webhooks](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/webhooks.md)
* [User](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/user.md)
* [Channels](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/channels.md)
* [Misc](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/controllers/misc.md)

## SDK Infrastructure

### Configuration

* [HttpClientOptions](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/http-client-options.md)
* [RetryConfiguration](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/retry-configuration.md)
* [ProxySettings](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/proxy-settings.md)

### HTTP

* [HttpRequest](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/http-request.md)

### Utilities

* [ApiResponse](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/api-response.md)
* [ApiError](https://www.github.com/MuHamza30/bitly-api-js-sdk/tree/1.0.0/doc/api-error.md)

