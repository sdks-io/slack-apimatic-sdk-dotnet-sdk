
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](../README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](../doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](../doc/log-builder.md) | Represents the logging configuration builder for API calls |
| AuthorizationCodeAuth | [`AuthorizationCodeAuth`](auth/oauth-2-authorization-code-grant.md) | The Credentials Setter for OAuth 2 Authorization Code Grant |

The API client can be initialized as follows:

## Code-Based Initialization

```csharp
using Microsoft.Extensions.Logging;
using SlackWebApi.Standard;
using SlackWebApi.Standard.Authentication;
using SlackWebApi.Standard.Models;
using System.Collections.Generic;

namespace ConsoleApp;

SlackWebApiClient client = new SlackWebApiClient.Builder()
    .AuthorizationCodeAuth(
        new AuthorizationCodeAuthModel.Builder(
            "OAuthClientId",
            "OAuthClientSecret",
            "OAuthRedirectUri"
        )
        .OAuthScopes(
            new List<OAuthScope>
            {
                OAuthScope.Admin,
                OAuthScope.AdminAppsread,
            })
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(SlackWebApi.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

## Configuration-Based Initialization

```csharp
using SlackWebApi.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = SlackWebApiClient
    .FromConfiguration(configuration.GetSection("SlackWebApi"));
```

See the [Configuration-Based Initialization](../doc/configuration-based-initialization.md) section for details.

## Slack Web APIClient Class

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

### Controllers

| Name | Description |
|  --- | --- |
| AdminAppsApi | Gets AdminAppsApi. |
| AdminAppsApprovedApi | Gets AdminAppsApprovedApi. |
| AdminAppsRequestsApi | Gets AdminAppsRequestsApi. |
| AdminAppsRestrictedApi | Gets AdminAppsRestrictedApi. |
| AdminConversationsApi | Gets AdminConversationsApi. |
| AdminConversationsEkmApi | Gets AdminConversationsEkmApi. |
| AdminConversationsRestrictAccessApi | Gets AdminConversationsRestrictAccessApi. |
| AdminEmojiApi | Gets AdminEmojiApi. |
| AdminInviteRequestsApi | Gets AdminInviteRequestsApi. |
| AdminInviteRequestsApprovedApi | Gets AdminInviteRequestsApprovedApi. |
| AdminInviteRequestsDeniedApi | Gets AdminInviteRequestsDeniedApi. |
| AdminTeamsAdminsApi | Gets AdminTeamsAdminsApi. |
| AdminTeamsApi | Gets AdminTeamsApi. |
| AdminTeamsOwnersApi | Gets AdminTeamsOwnersApi. |
| AdminTeamsSettingsApi | Gets AdminTeamsSettingsApi. |
| AdminUsergroupsApi | Gets AdminUsergroupsApi. |
| AdminUsersApi | Gets AdminUsersApi. |
| AdminUsersSessionApi | Gets AdminUsersSessionApi. |
| Api | Gets Api. |
| AppsEventAuthorizationsApi | Gets AppsEventAuthorizationsApi. |
| AppsPermissionsApi | Gets AppsPermissionsApi. |
| AppsPermissionsResourcesApi | Gets AppsPermissionsResourcesApi. |
| AppsPermissionsScopesApi | Gets AppsPermissionsScopesApi. |
| AppsPermissionsUsersApi | Gets AppsPermissionsUsersApi. |
| AppsApi | Gets AppsApi. |
| AuthApi | Gets AuthApi. |
| BotsApi | Gets BotsApi. |
| CallsApi | Gets CallsApi. |
| CallsParticipantsApi | Gets CallsParticipantsApi. |
| ChatApi | Gets ChatApi. |
| ChatScheduledMessagesApi | Gets ChatScheduledMessagesApi. |
| ConversationsApi | Gets ConversationsApi. |
| DialogApi | Gets DialogApi. |
| DndApi | Gets DndApi. |
| EmojiApi | Gets EmojiApi. |
| FilesCommentsApi | Gets FilesCommentsApi. |
| FilesApi | Gets FilesApi. |
| FilesRemoteApi | Gets FilesRemoteApi. |
| MigrationApi | Gets MigrationApi. |
| OauthApi | Gets OauthApi. |
| OauthV2Api | Gets OauthV2Api. |
| PinsApi | Gets PinsApi. |
| ReactionsApi | Gets ReactionsApi. |
| RemindersApi | Gets RemindersApi. |
| RtmApi | Gets RtmApi. |
| SearchApi | Gets SearchApi. |
| StarsApi | Gets StarsApi. |
| TeamApi | Gets TeamApi. |
| TeamProfileApi | Gets TeamProfileApi. |
| UsergroupsApi | Gets UsergroupsApi. |
| UsergroupsUsersApi | Gets UsergroupsUsersApi. |
| UsersApi | Gets UsersApi. |
| UsersProfileApi | Gets UsersProfileApi. |
| ViewsApi | Gets ViewsApi. |
| WorkflowsApi | Gets WorkflowsApi. |
| OAuthAuthorizationApi | Gets OAuthAuthorizationApi. |

### Properties

| Name | Description | Type |
|  --- | --- | --- |
| HttpClientConfiguration | Gets the configuration of the Http Client associated with this client. | [`IHttpClientConfiguration`](../doc/http-client-configuration.md) |
| Timeout | Http client timeout. | `TimeSpan` |
| Environment | Current API environment. | `Environment` |
| AuthorizationCodeAuth | Gets the credentials to use with AuthorizationCodeAuth. | [`IAuthorizationCodeAuth`](auth/oauth-2-authorization-code-grant.md) |

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `GetBaseUri(Server alias = Server.Default)` | Gets the URL for a particular alias in the current environment and appends it with template parameters. | `string` |
| `ToBuilder()` | Creates an object of the Slack Web APIClient using the values provided for the builder. | `Builder` |

## Slack Web APIClient Builder Class

Class to build instances of Slack Web APIClient.

### Methods

| Name | Description | Return Type |
|  --- | --- | --- |
| `HttpClientConfiguration(Action<`[`HttpClientConfiguration.Builder`](../doc/http-client-configuration-builder.md)`> action)` | Gets the configuration of the Http Client associated with this client. | `Builder` |
| `Timeout(TimeSpan timeout)` | Http client timeout. | `Builder` |
| `Environment(Environment environment)` | Current API environment. | `Builder` |
| `AuthorizationCodeAuth(Action<AuthorizationCodeAuthModel.Builder> action)` | Sets credentials for AuthorizationCodeAuth. | `Builder` |

