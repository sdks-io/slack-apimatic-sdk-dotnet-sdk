# Admin Teams Owners

```csharp
AdminTeamsOwnersApi adminTeamsOwnersApi = client.AdminTeamsOwnersApi;
```

## Class Name

`AdminTeamsOwnersApi`


# Admin Teams Owners List

List all of the owners on a given workspace.

API method documentation: [https://api.slack.com/methods/admin.teams.owners.list](https://api.slack.com/methods/admin.teams.owners.list)

```csharp
AdminTeamsOwnersListAsync(
    string token,
    string teamId,
    int? limit = null,
    string cursor = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `string` | Query, Required | Authentication token. Requires scope: `admin.teams:read` |
| `teamId` | `string` | Query, Required | - |
| `limit` | `int?` | Query, Optional | The maximum number of items to return. Must be between 1 - 1000 both inclusive. |
| `cursor` | `string` | Query, Optional | Set `cursor` to `next_cursor` returned by the previous call to list items in the next page. |

## Requires scope

### slackAuth

`admin.teams:read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DefaultSuccessTemplate](../../doc/models/default-success-template.md).

## Example Usage

```csharp
string token = "token6";
string teamId = "team_id6";
try
{
    ApiResponse<DefaultSuccessTemplate> result = await adminTeamsOwnersApi.AdminTeamsOwnersListAsync(
        token,
        teamId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is DefaultErrorTemplateException)
    {
       // TODO: Handle DefaultErrorTemplateException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| Default | Typical error response | [`DefaultErrorTemplateException`](../../doc/models/default-error-template-exception.md) |

