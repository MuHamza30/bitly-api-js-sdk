
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | `Environment` | The API environment. <br> **Default: `Environment.Production`** |
| timeout | `number` | Timeout for API calls.<br>*Default*: `0` |
| httpClientOptions | [`Partial<HttpClientOptions>`](../doc/http-client-options.md) | Stable configurable http client options. |
| unstableHttpClientOptions | `any` | Unstable configurable http client options. |
| bearerAuthCredentials | [`BearerAuthCredentials`](auth/oauth-2-bearer-token.md) | The credential object for bearerAuth |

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

## Bitly API Client

The gateway for the SDK. This class acts as a factory for the Controllers and also holds the configuration of the SDK.

## Controllers

| Name | Description |
|  --- | --- |
| organizationGuid | Gets OrganizationGuidController |
| organizations | Gets OrganizationsController |
| campaignGuid | Gets CampaignGuidController |
| campaigns | Gets CampaignsController |
| preferences | Gets PreferencesController |
| bitlinks | Gets BitlinksController |
| groupGuid | Gets GroupGuidController |
| groups | Gets GroupsController |
| clicks | Gets ClicksController |
| bitlink | Gets BitlinkController |
| webhookGuid | Gets WebhookGuidController |
| webhooks | Gets WebhooksController |
| customBitlink | Gets CustomBitlinkController |
| customBitlinks | Gets CustomBitlinksController |
| user | Gets UserController |
| channelGuid | Gets ChannelGuidController |
| channels | Gets ChannelsController |
| misc | Gets MiscController |

