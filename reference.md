# Reference
## Link
<details><summary><code>client.Link.ListBulkOps() -> *v3.BulkOpsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ListBulkOpsLinkRequest{
        NextCursor: v3.String(
            "next_cursor",
        ),
        PageSize: v3.Int(
            1,
        ),
    }
client.Link.ListBulkOps(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nextCursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**pageSize:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.BulkImport(request) -> *v3.BulkImportConnectionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BulkImportConnectionsBody{
        Provider: v3.OAuthProvidersOura,
        Connections: []*v3.ConnectionRecipe{
            &v3.ConnectionRecipe{
                UserId: "user_id",
                AccessToken: "access_token",
                RefreshToken: "refresh_token",
                ProviderId: "provider_id",
                ExpiresAt: 1,
            },
        },
    }
client.Link.BulkImport(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `*v3.OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**connections:** `[]*v3.ConnectionRecipe` 
    
</dd>
</dl>

<dl>
<dd>

**waitForCompletion:** `*bool` 


Whether or not the endpoint should wait for the Bulk Op to complete before responding.

When `wait_for_completion` is enabled, the endpoint may respond 200 OK if the Bulk Op takes less than 20 seconds to complete.

Otherwise, the endpoint always responds with 202 Created once the submitted data have been enqueued successfully. You can use
the [List Bulk Ops](https://docs.junction.com/api-reference/link/list-bulk-ops) endpoint to inspect the progress of the Bulk Op.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.BulkTriggerHistoricalPull(request) -> any</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BulkTriggerHistoricalPullBody{
        UserIds: []string{
            "user_ids",
        },
        Provider: v3.OAuthProvidersOura,
    }
client.Link.BulkTriggerHistoricalPull(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userIds:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**waitForCompletion:** `*bool` 


Whether or not the endpoint should wait for the Bulk Op to complete before responding.

When `wait_for_completion` is enabled, the endpoint may respond 200 OK if the Bulk Op takes less than 20 seconds to complete.

Otherwise, the endpoint always responds with 202 Created once the submitted data have been enqueued successfully. You can use
the [List Bulk Ops](https://docs.junction.com/api-reference/link/list-bulk-ops) endpoint to inspect the progress of the Bulk Op.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.BulkExport(request) -> *v3.BulkExportConnectionsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BulkExportConnectionsBody{
        Provider: v3.OAuthProvidersOura,
    }
client.Link.BulkExport(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userIds:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**nextToken:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.BulkPause(request) -> any</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BulkPauseConnectionsBody{
        UserIds: []string{
            "user_ids",
        },
        Provider: v3.OAuthProvidersOura,
    }
client.Link.BulkPause(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userIds:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.OAuthProviders` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.Token(request) -> *v3.LinkTokenExchangeResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Endpoint to generate a user link token, to be used throughout the Junction
link process. The Junction link token is a one time use token, that
expires after 10 minutes. If you would like Junction Link widget to launch
with a specific provider, pass in a provider in the body. If you would
like to redirect to a custom url after successful or error connection,
pass in your own custom redirect_url parameter.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.LinkTokenExchange{
        UserId: "user_id",
    }
client.Link.Token(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` — User id returned by Junction create user request. This id should be stored in your database against the user and used for all interactions with the Junction API.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.Providers` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**redirectUrl:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**filterOnProviders:** `[]*v3.Providers` 

An allowlist of providers dictating what Junction Link Widget should show to the end user.
If unspecified, all linkable providers are shown.

This has no effect on programmatic Junction Link API usage.
    
</dd>
</dl>

<dl>
<dd>

**onError:** `*string` 

By default, Junction Link Widget input forms for password and email providers have in-built error handling.

Specifying `on_error=redirect` disables this Junction Link Widget UI behaviour — it would
instead redirect to your `redirect_url`, with Link Error parameters injected.

This has no effect on OAuth providers — they always redirect to your `redirect_url`. This also has
no effect on programmatic Junction Link API usage.
    
</dd>
</dl>

<dl>
<dd>

**onClose:** `*string` 

By default, Junction Link Widget closes the window or tab when the user taps the Close button.

Specifying `on_close=redirect` would change the Close button behaviour to redirect to your `redirect_url`
with the `user_cancelled` error specified.

This has no effect on programmatic Junction Link API usage.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.CodeCreate() -> *v3.VitalTokenCreatedResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generate a token to invite a user of Junction mobile app to your team
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CodeCreateLinkRequest{
        UserId: "user_id",
        ExpiresAt: v3.Time(
            v3.MustParseDateTime(
                "2024-01-15T09:30:00Z",
            ),
        ),
    }
client.Link.CodeCreate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**expiresAt:** `*time.Time` — When the link code should expire. Defaults to server time plus 1 hour.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.GenerateOauthLink(OauthProvider) -> *v3.Source</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint generates an OAuth link for oauth provider
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GenerateOauthLinkLinkRequest{
        OauthProvider: v3.OAuthProvidersOura,
    }
client.Link.GenerateOauthLink(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**oauthProvider:** `*v3.OAuthProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.ConnectPasswordProvider(Provider, request) -> *v3.ProviderLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are password based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.IndividualProviderData{
        Provider: v3.PasswordProvidersWhoop,
        Username: "username",
        Password: "password",
    }
client.Link.ConnectPasswordProvider(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `*v3.PasswordProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**username:** `string` — Username for provider
    
</dd>
</dl>

<dl>
<dd>

**password:** `string` — Password for provider
    
</dd>
</dl>

<dl>
<dd>

**region:** `*v3.Region` — Provider region to authenticate against. Only applicable to specific providers. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.CompletePasswordProviderMfa(Provider, request) -> *v3.ProviderLinkResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are password based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CompletePasswordProviderMfaBody{
        Provider: v3.PasswordProvidersWhoop,
        MfaCode: "mfa_code",
    }
client.Link.CompletePasswordProviderMfa(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `*v3.PasswordProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**mfaCode:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.ConnectEmailAuthProvider(Provider, request) -> any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This connects auth providers that are email based.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.EmailProviderAuthLink{
        Provider: v3.EmailProviders(
            "freestyle_libre",
        ),
        Email: "email",
    }
client.Link.ConnectEmailAuthProvider(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**provider:** `v3.EmailProviders` 
    
</dd>
</dl>

<dl>
<dd>

**vitalLinkToken:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**email:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**emailProviderAuthLinkProvider:** `*v3.Providers` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**region:** `*v3.Region` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.GetAllProviders() -> []*v3.SourceLink</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET List of all available providers given the generated link token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetAllProvidersLinkRequest{}
client.Link.GetAllProviders(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**vitalLinkToken:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Link.ConnectDemoProvider(request) -> *v3.DemoConnectionStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST Connect the given Junction user to a demo provider.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.DemoConnectionCreationPayload{
        UserId: "user_id",
        Provider: v3.DemoProvidersAppleHealthKit,
    }
client.Link.ConnectDemoProvider(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` — Junction user ID
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.DemoProviders` — Demo provider. For more information, please check out our docs (https://docs.junction.com/wearables/providers/test_data) ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Electrocardiogram
<details><summary><code>client.Electrocardiogram.Get(UserId) -> *v3.ClientFacingElectrocardiogramResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get electrocardiogram summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetElectrocardiogramRequest{
        UserId: "user_id",
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
        Provider: v3.String(
            "provider",
        ),
    }
client.Electrocardiogram.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## SleepCycle
<details><summary><code>client.SleepCycle.Get(UserId) -> *v3.ClientSleepCycleResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get sleep cycle for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetSleepCycleRequest{
        UserId: "user_id",
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
        Provider: v3.String(
            "provider",
        ),
    }
client.SleepCycle.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Profile
<details><summary><code>client.Profile.Get(UserId) -> *v3.ClientFacingProfile</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get profile for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetProfileRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
    }
client.Profile.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Profile.GetRaw(UserId) -> *v3.RawProfile</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw profile for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetRawProfileRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
    }
client.Profile.GetRaw(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Devices
<details><summary><code>client.Devices.GetRaw(UserId) -> *v3.RawDevicesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Devices for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetRawDevicesRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
    }
client.Devices.GetRaw(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Activity
<details><summary><code>client.Activity.Get(UserId) -> *v3.ClientActivityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get activity summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetActivityRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Activity.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Activity.GetRaw(UserId) -> *v3.RawActivityResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw activity summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetRawActivityRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Activity.GetRaw(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Workouts
<details><summary><code>client.Workouts.Get(UserId) -> *v3.ClientWorkoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get workout summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetWorkoutsRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Workouts.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Workouts.GetRaw(UserId) -> *v3.RawWorkoutResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw workout summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetRawWorkoutsRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Workouts.GetRaw(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Workouts.GetByWorkoutId(WorkoutId) -> *v3.ClientFacingStream</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetByWorkoutIdWorkoutsRequest{
        WorkoutId: "workout_id",
    }
client.Workouts.GetByWorkoutId(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**workoutId:** `string` — The Junction ID for the workout
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Sleep
<details><summary><code>client.Sleep.Get(UserId) -> *v3.ClientSleepResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get sleep summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetSleepRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Sleep.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Sleep.GetRaw(UserId) -> *v3.RawSleepResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw sleep summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetRawSleepRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Sleep.GetRaw(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Sleep.GetStreamBySleepId(SleepId) -> *v3.ClientFacingSleepStream</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Sleep stream for a user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetStreamBySleepIdSleepRequest{
        SleepId: "sleep_id",
    }
client.Sleep.GetStreamBySleepId(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sleepId:** `string` — The Junction Sleep ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Body
<details><summary><code>client.Body.Get(UserId) -> *v3.ClientBodyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Body summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetBodyRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Body.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Body.GetRaw(UserId) -> *v3.RawBodyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get raw Body summary for user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetRawBodyRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Body.GetRaw(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Meal
<details><summary><code>client.Meal.Get(UserId) -> *v3.ClientFacingMealResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get user's meals
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetMealRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Meal.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## MenstrualCycle
<details><summary><code>client.MenstrualCycle.Get(UserId) -> *v3.MenstrualCycleResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetMenstrualCycleRequest{
        UserId: "user_id",
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.MenstrualCycle.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Start date in YYYY-MM-DD
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — End date (inclusive) in YYYY-MM-DD
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Vitals
<details><summary><code>client.Vitals.WorkoutSwimmingStrokeGrouped(UserId) -> *v3.GroupedWorkoutSwimmingStrokeResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.WorkoutSwimmingStrokeGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.WorkoutSwimmingStrokeGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.WorkoutDistanceGrouped(UserId) -> *v3.GroupedWorkoutDistanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.WorkoutDistanceGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.WorkoutDistanceGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.HeartRateRecoveryOneMinuteGrouped(UserId) -> *v3.GroupedHeartRateRecoveryOneMinuteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.HeartRateRecoveryOneMinuteGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.HeartRateRecoveryOneMinuteGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.WaistCircumferenceGrouped(UserId) -> *v3.GroupedWaistCircumferenceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.WaistCircumferenceGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.WaistCircumferenceGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.LeanBodyMassGrouped(UserId) -> *v3.GroupedLeanBodyMassResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.LeanBodyMassGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.LeanBodyMassGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BodyMassIndexGrouped(UserId) -> *v3.GroupedBodyMassIndexResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BodyMassIndexGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BodyMassIndexGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BasalBodyTemperatureGrouped(UserId) -> *v3.GroupedBasalBodyTemperatureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BasalBodyTemperatureGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BasalBodyTemperatureGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.HandwashingGrouped(UserId) -> *v3.GroupedHandwashingResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.HandwashingGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.HandwashingGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.DaylightExposureGrouped(UserId) -> *v3.GroupedDaylightExposureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.DaylightExposureGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.DaylightExposureGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.UvExposureGrouped(UserId) -> *v3.GroupedUvExposureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UvExposureGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.UvExposureGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.FallGrouped(UserId) -> *v3.GroupedFallResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.FallGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.FallGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.InhalerUsageGrouped(UserId) -> *v3.GroupedInhalerUsageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.InhalerUsageGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.InhalerUsageGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.PeakExpiratoryFlowRateGrouped(UserId) -> *v3.GroupedPeakExpiratoryFlowRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.PeakExpiratoryFlowRateGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.PeakExpiratoryFlowRateGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.ForcedVitalCapacityGrouped(UserId) -> *v3.GroupedForcedVitalCapacityResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ForcedVitalCapacityGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.ForcedVitalCapacityGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.ForcedExpiratoryVolume1Grouped(UserId) -> *v3.GroupedForcedExpiratoryVolume1Response</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ForcedExpiratoryVolume1GroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.ForcedExpiratoryVolume1Grouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.WheelchairPushGrouped(UserId) -> *v3.GroupedWheelchairPushResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.WheelchairPushGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.WheelchairPushGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.SleepBreathingDisturbanceGrouped(UserId) -> *v3.GroupedSleepBreathingDisturbanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SleepBreathingDisturbanceGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.SleepBreathingDisturbanceGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.SleepApneaAlertGrouped(UserId) -> *v3.GroupedSleepApneaAlertResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SleepApneaAlertGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.SleepApneaAlertGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.StandDurationGrouped(UserId) -> *v3.GroupedStandDurationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.StandDurationGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.StandDurationGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.StandHourGrouped(UserId) -> *v3.GroupedStandHourResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.StandHourGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.StandHourGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.HeartRateAlertGrouped(UserId) -> *v3.GroupedHeartRateAlertResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.HeartRateAlertGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.HeartRateAlertGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.AfibBurdenGrouped(UserId) -> *v3.GroupedAFibBurdenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.AfibBurdenGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.AfibBurdenGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.WorkoutDurationGrouped(UserId) -> *v3.GroupedWorkoutDurationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.WorkoutDurationGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.WorkoutDurationGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.Vo2MaxGrouped(UserId) -> *v3.GroupedVo2MaxResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.Vo2MaxGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.Vo2MaxGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.StressLevelGrouped(UserId) -> *v3.GroupedStressLevelResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.StressLevelGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.StressLevelGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.MindfulnessMinutesGrouped(UserId) -> *v3.GroupedMindfulnessMinutesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.MindfulnessMinutesGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.MindfulnessMinutesGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.CaffeineGrouped(UserId) -> *v3.GroupedCaffeineResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CaffeineGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.CaffeineGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.WaterGrouped(UserId) -> *v3.GroupedWaterResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.WaterGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.WaterGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.StepsGrouped(UserId) -> *v3.GroupedStepsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.StepsGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.StepsGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.FloorsClimbedGrouped(UserId) -> *v3.GroupedFloorsClimbedResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.FloorsClimbedGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.FloorsClimbedGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.DistanceGrouped(UserId) -> *v3.GroupedDistanceResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.DistanceGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.DistanceGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.CaloriesBasalGrouped(UserId) -> *v3.GroupedCaloriesBasalResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CaloriesBasalGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.CaloriesBasalGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.CaloriesActiveGrouped(UserId) -> *v3.GroupedCaloriesActiveResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CaloriesActiveGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.CaloriesActiveGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.RespiratoryRateGrouped(UserId) -> *v3.GroupedRespiratoryRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.RespiratoryRateGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.RespiratoryRateGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.NoteGrouped(UserId) -> *v3.GroupedNoteResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.NoteGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.NoteGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.InsulinInjectionGrouped(UserId) -> *v3.GroupedInsulinInjectionResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.InsulinInjectionGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.InsulinInjectionGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.IgeGrouped(UserId) -> *v3.GroupedIgeResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.IgeGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.IgeGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.IggGrouped(UserId) -> *v3.GroupedIggResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.IggGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.IggGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.HrvGrouped(UserId) -> *v3.GroupedHrvResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.HrvGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.HrvGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.HeartrateGrouped(UserId) -> *v3.GroupedHeartRateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.HeartrateGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.HeartrateGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.GlucoseGrouped(UserId) -> *v3.GroupedGlucoseResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GlucoseGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.GlucoseGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.CholesterolGrouped(UserId) -> *v3.GroupedCholesterolResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CholesterolGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.CholesterolGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.CarbohydratesGrouped(UserId) -> *v3.GroupedCarbohydratesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CarbohydratesGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.CarbohydratesGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BodyTemperatureDeltaGrouped(UserId) -> *v3.GroupedBodyTemperatureDeltaResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BodyTemperatureDeltaGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BodyTemperatureDeltaGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BodyTemperatureGrouped(UserId) -> *v3.GroupedBodyTemperatureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BodyTemperatureGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BodyTemperatureGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BodyWeightGrouped(UserId) -> *v3.GroupedBodyWeightResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BodyWeightGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BodyWeightGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BodyFatGrouped(UserId) -> *v3.GroupedBodyFatResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BodyFatGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BodyFatGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BloodOxygenGrouped(UserId) -> *v3.GroupedBloodOxygenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BloodOxygenGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BloodOxygenGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.ElectrocardiogramVoltageGrouped(UserId) -> *v3.GroupedElectrocardiogramVoltageResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ElectrocardiogramVoltageGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.ElectrocardiogramVoltageGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Vitals.BloodPressureGrouped(UserId) -> *v3.GroupedBloodPressureResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BloodPressureGroupedVitalsRequest{
        UserId: "user_id",
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        Provider: v3.String(
            "provider",
        ),
        StartDate: "start_date",
        EndDate: v3.String(
            "end_date",
        ),
    }
client.Vitals.BloodPressureGrouped(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*string` — Provider oura/strava etc
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `string` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*string` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## User
<details><summary><code>client.User.GetAll() -> *v3.PaginatedUsersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET All users for team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetAllUserRequest{
        Offset: v3.Int(
            1,
        ),
        Limit: v3.Int(
            1,
        ),
    }
client.User.GetAll(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**offset:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.Create(request) -> *v3.ClientFacingUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST Create a Junction user given a client_user_id and returns the user_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UserCreateBody{
        ClientUserId: "client_user_id",
    }
client.User.Create(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**clientUserId:** `string` — A unique ID representing the end user. Typically this will be a user ID from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>

<dl>
<dd>

**fallbackTimeZone:** `*string` 


    Fallback time zone of the user, in the form of a valid IANA tzdatabase identifier (e.g., `Europe/London` or `America/Los_Angeles`).
    Used when pulling data from sources that are completely time zone agnostic (e.g., all time is relative to UTC clock, without any time zone attributions on data points).
    
    
</dd>
</dl>

<dl>
<dd>

**fallbackBirthDate:** `*string` — Fallback date of birth of the user, in YYYY-mm-dd format. Used for calculating max heartrate for providers that don not provide users' age.
    
</dd>
</dl>

<dl>
<dd>

**ingestionStart:** `*string` — Starting bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**ingestionEnd:** `*string` — Ending bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**preferredLanguage:** `*v3.PreferredLanguage` — Language the patient prefers to be contacted in and to see the patient portal in, as a BCP 47 tag. Junction adds it to the patient portal links it generates, except embedded launch links, where the embedding partner sets the language. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetTeamMetrics() -> *v3.MetricsResult</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET metrics for team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.User.GetTeamMetrics(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetConnectedProviders(UserId) -> map[string][]*v3.ClientFacingProviderWithStatus</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET Users connected providers
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetConnectedProvidersUserRequest{
        UserId: "user_id",
    }
client.User.GetConnectedProviders(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetLatestUserInfo(UserId) -> *v3.UserInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetLatestUserInfoUserRequest{
        UserId: "user_id",
    }
client.User.GetLatestUserInfo(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.CreateInsurance(UserId, request) -> *v3.ClientFacingInsurance</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateInsuranceRequest{
        UserId: "user_id",
        PayorCode: "payor_code",
        MemberId: "member_id",
        Relationship: v3.ResponsibleRelationshipSelf,
        Insured: &v3.VitalCoreSchemasDbSchemasLabTestInsurancePersonDetails{
            FirstName: "first_name",
            LastName: "last_name",
            Gender: v3.GenderFemale,
            Address: &v3.Address{
                FirstLine: "first_line",
                Country: "country",
                Zip: "zip",
                City: "city",
                State: "state",
            },
            Dob: "dob",
            Email: "email",
            PhoneNumber: "phone_number",
        },
    }
client.User.CreateInsurance(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**payorCode:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**memberId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**groupId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**relationship:** `*v3.ResponsibleRelationship` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**insured:** `*v3.VitalCoreSchemasDbSchemasLabTestInsurancePersonDetails` 
    
</dd>
</dl>

<dl>
<dd>

**guarantor:** `*v3.GuarantorDetails` 
    
</dd>
</dl>

<dl>
<dd>

**isPrimary:** `*bool` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetLatestInsurance(UserId) -> *v3.ClientFacingInsurance</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetLatestInsuranceUserRequest{
        UserId: "user_id",
        IsPrimary: v3.Bool(
            true,
        ),
    }
client.User.GetLatestInsurance(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**isPrimary:** `*bool` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.UpsertUserInfo(UserId, request) -> *v3.UserInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UserInfoCreateRequest{
        UserId: "user_id",
        FirstName: "first_name",
        LastName: "last_name",
        Email: "email",
        PhoneNumber: "phone_number",
        Gender: "gender",
        Dob: "dob",
        Address: &v3.UserAddress{
            FirstLine: "first_line",
            Country: "country",
            Zip: "zip",
            City: "city",
            State: "state",
        },
    }
client.User.UpsertUserInfo(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**firstName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**lastName:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**email:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**phoneNumber:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**gender:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**dob:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**address:** `*v3.UserAddress` 
    
</dd>
</dl>

<dl>
<dd>

**medicalProxy:** `*v3.GuarantorDetails` 
    
</dd>
</dl>

<dl>
<dd>

**race:** `*v3.Race` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**ethnicity:** `*v3.Ethnicity` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**sexualOrientation:** `*v3.SexualOrientation` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**genderIdentity:** `*v3.GenderIdentity` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetByClientUserId(ClientUserId) -> *v3.ClientFacingUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET user_id from client_user_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetByClientUserIdUserRequest{
        ClientUserId: "client_user_id",
    }
client.User.GetByClientUserId(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**clientUserId:** `string` — A unique ID representing the end user. Typically this will be a user ID number from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.DeregisterProvider(UserId, Provider) -> *v3.UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.DeregisterProviderUserRequest{
        UserId: "user_id",
        Provider: v3.ProvidersOura,
    }
client.User.DeregisterProvider(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.Providers` — Provider slug. e.g., `oura`, `fitbit`, `garmin`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.Get(UserId) -> *v3.ClientFacingUser</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetUserRequest{
        UserId: "user_id",
    }
client.User.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.Delete(UserId) -> *v3.UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.DeleteUserRequest{
        UserId: "user_id",
    }
client.User.Delete(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.Patch(UserId, request) -> error</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UserPatchBody{
        UserId: "user_id",
    }
client.User.Patch(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**fallbackTimeZone:** `*string` 


    Fallback time zone of the user, in the form of a valid IANA tzdatabase identifier (e.g., `Europe/London` or `America/Los_Angeles`).
    Used when pulling data from sources that are completely time zone agnostic (e.g., all time is relative to UTC clock, without any time zone attributions on data points).
    
    
</dd>
</dl>

<dl>
<dd>

**fallbackBirthDate:** `*string` — Fallback date of birth of the user, in YYYY-mm-dd format. Used for calculating max heartrate for providers that don not provide users' age.
    
</dd>
</dl>

<dl>
<dd>

**ingestionStart:** `*string` — Starting bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**ingestionEnd:** `*string` — Ending bound for user [data ingestion bounds](https://docs.junction.com/wearables/providers/data-ingestion-bounds).
    
</dd>
</dl>

<dl>
<dd>

**clientUserId:** `*string` — A unique ID representing the end user. Typically this will be a user ID from your application. Personally identifiable information, such as an email address or phone number, should not be used in the client_user_id.
    
</dd>
</dl>

<dl>
<dd>

**preferredLanguage:** `*v3.PreferredLanguage` — Language the patient prefers to be contacted in and to see the patient portal in, as a BCP 47 tag. Junction adds it to the patient portal links it generates, except embedded launch links, where the embedding partner sets the language. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.UndoDelete() -> *v3.UserSuccessResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UndoDeleteUserRequest{
        UserId: v3.String(
            "user_id",
        ),
        ClientUserId: v3.String(
            "client_user_id",
        ),
    }
client.User.UndoDelete(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `*string` — User ID to undo deletion. Mutually exclusive with `client_user_id`.
    
</dd>
</dl>

<dl>
<dd>

**clientUserId:** `*string` — Client User ID to undo deletion. Mutually exclusive with `user_id`.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.Refresh(UserId) -> *v3.UserRefreshSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Trigger a manual refresh for a specific user
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.RefreshUserRequest{
        UserId: "user_id",
        Timeout: v3.Float64(
            1.1,
        ),
    }
client.User.Refresh(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**timeout:** `*float64` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetDevices(UserId) -> []*v3.ClientFacingDevice</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetDevicesUserRequest{
        UserId: "user_id",
    }
client.User.GetDevices(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetDevice(UserId, DeviceId) -> *v3.ClientFacingDevice</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetDeviceUserRequest{
        UserId: "user_id",
        DeviceId: "device_id",
    }
client.User.GetDevice(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**deviceId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.GetUserSignInToken(UserId) -> *v3.UserSignInTokenResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetUserSignInTokenUserRequest{
        UserId: "user_id",
    }
client.User.GetUserSignInToken(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.User.CreatePortalUrl(UserId, request) -> *v3.CreateUserPortalUrlResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateUserPortalUrlBody{
        UserId: "user_id",
        Context: v3.CreateUserPortalUrlBodyContextLaunch,
    }
client.User.CreatePortalUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**context:** `*v3.CreateUserPortalUrlBodyContext` 

`launch`: Generates a short-lived (minutes) portal URL that is intended for launching a user from your
authenticated web context directly into the Junction User Portal. This URL is not suitable for asynchronous
communications due to its verbosity as well as short-lived nature.

`communications`: Generates a long-lived (weeks) but shortened portal URL that is suitable for Emails, SMS
messages and other communication channels. Users may be asked to verify their identity with Email and SMS
authentication, e.g., when they open a short link on a new device. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `*string` — If specified, the generated URL will deeplink to the specified Order.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Team
<details><summary><code>client.Team.Get(TeamId) -> *v3.ClientFacingTeam</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetTeamRequest{
        TeamId: "team_id",
    }
client.Team.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Team.GetUserById() -> []*v3.ClientFacingUser</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search team users by user_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetUserByIdTeamRequest{
        QueryId: v3.String(
            "query_id",
        ),
    }
client.Team.GetUserById(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**queryId:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Team.GetSvixUrl() -> map[string]any</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Team.GetSvixUrl(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Team.GetSourcePriorities() -> []map[string]any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET source priorities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetSourcePrioritiesTeamRequest{
        DataType: v3.PriorityResourceWorkouts.Ptr(),
    }
client.Team.GetSourcePriorities(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**dataType:** `*v3.PriorityResource` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Team.UpdateSourcePriorities() -> []map[string]any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Patch source priorities.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Team.UpdateSourcePriorities(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Team.GetPhysicians(TeamId) -> []*v3.ClientFacingPhysician</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPhysiciansTeamRequest{
        TeamId: "team_id",
    }
client.Team.GetPhysicians(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**teamId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Providers
<details><summary><code>client.Providers.GetAll() -> []*v3.ClientFacingProviderDetailed</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get Provider list
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetAllProvidersRequest{
        SourceType: v3.String(
            "source_type",
        ),
    }
client.Providers.GetAll(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sourceType:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Introspect
<details><summary><code>client.Introspect.GetUserResources() -> *v3.UserResourcesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetUserResourcesIntrospectRequest{
        UserId: v3.String(
            "user_id",
        ),
        Provider: v3.ProvidersOura.Ptr(),
        UserLimit: v3.Int(
            1,
        ),
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
    }
client.Introspect.GetUserResources(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `*string` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.Providers` 
    
</dd>
</dl>

<dl>
<dd>

**userLimit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Introspect.GetUserHistoricalPulls() -> *v3.UserHistoricalPullsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetUserHistoricalPullsIntrospectRequest{
        UserId: v3.String(
            "user_id",
        ),
        Provider: v3.ProvidersOura.Ptr(),
        UserLimit: v3.Int(
            1,
        ),
        Cursor: v3.String(
            "cursor",
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
    }
client.Introspect.GetUserHistoricalPulls(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `*string` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.Providers` 
    
</dd>
</dl>

<dl>
<dd>

**userLimit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabTests
<details><summary><code>client.LabTests.Get() -> []*v3.ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the lab tests the team has access to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetLabTestsRequest{
        GenerationMethod: v3.LabTestGenerationMethodFilterAuto.Ptr(),
        LabSlug: v3.String(
            "lab_slug",
        ),
        CollectionMethod: v3.LabTestCollectionMethodTestkit.Ptr(),
        Status: v3.LabTestStatusActive.Ptr(),
        MarkerIds: []*int{
            v3.Int(
                1,
            ),
        },
        ProviderIds: []*string{
            v3.String(
                "provider_ids",
            ),
        },
        Name: v3.String(
            "name",
        ),
        OrderKey: v3.GetLabTestsRequestOrderKeyPrice.Ptr(),
        OrderDirection: v3.GetLabTestsRequestOrderDirectionAsc.Ptr(),
    }
client.LabTests.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**generationMethod:** `*v3.LabTestGenerationMethodFilter` — Filter on whether auto-generated lab tests created by Junction, manually created lab tests, or all lab tests should be returned.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `*string` — Filter by the slug of the lab for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `*v3.LabTestCollectionMethod` — Filter by the collection method for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*v3.LabTestStatus` — Filter by the status of these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**markerIds:** `*int` — Filter to only include lab tests containing these marker IDs.
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `*string` — Filter to only include lab tests containing these provider IDs.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Filter by the name of the lab test (a case-insensitive substring search).
    
</dd>
</dl>

<dl>
<dd>

**orderKey:** `*v3.GetLabTestsRequestOrderKey` 
    
</dd>
</dl>

<dl>
<dd>

**orderDirection:** `*v3.GetLabTestsRequestOrderDirection` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.Create(request) -> *v3.ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateLabTestRequest{
        Name: "name",
        Method: v3.LabTestCollectionMethodTestkit,
        Description: "description",
    }
client.LabTests.Create(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**markerIds:** `[]int` 
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**method:** `*v3.LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**description:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**fasting:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `*v3.Labs` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetById(LabTestId) -> *v3.ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the lab tests the team has access to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetByIdLabTestsRequest{
        LabTestId: "lab_test_id",
        Version: v3.Int(
            1,
        ),
        LabAccountId: v3.String(
            "lab_account_id",
        ),
    }
client.LabTests.GetById(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**version:** `*int` — Immutable marker-set version. Omit to read the latest version.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.UpdateLabTest(LabTestId, request) -> *v3.ClientFacingLabTest</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UpdateLabTestRequest{
        LabTestId: "lab_test_id",
    }
client.LabTests.UpdateLabTest(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**active:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**markerIds:** `[]int` — Complete marker membership for the panel. A changed set creates the new default version used by all subsequent orders.
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `[]string` — Complete provider-code membership for the panel. A changed set creates the new default version used by all subsequent orders.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetMarkers() -> *v3.GetMarkersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List active and orderable markers for a given Lab. Note that reflex markers are not included.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetMarkersLabTestsRequest{
        LabId: []*int{
            v3.Int(
                1,
            ),
        },
        LabSlug: v3.String(
            "lab_slug",
        ),
        Name: v3.String(
            "name",
        ),
        ALaCarteEnabled: v3.Bool(
            true,
        ),
        IncludePricing: v3.Bool(
            true,
        ),
        LabAccountId: v3.String(
            "lab_account_id",
        ),
        Page: v3.Int(
            1,
        ),
        Size: v3.Int(
            1,
        ),
    }
client.LabTests.GetMarkers(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labId:** `*int` — The identifier Junction assigned to a lab partner.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `*string` — The slug of the lab for these markers. If both lab_id and lab_slug are provided, lab_slug will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — The name or test code of an individual biomarker or a panel.
    
</dd>
</dl>

<dl>
<dd>

**aLaCarteEnabled:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**includePricing:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetMarkersForOrderSet(request) -> *v3.GetMarkersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetMarkersForOrderSetLabTestsRequest{
        Page: v3.Int(
            1,
        ),
        Size: v3.Int(
            1,
        ),
        Body: &v3.OrderSetRequest{},
    }
client.LabTests.GetMarkersForOrderSet(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*v3.OrderSetRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetMarkersForLabTest(LabTestId) -> *v3.GetMarkersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all markers for a given Lab Test, as well as any associated reflex markers.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetMarkersForLabTestLabTestsRequest{
        LabTestId: "lab_test_id",
        Version: v3.Int(
            1,
        ),
        LabAccountId: v3.String(
            "lab_account_id",
        ),
        Page: v3.Int(
            1,
        ),
        Size: v3.Int(
            1,
        ),
    }
client.LabTests.GetMarkersForLabTest(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**version:** `*int` — Immutable marker-set version. Omit to read the latest version.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetMarkersByLabAndProviderId(ProviderId, LabId) -> *v3.ClientFacingMarker</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET a specific marker for the given lab and provider_id
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetMarkersByLabAndProviderIdLabTestsRequest{
        ProviderId: "provider_id",
        LabId: 1,
        LabAccountId: v3.String(
            "lab_account_id",
        ),
    }
client.LabTests.GetMarkersByLabAndProviderId(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**providerId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**labId:** `int` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetLabs() -> []*v3.ClientFacingLab</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET all the labs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.LabTests.GetLabs(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetVersionHistory(LabTestId) -> *v3.GetLabTestVersionHistoryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List immutable marker-set versions under the established lab-tests resource.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetVersionHistoryLabTestsRequest{
        LabTestId: "lab_test_id",
        NextCursor: v3.String(
            "next_cursor",
        ),
        Size: v3.Int(
            1,
        ),
    }
client.LabTests.GetVersionHistory(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ListPromotions() -> []*v3.LabTestPromotion</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ListPromotionsLabTestsRequest{
        SourceSandboxLabTestIds: []*string{
            v3.String(
                "source_sandbox_lab_test_ids",
            ),
        },
    }
client.LabTests.ListPromotions(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sourceSandboxLabTestIds:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ResolveOrgTemplateLabTest(TemplateId) -> *v3.ResolveLabTestTemplateResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ResolveOrgTemplateLabTestLabTestsRequest{
        TemplateId: "template_id",
    }
client.LabTests.ResolveOrgTemplateLabTest(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**templateId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.EstimateOrderSetPricing(request) -> *v3.EstimateOrderSetPricingResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.EstimateOrderSetPricingBody{
        OrderSets: []*v3.OrderSetRequest{
            &v3.OrderSetRequest{},
        },
        Modality: v3.LabTestCollectionMethodTestkit,
        UsState: "us_state",
    }
client.LabTests.EstimateOrderSetPricing(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderSets:** `[]*v3.OrderSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**modality:** `*v3.LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**usState:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**billing:** `*v3.Billing` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPaginated() -> *v3.LabTestResourcesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET lab tests the team has access to as a paginated list.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPaginatedLabTestsRequest{
        LabTestLimit: v3.Int(
            1,
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        IncludePricing: v3.Bool(
            true,
        ),
        LabAccountId: v3.String(
            "lab_account_id",
        ),
        Visibility: v3.GetPaginatedLabTestsRequestVisibilityTeam.Ptr(),
        GenerationMethod: v3.LabTestGenerationMethodFilterAuto.Ptr(),
        LabSlug: v3.String(
            "lab_slug",
        ),
        CollectionMethod: v3.LabTestCollectionMethodTestkit.Ptr(),
        Status: v3.LabTestStatusActive.Ptr(),
        MarkerIds: []*int{
            v3.Int(
                1,
            ),
        },
        ProviderIds: []*string{
            v3.String(
                "provider_ids",
            ),
        },
        Name: v3.String(
            "name",
        ),
        OrderKey: v3.GetPaginatedLabTestsRequestOrderKeyPrice.Ptr(),
        OrderDirection: v3.GetPaginatedLabTestsRequestOrderDirectionAsc.Ptr(),
    }
client.LabTests.GetPaginated(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestLimit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**includePricing:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — The lab account ID. This lab account is used to determine the availability of markers and lab tests.
    
</dd>
</dl>

<dl>
<dd>

**visibility:** `*v3.GetPaginatedLabTestsRequestVisibility` 
    
</dd>
</dl>

<dl>
<dd>

**generationMethod:** `*v3.LabTestGenerationMethodFilter` — Filter on whether auto-generated lab tests created by Junction, manually created lab tests, or all lab tests should be returned.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `*string` — Filter by the slug of the lab for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `*v3.LabTestCollectionMethod` — Filter by the collection method for these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**status:** `*v3.LabTestStatus` — Filter by the status of these lab tests.
    
</dd>
</dl>

<dl>
<dd>

**markerIds:** `*int` — Filter to only include lab tests containing these marker IDs.
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `*string` — Filter to only include lab tests containing these provider IDs.
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Filter by the name of the lab test (a case-insensitive substring search).
    
</dd>
</dl>

<dl>
<dd>

**orderKey:** `*v3.GetPaginatedLabTestsRequestOrderKey` 
    
</dd>
</dl>

<dl>
<dd>

**orderDirection:** `*v3.GetPaginatedLabTestsRequestOrderDirection` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetLabTestCollectionInstructions(LabTestId) -> *v3.GetLabTestCollectionInstructionsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the tube count for an at-home phlebotomy lab test.

Requires enable_approxdraw. Labcorp reuses a saved count or refreshes it with an eligible
account. Other labs may also generate and store a collection-instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetLabTestCollectionInstructionsLabTestsRequest{
        LabTestId: "lab_test_id",
    }
client.LabTests.GetLabTestCollectionInstructions(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetLabTestCollectionInstructionPdf(LabTestId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET collection instructions for a lab test. Deprecated: use `POST /v3/lab_test/{lab_test_id}/create_collection_instruction_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetLabTestCollectionInstructionPdfLabTestsRequest{
        LabTestId: "lab_test_id",
    }
client.LabTests.GetLabTestCollectionInstructionPdf(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateLabTestCollectionInstructionUrl(LabTestId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for a lab test's collection instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateLabTestCollectionInstructionUrlLabTestsRequest{
        LabTestId: "lab_test_id",
    }
client.LabTests.CreateLabTestCollectionInstructionUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPromotionSource(LabTestId) -> *v3.LabTestPromotionSource</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPromotionSourceLabTestsRequest{
        LabTestId: "lab_test_id",
    }
client.LabTests.GetPromotionSource(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrders() -> *v3.GetOrdersResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET many orders with filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrdersLabTestsRequest{
        SearchInput: v3.String(
            "search_input",
        ),
        StartDate: v3.Time(
            v3.MustParseDateTime(
                "2024-01-15T09:30:00Z",
            ),
        ),
        EndDate: v3.Time(
            v3.MustParseDateTime(
                "2024-01-15T09:30:00Z",
            ),
        ),
        UpdatedStartDate: v3.Time(
            v3.MustParseDateTime(
                "2024-01-15T09:30:00Z",
            ),
        ),
        UpdatedEndDate: v3.Time(
            v3.MustParseDateTime(
                "2024-01-15T09:30:00Z",
            ),
        ),
        Status: []*v3.OrderLowLevelStatus{
            v3.OrderLowLevelStatusOrdered.Ptr(),
        },
        OrderKey: v3.GetOrdersLabTestsRequestOrderKeyCreatedAt.Ptr(),
        OrderDirection: v3.GetOrdersLabTestsRequestOrderDirectionAsc.Ptr(),
        OrderType: []*v3.LabTestCollectionMethod{
            v3.LabTestCollectionMethodTestkit.Ptr(),
        },
        IsCritical: v3.Bool(
            true,
        ),
        Interpretation: v3.InterpretationNormal.Ptr(),
        OrderActivationTypes: []*v3.OrderActivationType{
            v3.OrderActivationTypeCurrent.Ptr(),
        },
        UserId: v3.String(
            "user_id",
        ),
        PatientName: v3.String(
            "patient_name",
        ),
        ShippingRecipientName: v3.String(
            "shipping_recipient_name",
        ),
        OrderIds: []*string{
            v3.String(
                "order_ids",
            ),
        },
        LabIds: []*int{
            v3.Int(
                1,
            ),
        },
        LabAccountId: v3.String(
            "lab_account_id",
        ),
        LabTestIds: []*string{
            v3.String(
                "lab_test_ids",
            ),
        },
        OrderTransactionId: v3.String(
            "order_transaction_id",
        ),
        Page: v3.Int(
            1,
        ),
        Size: v3.Int(
            1,
        ),
    }
client.LabTests.GetOrders(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**searchInput:** `*string` — Search by order id, user id, patient name, shipping dob, or shipping recipient name.
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `*time.Time` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**endDate:** `*time.Time` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 23:59:59
    
</dd>
</dl>

<dl>
<dd>

**updatedStartDate:** `*time.Time` — Date from in YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**updatedEndDate:** `*time.Time` — Date to YYYY-MM-DD or ISO formatted date time. If a date is provided without a time, the time will be set to 00:00:00
    
</dd>
</dl>

<dl>
<dd>

**status:** `*v3.OrderLowLevelStatus` — Filter by low level status.
    
</dd>
</dl>

<dl>
<dd>

**orderKey:** `*v3.GetOrdersLabTestsRequestOrderKey` — Order key to sort by.
    
</dd>
</dl>

<dl>
<dd>

**orderDirection:** `*v3.GetOrdersLabTestsRequestOrderDirection` — Order direction to sort by.
    
</dd>
</dl>

<dl>
<dd>

**orderType:** `*v3.LabTestCollectionMethod` — Filter by method used to perform the lab test.
    
</dd>
</dl>

<dl>
<dd>

**isCritical:** `*bool` — Filter by critical order status.
    
</dd>
</dl>

<dl>
<dd>

**interpretation:** `*v3.Interpretation` — Filter by result interpretation of the lab test.
    
</dd>
</dl>

<dl>
<dd>

**orderActivationTypes:** `*v3.OrderActivationType` — Filter by activation type.
    
</dd>
</dl>

<dl>
<dd>

**userId:** `*string` — Filter by user ID.
    
</dd>
</dl>

<dl>
<dd>

**patientName:** `*string` — Filter by patient name.
    
</dd>
</dl>

<dl>
<dd>

**shippingRecipientName:** `*string` — Filter by shipping recipient name.
    
</dd>
</dl>

<dl>
<dd>

**orderIds:** `*string` — Filter by order ids.
    
</dd>
</dl>

<dl>
<dd>

**labIds:** `*int` — Filter by lab partner IDs.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — Filter by lab account ID.
    
</dd>
</dl>

<dl>
<dd>

**labTestIds:** `*string` — Filter by lab test IDs.
    
</dd>
</dl>

<dl>
<dd>

**orderTransactionId:** `*string` — Filter by order transaction ID
    
</dd>
</dl>

<dl>
<dd>

**page:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPhlebotomyAppointmentAvailability(request) -> *v3.AppointmentAvailabilitySlots</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return the available time slots to book an appointment with a phlebotomist
for the given address and order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPhlebotomyAppointmentAvailabilityLabTestsRequest{
        StartDate: v3.String(
            "start_date",
        ),
        Body: &v3.UsAddress{
            FirstLine: "first_line",
            City: "city",
            State: "state",
            ZipCode: "zip_code",
        },
    }
client.LabTests.GetPhlebotomyAppointmentAvailability(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**startDate:** `*string` — Start date for appointment availability
    
</dd>
</dl>

<dl>
<dd>

**request:** `*v3.UsAddress` — At-home phlebotomy appointment address.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.BookPhlebotomyAppointment(OrderId, request) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Book an at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BookPhlebotomyAppointmentLabTestsRequest{
        OrderId: "order_id",
        Body: &v3.AppointmentBookingRequest{
            BookingKey: "booking_key",
        },
    }
client.LabTests.BookPhlebotomyAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*v3.AppointmentBookingRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.RequestPhlebotomyAppointment(OrderId, request) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Request an at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.RequestAppointmentRequest{
        OrderId: "order_id",
        Address: &v3.UsAddress{
            FirstLine: "first_line",
            City: "city",
            State: "state",
            ZipCode: "zip_code",
        },
        Provider: v3.AppointmentProviderGetlabs,
    }
client.LabTests.RequestPhlebotomyAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**address:** `*v3.UsAddress` — At-home phlebotomy appointment address.
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.AppointmentProvider` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**appointmentNotes:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ReschedulePhlebotomyAppointment(OrderId, request) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Reschedule a previously booked at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ReschedulePhlebotomyAppointmentLabTestsRequest{
        OrderId: "order_id",
        Body: &v3.AppointmentRescheduleRequest{
            BookingKey: "booking_key",
        },
    }
client.LabTests.ReschedulePhlebotomyAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*v3.AppointmentRescheduleRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CancelPhlebotomyAppointment(OrderId, request) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel a previously booked at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ApiApiV1EndpointsVitalApiLabTestingOrdersHelpersAppointmentCancelRequest{
        OrderId: "order_id",
    }
client.LabTests.CancelPhlebotomyAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**cancellationReason:** `*v3.PhlebotomyAppointmentCancellationReasonCode` — Why the appointment is being cancelled: a `code` from the order's cancellation reasons. Unrelated to the `cancellation_reason` of a cancelled appointment event, which has its own values. ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**cancellationReasonId:** `*string` — Deprecated. Use `cancellation_reason` instead. Mutually exclusive with `cancellation_reason`.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPhlebotomyAppointmentCancellationReason() -> []*v3.ClientFacingAppointmentCancellationReason</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the list of reasons for cancelling an at-home phlebotomy appointment booked with GetLabs.

Use the order's cancellation reasons instead, which are the ones its appointment accepts.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.LabTests.GetPhlebotomyAppointmentCancellationReason(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPhlebotomyCancellationReasons(OrderId) -> v3.GetOrderPhlebotomyAppointmentCancellationReasonsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the reasons accepted when cancelling the order's at-home phlebotomy appointment.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPhlebotomyCancellationReasonsLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetPhlebotomyCancellationReasons(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPhlebotomyAppointment(OrderId) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the appointment associated with an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPhlebotomyAppointmentLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetPhlebotomyAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetAreaInfo() -> *v3.AreaInfo</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET information about an area with respect to lab-testing.

Information returned:
* Whether a given zip code is served by our Phlebotomy network.
* List of Lab locations in the area.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetAreaInfoLabTestsRequest{
        ZipCode: "zip_code",
        Radius: v3.AllowedRadiusTen.Ptr(),
        Lab: v3.ClientFacingLabsQuest.Ptr(),
        Labs: []*v3.ClientFacingLabs{
            v3.ClientFacingLabsQuest.Ptr(),
        },
        LabAccountId: v3.String(
            "lab_account_id",
        ),
    }
client.LabTests.GetAreaInfo(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**zipCode:** `string` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**radius:** `*v3.AllowedRadius` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**lab:** `*v3.ClientFacingLabs` — Lab to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**labs:** `*v3.ClientFacingLabs` — List of labs to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — Lab Account ID to use for availability checks
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPscInfo() -> *v3.PscInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPscInfoLabTestsRequest{
        ZipCode: "zip_code",
        LabId: 1,
        Radius: v3.AllowedRadiusTen.Ptr(),
        Capabilities: []*v3.LabLocationCapability{
            v3.LabLocationCapabilityStat.Ptr(),
        },
        LabAccountId: v3.String(
            "lab_account_id",
        ),
    }
client.LabTests.GetPscInfo(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**zipCode:** `string` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**labId:** `int` — Lab ID to check for PSCs
    
</dd>
</dl>

<dl>
<dd>

**radius:** `*v3.AllowedRadius` — Radius in which to search in miles. Note that we limit to 30 PSCs.
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `*v3.LabLocationCapability` — Filter for only locations with certain capabilities
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — Lab Account ID to use for availability checks
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrderPscInfo(OrderId) -> *v3.PscInfo</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrderPscInfoLabTestsRequest{
        OrderId: "order_id",
        Radius: v3.AllowedRadiusTen.Ptr(),
        Capabilities: []*v3.LabLocationCapability{
            v3.LabLocationCapabilityStat.Ptr(),
        },
    }
client.LabTests.GetOrderPscInfo(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**radius:** `*v3.AllowedRadius` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `*v3.LabLocationCapability` — Filter for only locations with certain capabilities
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetResultPdf(OrderId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns the lab results for the order. Deprecated: use `POST /v3/order/{order_id}/create_result_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetResultPdfLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetResultPdf(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateResultUrl(OrderId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the order's result PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateResultUrlLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.CreateResultUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetResultMetadata(OrderId) -> *v3.LabResultsMetadata</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return metadata related to order results, such as lab metadata,
provider and sample dates.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetResultMetadataLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetResultMetadata(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetResultRaw(OrderId) -> *v3.LabResultsRaw</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return both metadata and raw json test data
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetResultRawLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetResultRaw(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetClinicalReport(OrderId) -> *v3.GetOrderClinicalReportResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return the current released Labcorp clinical report, including preliminary reports.

The saved report preserves the lab's specimen, test, observation, and note
structure. Lab times retain their source precision and have no inferred timezone.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetClinicalReportLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetClinicalReport(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetLabelsPdf(OrderId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

This endpoint returns the printed labels for the order. Deprecated: use `POST /v3/order/{order_id}/create_labels_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetLabelsPdfLabTestsRequest{
        OrderId: "order_id",
        CollectionDate: v3.MustParseDateTime(
            "2024-01-15T09:30:00Z",
        ),
    }
client.LabTests.GetLabelsPdf(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**numberOfLabels:** `*int` — Number of labels to generate
    
</dd>
</dl>

<dl>
<dd>

**collectionDate:** `time.Time` — Collection date
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateOrderLabelsUrl(OrderId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the order's printed labels PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateOrderLabelsUrlLabTestsRequest{
        OrderId: "order_id",
        NumberOfLabels: v3.Int(
            1,
        ),
        CollectionDate: v3.MustParseDateTime(
            "2024-01-15T09:30:00Z",
        ),
    }
client.LabTests.CreateOrderLabelsUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**numberOfLabels:** `*int` — Number of labels to generate
    
</dd>
</dl>

<dl>
<dd>

**collectionDate:** `time.Time` — Collection date
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPscAppointmentAvailability() -> *v3.AppointmentAvailabilitySlots</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPscAppointmentAvailabilityLabTestsRequest{
        Lab: v3.AppointmentPscLabsQuest,
        StartDate: v3.String(
            "start_date",
        ),
        SiteCodes: []*string{
            v3.String(
                "site_codes",
            ),
        },
        ZipCode: v3.String(
            "zip_code",
        ),
        Radius: v3.AllowedRadiusTen.Ptr(),
        AllowStale: v3.Bool(
            true,
        ),
        OrderId: v3.String(
            "order_id",
        ),
    }
client.LabTests.GetPscAppointmentAvailability(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**lab:** `*v3.AppointmentPscLabs` — Lab to check for availability
    
</dd>
</dl>

<dl>
<dd>

**startDate:** `*string` — Start date for appointment availability
    
</dd>
</dl>

<dl>
<dd>

**siteCodes:** `*string` — List of site codes to fetch availability for
    
</dd>
</dl>

<dl>
<dd>

**zipCode:** `*string` — Zip code of the area to check
    
</dd>
</dl>

<dl>
<dd>

**radius:** `*v3.AllowedRadius` — Radius in which to search in miles
    
</dd>
</dl>

<dl>
<dd>

**allowStale:** `*bool` — Defaults to cached availability when supported, otherwise live availability. Set to false to require fresh availability.
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `*string` — Order the slots are for. Pass it for paid checkout orders or when searching to reschedule. A live appointment limits availability to its network; otherwise a paid checkout order's quote limits the eligible networks, since booking refuses sites outside them.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.BookPscAppointment(OrderId, request) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.BookPscAppointmentLabTestsRequest{
        OrderId: "order_id",
        Body: &v3.AppointmentBookingRequest{
            BookingKey: "booking_key",
        },
    }
client.LabTests.BookPscAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyKey:** `*string` — Idempotency key for booking a PSC appointment.
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `*string` — If `no-cache`, applies idempotency only to successful outcomes.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*v3.AppointmentBookingRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ReschedulePscAppointment(OrderId, request) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ReschedulePscAppointmentLabTestsRequest{
        OrderId: "order_id",
        Body: &v3.AppointmentRescheduleRequest{
            BookingKey: "booking_key",
        },
    }
client.LabTests.ReschedulePscAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**request:** `*v3.AppointmentRescheduleRequest` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CancelPscAppointment(OrderId, request) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.VitalCoreClientsLabTestGetlabsSchemaAppointmentCancelRequest{
        OrderId: "order_id",
        CancellationReasonId: "cancellationReasonId",
    }
client.LabTests.CancelPscAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**cancellationReasonId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPscAppointmentCancellationReason() -> []*v3.ClientFacingAppointmentCancellationReason</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.LabTests.GetPscAppointmentCancellationReason(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetPscAppointment(OrderId) -> *v3.ClientFacingAppointment</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the appointment associated with an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetPscAppointmentLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetPscAppointment(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrderTracking(OrderId) -> *v3.OrderTracking</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get current estimates and immutable ETA update history for an order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrderTrackingLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetOrderTracking(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrderCommunications(OrderId) -> *v3.GetOrderCommunicationsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the email and SMS messages Junction sent for an order, newest first, with each message's latest delivery status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrderCommunicationsLabTestsRequest{
        OrderId: "order_id",
        Channel: v3.OrderCommunicationTypeSms.Ptr(),
        Limit: v3.Int(
            1,
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
    }
client.LabTests.GetOrderCommunications(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**channel:** `*v3.OrderCommunicationType` — Return only messages on this channel.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` — The maximum number of messages to return.
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrderCollectionInstructionPdf(OrderId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET collection instructions for an order. Deprecated: use `POST /v3/order/{order_id}/create_collection_instruction_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrderCollectionInstructionPdfLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetOrderCollectionInstructionPdf(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateOrderCollectionInstructionUrl(OrderId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's collection instructions PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateOrderCollectionInstructionUrlLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.CreateOrderCollectionInstructionUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrderRequistionPdf(OrderId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET requisition pdf for an order. Deprecated: use `POST /v3/order/{order_id}/create_requisition_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrderRequistionPdfLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetOrderRequistionPdf(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateOrderRequisitionUrl(OrderId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's requisition PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateOrderRequisitionUrlLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.CreateOrderRequisitionUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrderAbnPdf(OrderId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET ABN pdf for an order. Deprecated: use `POST /v3/order/{order_id}/create_abn_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrderAbnPdfLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetOrderAbnPdf(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateOrderAbnUrl(OrderId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for an order's ABN PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateOrderAbnUrlLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.CreateOrderAbnUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetOrder(OrderId) -> *v3.ClientFacingOrder</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

GET individual order by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrderLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.GetOrder(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.UpdateOrder(OrderId, request) -> *v3.PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a modifiable order's scheduled activation date.

The order must be in `ordered` or `awaiting_registration` status. Setting
`activate_by` to a future date reschedules dispatch; setting it to `null`
clears the schedule and enqueues immediate dispatch for `ordered` orders.

Returns 400 when:
- the order is not in a modifiable status,
- the order was created for immediate processing (cannot be scheduled
  after the fact),
- `activate_by` is in the past.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UpdateOrderBody{
        OrderId: "order_id",
    }
client.LabTests.UpdateOrder(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>

<dl>
<dd>

**activateBy:** `*string` — The date on which the order should be activated (dispatched to the lab). Must be today or a future date. Set to `null` to clear an existing scheduled date and dispatch the order immediately. Note: an order originally created for immediate processing (no `activate_by` at creation time) cannot be rescheduled — only orders that were created with an `activate_by` can have it changed or cleared.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateOrder(request) -> *v3.PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateOrderRequestCompatible{
        UserId: "user_id",
        PatientDetails: &v3.PatientDetailsWithValidation{
            FirstName: "first_name",
            LastName: "last_name",
            Dob: "dob",
            Gender: v3.GenderFemale,
            PhoneNumber: "phone_number",
            Email: "email",
        },
        PatientAddress: &v3.PatientAddressWithValidation{
            FirstLine: "first_line",
            City: "city",
            State: "state",
            Zip: "zip",
            Country: "country",
        },
    }
client.LabTests.CreateOrder(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**labTestId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**orderSet:** `*v3.OrderSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `*v3.LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**physician:** `*v3.PhysicianCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**healthInsurance:** `*v3.HealthInsuranceCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `*bool` — Defines whether order is priority or not. For some labs, this refers to a STAT order.
    
</dd>
</dl>

<dl>
<dd>

**billingType:** `*v3.Billing` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**icdCodes:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**consents:** `[]*v3.Consent` 
    
</dd>
</dl>

<dl>
<dd>

**activateBy:** `*string` — Schedule an Order to be processed in a future date.
    
</dd>
</dl>

<dl>
<dd>

**aoeAnswers:** `[]*v3.AoEAnswer` 
    
</dd>
</dl>

<dl>
<dd>

**passthrough:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**clinicalNotes:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**patientCommunicationOverride:** `*v3.PatientCommunicationOverride` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**creatorMemberId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `*v3.PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `*v3.PatientAddressWithValidation` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ImportOrder(request) -> *v3.PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ImportOrderBody{
        UserId: "user_id",
        BillingType: v3.BillingClientBill,
        OrderSet: &v3.OrderSetRequest{},
        CollectionMethod: v3.LabTestCollectionMethodTestkit,
        PatientDetails: &v3.PatientDetailsWithValidation{
            FirstName: "first_name",
            LastName: "last_name",
            Dob: "dob",
            Gender: v3.GenderFemale,
            PhoneNumber: "phone_number",
            Email: "email",
        },
        PatientAddress: &v3.PatientAddress{
            ReceiverName: "receiver_name",
            FirstLine: "first_line",
            City: "city",
            State: "state",
            Zip: "zip",
            Country: "country",
        },
        SampleId: "sample_id",
    }
client.LabTests.ImportOrder(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**billingType:** `*v3.Billing` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orderSet:** `*v3.OrderSetRequest` 
    
</dd>
</dl>

<dl>
<dd>

**collectionMethod:** `*v3.LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**physician:** `*v3.PhysicianCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `*v3.PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `*v3.PatientAddress` 
    
</dd>
</dl>

<dl>
<dd>

**sampleId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**patientCommunicationOverride:** `*v3.PatientCommunicationOverride` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CancelOrder(OrderId) -> *v3.PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

POST cancel order
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CancelOrderLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.CancelOrder(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.SimulateOrderProcess(OrderId, request) -> any</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get available test kits.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SimulateOrderProcessLabTestsRequest{
        OrderId: "order_id",
        FinalStatus: v3.OrderStatusReceivedWalkInTestOrdered.Ptr(),
        Delay: v3.Int(
            1,
        ),
        Body: &v3.SimulationFlags{},
    }
client.LabTests.SimulateOrderProcess(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**finalStatus:** `*v3.OrderStatus` 
    
</dd>
</dl>

<dl>
<dd>

**delay:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**request:** `*v3.SimulationFlags` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.UpdateOnSiteCollectionOrderDrawCompleted(OrderId) -> *v3.PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

PATCH update on site collection order when draw is completed
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UpdateOnSiteCollectionOrderDrawCompletedLabTestsRequest{
        OrderId: "order_id",
    }
client.LabTests.UpdateOnSiteCollectionOrderDrawCompleted(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderId:** `string` — Your Order ID.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ListUnmatchedResultPhysicians() -> *v3.ListUnmatchedResultPhysiciansResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ListUnmatchedResultPhysiciansLabTestsRequest{
        Limit: v3.Int(
            1,
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
    }
client.LabTests.ListUnmatchedResultPhysicians(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ListUnmatchedResultTestCases() -> *v3.ListUnmatchedResultTestCasesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.LabTests.ListUnmatchedResultTestCases(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateUnmatchedResultTest(request) -> *v3.CreateUnmatchedResultTestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateUnmatchedResultTestBody{
        IdempotencyKey: "X-Idempotency-Key",
        Case: v3.UnmatchedResultTestCaseMatchCompleted,
        OrderSource: v3.UnmatchedResultTestOrderSourceManaged,
    }
client.LabTests.CreateUnmatchedResultTest(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**case_:** `*v3.UnmatchedResultTestCase` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orderSource:** `*v3.UnmatchedResultTestOrderSource` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**orders:** `map[string]*string` 
    
</dd>
</dl>

<dl>
<dd>

**resultStatus:** `*v3.ResultStatus` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**interpretation:** `*v3.Interpretation` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**labTestId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**wrongLabTestId:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetUnmatchedResultTest(RunId) -> *v3.GetUnmatchedResultTestResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetUnmatchedResultTestLabTestsRequest{
        RunId: "run_id",
    }
client.LabTests.GetUnmatchedResultTest(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**runId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ListUnmatchedResults() -> *v3.ListUnmatchedResultResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ListUnmatchedResultsLabTestsRequest{
        Limit: v3.Int(
            1,
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
        DecisionCode: v3.MatchDecisionCodeMatchSampleId.Ptr(),
        LabSlug: v3.String(
            "lab_slug",
        ),
        Status: v3.MatchReviewStatusFilterPendingCustomerReview.Ptr(),
        CreatedAtStart: v3.String(
            "created_at_start",
        ),
        CreatedAtEnd: v3.String(
            "created_at_end",
        ),
        SearchInput: v3.String(
            "search_input",
        ),
        CriticalOnly: v3.Bool(
            true,
        ),
        PhysicianNpi: v3.String(
            "physician_npi",
        ),
        PhysicianNpis: []*string{
            v3.String(
                "physician_npis",
            ),
        },
        ExcludePhysicianNpis: []*string{
            v3.String(
                "exclude_physician_npis",
            ),
        },
        LabAccountId: v3.String(
            "lab_account_id",
        ),
    }
client.LabTests.ListUnmatchedResults(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**decisionCode:** `*v3.MatchDecisionCode` — Filter by match decision code.
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `*string` — Filter by lab slug (e.g. `labcorp`, `quest`).
    
</dd>
</dl>

<dl>
<dd>

**status:** `*v3.MatchReviewStatusFilter` — Filter by review status. `pending_customer_review` returns items awaiting your action; `pending_customer_review:in_progress` returns items your team is working on; `pending_ops_review` returns items you have escalated for review.
    
</dd>
</dl>

<dl>
<dd>

**createdAtStart:** `*string` — Filter by result receipt date on or after this date (UTC, inclusive, YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**createdAtEnd:** `*string` — Filter by result receipt date on or before this date (UTC, inclusive, YYYY-MM-DD).
    
</dd>
</dl>

<dl>
<dd>

**searchInput:** `*string` — Search by patient first name, last name, or date of birth (e.g. `Alice`, `Smith`, or `1990-01-15`), or by the raw result ID, order ID, or Junction user ID.
    
</dd>
</dl>

<dl>
<dd>

**criticalOnly:** `*bool` — Return only critical unmatched results.
    
</dd>
</dl>

<dl>
<dd>

**physicianNpi:** `*string` — Filter by the NPI of the ordering physician reported by the lab on the result.
    
</dd>
</dl>

<dl>
<dd>

**physicianNpis:** `*string` — Filter by several lab-reported ordering physician NPIs; a result matches any of them. Repeat the parameter for each NPI.
    
</dd>
</dl>

<dl>
<dd>

**excludePhysicianNpis:** `*string` — Exclude results whose lab-reported ordering physician NPI is listed. Repeat the parameter for each NPI. Results without a reported physician are kept.
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` — Filter by the lab account reported on the result.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.GetUnmatchedResult(RawResultId) -> *v3.UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetUnmatchedResultLabTestsRequest{
        RawResultId: "raw_result_id",
    }
client.LabTests.GetUnmatchedResult(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.AcceptUnmatchedResult(RawResultId, request) -> *v3.ClientFacingOrder</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.AcceptUnmatchedResultBody{
        RawResultId: "raw_result_id",
    }
client.LabTests.AcceptUnmatchedResult(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**orderId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**useResultDemographics:** `*bool` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ResolveUnmatchedResult(RawResultId, request) -> *v3.UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ResolveUnmatchedResultBody{
        RawResultId: "raw_result_id",
        Action: v3.UnmatchedResultResolutionActionReject,
    }
client.LabTests.ResolveUnmatchedResult(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**action:** `*v3.UnmatchedResultResolutionAction` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**note:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ListUnmatchedResultUpdates(RawResultId) -> *v3.ListUnmatchedResultUpdatesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ListUnmatchedResultUpdatesLabTestsRequest{
        RawResultId: "raw_result_id",
        Limit: v3.Int(
            1,
        ),
        NextCursor: v3.String(
            "next_cursor",
        ),
    }
client.LabTests.ListUnmatchedResultUpdates(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.CreateUnmatchedResultUpdate(RawResultId, request) -> *v3.UnmatchedResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateUnmatchedResultUpdateBody{
        RawResultId: "raw_result_id",
    }
client.LabTests.CreateUnmatchedResultUpdate(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rawResultId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**note:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `*v3.UnmatchedResultUpdateStatus` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabTests.ValidateIcdCodes(request) -> *v3.ValidateIcdCodesResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ValidateIcdCodesBody{
        Codes: []string{
            "codes",
        },
    }
client.LabTests.ValidateIcdCodes(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**codes:** `[]string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## TestkitFulfillment
<details><summary><code>client.TestkitFulfillment.Cancel(TestkitFulfillmentId) -> *v3.ClientFacingTestkitFulfillment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CancelTestkitFulfillmentRequest{
        TestkitFulfillmentId: "testkit_fulfillment_id",
    }
client.TestkitFulfillment.Cancel(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkitFulfillmentId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.TestkitFulfillment.GetMany() -> *v3.ListTestkitFulfillmentsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetManyTestkitFulfillmentRequest{
        NextCursor: v3.String(
            "next_cursor",
        ),
        Limit: v3.Int(
            1,
        ),
    }
client.TestkitFulfillment.GetMany(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.TestkitFulfillment.Create(request) -> *v3.CreateTestkitFulfillmentResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateTestkitFulfillmentBody{
        ShippingDetails: &v3.CreateTestkitFulfillmentShippingDetails{
            ReceiverName: "receiver_name",
            FirstLine: "first_line",
            City: "city",
            State: "state",
            Zip: "zip",
            Country: "country",
            PhoneNumber: "phone_number",
        },
        Items: []*v3.CreateTestkitFulfillmentItemBody{
            &v3.CreateTestkitFulfillmentItemBody{
                LabTestId: "lab_test_id",
                Quantity: 1,
            },
        },
    }
client.TestkitFulfillment.Create(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**shippingDetails:** `*v3.CreateTestkitFulfillmentShippingDetails` 
    
</dd>
</dl>

<dl>
<dd>

**items:** `[]*v3.CreateTestkitFulfillmentItemBody` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.TestkitFulfillment.GetOrders(TestkitFulfillmentId) -> *v3.ListTestkitFulfillmentOrdersResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetOrdersTestkitFulfillmentRequest{
        TestkitFulfillmentId: "testkit_fulfillment_id",
        NextCursor: v3.String(
            "next_cursor",
        ),
        Limit: v3.Int(
            1,
        ),
    }
client.TestkitFulfillment.GetOrders(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkitFulfillmentId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.TestkitFulfillment.Get(TestkitFulfillmentId) -> *v3.ClientFacingTestkitFulfillment</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetTestkitFulfillmentRequest{
        TestkitFulfillmentId: "testkit_fulfillment_id",
    }
client.TestkitFulfillment.Get(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**testkitFulfillmentId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Compendium
<details><summary><code>client.Compendium.Search(request) -> *v3.SearchCompendiumResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SearchCompendiumBody{
        Mode: v3.SearchModeCanonical,
    }
client.Compendium.Search(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**mode:** `*v3.SearchMode` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**query:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**cptCodes:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**loincSetHash:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**labs:** `[]*v3.CompendiumSearchLabs` 
    
</dd>
</dl>

<dl>
<dd>

**includeRelated:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Compendium.Convert(request) -> *v3.ConvertCompendiumResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ConvertCompendiumBody{
        TargetLab: v3.CompendiumSearchLabsLabcorp,
    }
client.Compendium.Convert(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labTestId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**providerIds:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**targetLab:** `*v3.CompendiumSearchLabs` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Compendium.SearchOrderableTests(request) -> *v3.SearchOrderableTestsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SearchOrderableTestsBody{
        ProviderIds: []string{
            "provider_ids",
        },
        TargetLab: v3.CompendiumSearchLabsLabcorp,
    }
client.Compendium.SearchOrderableTests(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**providerIds:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**targetLab:** `*v3.CompendiumSearchLabs` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**perProviderLimit:** `*int` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabAccount
<details><summary><code>client.LabAccount.GetTeamLabAccounts() -> *v3.GetTeamLabAccountsResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetTeamLabAccountsLabAccountRequest{
        LabAccountId: v3.String(
            "lab_account_id",
        ),
        Status: v3.LabAccountStatusActive.Ptr(),
        LabSlug: v3.LabsAyumetrix.Ptr(),
    }
client.LabAccount.GetTeamLabAccounts(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**status:** `*v3.LabAccountStatus` 
    
</dd>
</dl>

<dl>
<dd>

**labSlug:** `*v3.Labs` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## OrderTransaction
<details><summary><code>client.OrderTransaction.GetTransaction(TransactionId) -> *v3.GetOrderTransactionResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetTransactionOrderTransactionRequest{
        TransactionId: "transaction_id",
    }
client.OrderTransaction.GetTransaction(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.OrderTransaction.GetTransactionResult(TransactionId) -> *v3.LabResultsRaw</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetTransactionResultOrderTransactionRequest{
        TransactionId: "transaction_id",
    }
client.OrderTransaction.GetTransactionResult(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.OrderTransaction.GetTransactionResultPdf(TransactionId) -> string</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated: use `POST /v3/order_transaction/{transaction_id}/create_result_url`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetTransactionResultPdfOrderTransactionRequest{
        TransactionId: "transaction_id",
    }
client.OrderTransaction.GetTransactionResultPdf(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.OrderTransaction.CreateTransactionResultUrl(TransactionId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the transaction's merged result PDF.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateTransactionResultUrlOrderTransactionRequest{
        TransactionId: "transaction_id",
    }
client.OrderTransaction.CreateTransactionResultUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**transactionId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Testkit
<details><summary><code>client.Testkit.Register(request) -> *v3.PostOrderResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.RegisterTestkitRequest{
        SampleId: "sample_id",
        PatientDetails: &v3.PatientDetailsWithValidation{
            FirstName: "first_name",
            LastName: "last_name",
            Dob: "dob",
            Gender: v3.GenderFemale,
            PhoneNumber: "phone_number",
            Email: "email",
        },
        PatientAddress: &v3.PatientAddressWithValidation{
            FirstLine: "first_line",
            City: "city",
            State: "state",
            Zip: "zip",
            Country: "country",
        },
    }
client.Testkit.Register(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `*string` — The user ID of the patient. If it differs from the user currently associated with the unregistered testkit order, the order is rebound to this user at registration time. The user must exist on the same team as the order. If omitted, the order's existing user is kept.
    
</dd>
</dl>

<dl>
<dd>

**sampleId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `*v3.PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `*v3.PatientAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**physician:** `*v3.PhysicianCreateRequestBase` 
    
</dd>
</dl>

<dl>
<dd>

**healthInsurance:** `*v3.HealthInsuranceCreateRequest` 
    
</dd>
</dl>

<dl>
<dd>

**consents:** `[]*v3.Consent` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Testkit.CreateOrder(request) -> *v3.PostOrderResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an order for an unregistered testkit
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateRegistrableTestkitOrderRequest{
        UserId: "user_id",
        LabTestId: "lab_test_id",
        ShippingDetails: &v3.ShippingAddressWithValidation{
            ReceiverName: "receiver_name",
            FirstLine: "first_line",
            City: "city",
            State: "state",
            Zip: "zip",
            Country: "country",
            PhoneNumber: "phone_number",
        },
    }
client.Testkit.CreateOrder(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**idempotencyError:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**labTestId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**shippingDetails:** `*v3.ShippingAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**passthrough:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**patientCommunicationOverride:** `*v3.PatientCommunicationOverride` — Patient communication channels for this order, per category. Categories left out use the team setting. Can't be changed after creation.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Order
<details><summary><code>client.Order.ResendEvents(request) -> *v3.ResendWebhookResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replay a webhook for a given set of orders
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ResendWebhookBody{}
client.Order.ResendEvents(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderIds:** `[]string` 
    
</dd>
</dl>

<dl>
<dd>

**startAt:** `*time.Time` 
    
</dd>
</dl>

<dl>
<dd>

**endAt:** `*time.Time` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Insurance
<details><summary><code>client.Insurance.SearchGetPayorInfo() -> []*v3.ClientFacingPayorSearchResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SearchGetPayorInfoInsuranceRequest{
        InsuranceName: v3.String(
            "insurance_name",
        ),
        Provider: v3.PayorCodeExternalProviderChangeHealthcare.Ptr(),
        ProviderPayorId: v3.String(
            "provider_payor_id",
        ),
    }
client.Insurance.SearchGetPayorInfo(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**insuranceName:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.PayorCodeExternalProvider` 
    
</dd>
</dl>

<dl>
<dd>

**providerPayorId:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Insurance.SearchPayorInfo(request) -> []*v3.ClientFacingPayorSearchResponseDeprecated</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.PayorSearchRequest{}
client.Insurance.SearchPayorInfo(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**insuranceName:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.PayorCodeExternalProvider` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**providerId:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Insurance.SearchDiagnosis() -> []*v3.ClientFacingDiagnosisInformation</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SearchDiagnosisInsuranceRequest{
        DiagnosisQuery: "diagnosis_query",
    }
client.Insurance.SearchDiagnosis(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**diagnosisQuery:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Payor
<details><summary><code>client.Payor.CreatePayor(request) -> *v3.ClientFacingPayor</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreatePayorBody{
        Name: "name",
        Address: &v3.Address{
            FirstLine: "first_line",
            Country: "country",
            Zip: "zip",
            City: "city",
            State: "state",
        },
    }
client.Payor.CreatePayor(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**address:** `*v3.Address` 
    
</dd>
</dl>

<dl>
<dd>

**provider:** `*v3.PayorCodeExternalProvider` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**providerPayorId:** `*string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## LabReport
<details><summary><code>client.LabReport.ParserCreateJob(request) -> *v3.ParsingJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a parse job, uploads the file(s) to provider, persists the job row,
and starts the ParseLabReport. Returns a generated job_id.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateLabReportParserJobBody{
        UserId: "user_id",
    }
client.LabReport.ParserCreateJob(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.LabReport.ParserGetJob(JobId) -> *v3.ParsingJob</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the parse job status and stored result if completed.

Returns:
    ParseLabResultJobResponse with job status and parsed data (if complete)
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ParserGetJobLabReportRequest{
        JobId: "job_id",
    }
client.LabReport.ParserGetJob(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**jobId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Checkout
<details><summary><code>client.Checkout.CreateCheckoutSession(request) -> *v3.CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a checkout session for a quote.

Retries carrying the same X-Idempotency-Key attach to the existing session
and return its identifiers; omitting the key deliberately creates a fresh
attempt. The session expires at the quote's expiry or 24 hours after
creation, whichever comes first.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateCheckoutSessionBody{
        QuoteId: "quote_id",
        UserId: "user_id",
        Payment: &v3.CheckoutSessionPayment{
            Flow: v3.CheckoutSessionPaymentFlowHostedCheckout,
        },
        PatientDetails: &v3.PatientDetailsWithValidation{
            FirstName: "first_name",
            LastName: "last_name",
            Dob: "dob",
            Gender: v3.GenderFemale,
            PhoneNumber: "phone_number",
            Email: "email",
        },
        PatientAddress: &v3.PatientAddressWithValidation{
            FirstLine: "first_line",
            City: "city",
            State: "state",
            Zip: "zip",
            Country: "country",
        },
    }
client.Checkout.CreateCheckoutSession(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**idempotencyKey:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**quoteId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**payment:** `*v3.CheckoutSessionPayment` 
    
</dd>
</dl>

<dl>
<dd>

**patientDetails:** `*v3.PatientDetailsWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**patientAddress:** `*v3.PatientAddressWithValidation` 
    
</dd>
</dl>

<dl>
<dd>

**appointment:** `*v3.CheckoutSessionAppointment` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.GetCheckoutSession(CheckoutSessionId) -> *v3.CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the checkout session snapshot.

In-flight sessions reflect live workflow state; terminal sessions are
served from the persisted snapshot. A read arriving moments after session
creation can 404 until the workflow's first persistence write commits.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetCheckoutSessionCheckoutRequest{
        CheckoutSessionId: "checkout_session_id",
        IncludePayment: v3.Bool(
            true,
        ),
    }
client.Checkout.GetCheckoutSession(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkoutSessionId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**includePayment:** `*bool` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.CreateCheckoutSessionReceiptUrl(CheckoutSessionId) -> *v3.CreateFileUrlResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a short-lived download URL for the checkout session's receipt PDF.

The receipt is available once the card payment is captured. Until then the card is only authorized and this
returns 404. It shows the tests ordered and the lab performing them, then the quote's lines, with those paid directly
to the lab grouped under its name, with their subtotal when there is more than one. Then the subtotal, sales tax,
the total and who to contact with questions. A receipt keeps the layout it was first created with, so older receipts
can differ.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateCheckoutSessionReceiptUrlCheckoutRequest{
        CheckoutSessionId: "checkout_session_id",
    }
client.Checkout.CreateCheckoutSessionReceiptUrl(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkoutSessionId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.ConfirmCheckoutSession(CheckoutSessionId) -> *v3.CheckoutSession</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Confirm the checkout session after completing payment.

In-flight sessions verify payment against the channel (Stripe) and report
order progress; terminal sessions return the persisted snapshot untouched.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ConfirmCheckoutSessionCheckoutRequest{
        CheckoutSessionId: "checkout_session_id",
    }
client.Checkout.ConfirmCheckoutSession(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**checkoutSessionId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.ListAddenda() -> *v3.ListCheckoutAddendaResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ListAddendaCheckoutRequest{
        NextCursor: v3.String(
            "next_cursor",
        ),
        Limit: v3.Int(
            1,
        ),
    }
client.Checkout.ListAddenda(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**nextCursor:** `*string` — The cursor for fetching the next page, or `null` to fetch the first page.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.CreateAddendum(request) -> *v3.CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateCheckoutAddendumBody{
        Description: "description",
        LineItems: []*v3.CheckoutAddendumLineItem{
            &v3.CheckoutAddendumLineItem{
                PublicLineItemCode: v3.CheckoutAddendumLineItemPublicLineItemCodeOrder,
                Code: "code",
                Description: "description",
                CalculationType: v3.CheckoutAddendumCalculationTypeFixed,
                TaxCategory: v3.TaxLineCategoryLab,
            },
        },
    }
client.Checkout.CreateAddendum(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**description:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**currency:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**lineItems:** `[]*v3.CheckoutAddendumLineItem` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.GetAddendum(AddendumId) -> *v3.CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetAddendumCheckoutRequest{
        AddendumId: "addendum_id",
    }
client.Checkout.GetAddendum(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.UpdateAddendum(AddendumId, request) -> *v3.CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.UpdateCheckoutAddendumBody{
        AddendumId: "addendum_id",
    }
client.Checkout.UpdateAddendum(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**currency:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**lineItems:** `[]*v3.CheckoutAddendumLineItem` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.SubmitAddendum(AddendumId) -> *v3.CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.SubmitAddendumCheckoutRequest{
        AddendumId: "addendum_id",
    }
client.Checkout.SubmitAddendum(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.ArchiveAddendum(AddendumId) -> *v3.CheckoutAddendum</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.ArchiveAddendumCheckoutRequest{
        AddendumId: "addendum_id",
    }
client.Checkout.ArchiveAddendum(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**addendumId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.CreateQuote(request) -> *v3.CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.CreateCheckoutQuoteBody{
        OrderSet: &v3.CreateCheckoutQuoteBodyOrderSet{
            SingleLabTest: &v3.CheckoutOrderSetSingleLabTestRequest{
                LabTestId: "lab_test_id",
            },
        },
        Modality: v3.LabTestCollectionMethodTestkit,
        Priority: true,
        UsState: "us_state",
    }
client.Checkout.CreateQuote(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orderSet:** `*v3.CreateCheckoutQuoteBodyOrderSet` 
    
</dd>
</dl>

<dl>
<dd>

**labAccountId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**modality:** `*v3.LabTestCollectionMethod` — ℹ️ This enum is non-exhaustive.
    
</dd>
</dl>

<dl>
<dd>

**priority:** `bool` 
    
</dd>
</dl>

<dl>
<dd>

**usState:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**checkoutAddendumId:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**walkInCollectionNetworks:** `[]*v3.WalkInCollectionNetworkSlug` — The collection network whose PSC the patient will visit, at most one. Required when the lab fee is paid to the lab or the customer, as for Labcorp orders in NY, NJ and RI and for orders on the customer's own lab account elsewhere, since the PSC then decides who is paid the draw fee. Without one, the draw is priced at the highest draw fee across the networks the team can book for the lab and state.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.RefineQuote(QuoteId, request) -> *v3.CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.RefineCheckoutQuoteBody{
        QuoteId: "quote_id",
    }
client.Checkout.RefineQuote(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quoteId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**priority:** `*bool` 
    
</dd>
</dl>

<dl>
<dd>

**walkInCollectionNetworks:** `[]*v3.WalkInCollectionNetworkSlug` — Replaces the quote's collection network, at most one, and prices the draw again. A network can't be removed.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Checkout.GetQuote(QuoteId) -> *v3.CheckoutQuote</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetQuoteCheckoutRequest{
        QuoteId: "quote_id",
    }
client.Checkout.GetQuote(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quoteId:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Aggregate
<details><summary><code>client.Aggregate.QueryOne(UserId, request) -> *v3.AggregationResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.QueryBatch{
        UserId: "user_id",
        Timeframe: &v3.QueryBatchTimeframe{
            RelativeTimeframe: &v3.RelativeTimeframe{
                Anchor: "anchor",
                Past: &v3.Period{
                    Unit: v3.PeriodUnitMinute,
                },
            },
        },
        Queries: []*v3.Query{
            &v3.Query{
                Select: []*v3.QuerySelectItem{
                    &v3.QuerySelectItem{
                        AggregateExpr: &v3.AggregateExpr{
                            Arg: &v3.AggregateExprArg{
                                SleepColumnExpr: &v3.SleepColumnExpr{
                                    Sleep: v3.SleepColumnExprSleepId,
                                },
                            },
                            Func: v3.AggregateExprFuncMean,
                        },
                    },
                },
            },
        },
    }
client.Aggregate.QueryOne(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**accept:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**timeframe:** `*v3.QueryBatchTimeframe` 
    
</dd>
</dl>

<dl>
<dd>

**queries:** `[]*v3.Query` 
    
</dd>
</dl>

<dl>
<dd>

**config:** `*v3.QueryConfig` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Aggregate.GetResultTableForContinuousQuery(UserId, QueryIdOrSlug) -> *v3.AggregationResult</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetResultTableForContinuousQueryAggregateRequest{
        UserId: "user_id",
        QueryIdOrSlug: "query_id_or_slug",
    }
client.Aggregate.GetResultTableForContinuousQuery(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**queryIdOrSlug:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**accept:** `string` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Aggregate.GetTaskHistoryForContinuousQuery(UserId, QueryIdOrSlug) -> *v3.ContinuousQueryTaskHistoryResponse</code></summary>
<dl>
<dd>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &v3.GetTaskHistoryForContinuousQueryAggregateRequest{
        UserId: "user_id",
        QueryIdOrSlug: "query_id_or_slug",
        NextCursor: v3.String(
            "next_cursor",
        ),
        Limit: v3.Int(
            1,
        ),
    }
client.Aggregate.GetTaskHistoryForContinuousQuery(
        context.TODO(),
        request,
    )
}
```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**userId:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**queryIdOrSlug:** `string` 
    
</dd>
</dl>

<dl>
<dd>

**nextCursor:** `*string` 
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

