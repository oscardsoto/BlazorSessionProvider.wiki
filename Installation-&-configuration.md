# 1. Install the package
Add the reference to BSP from NuGet:

```console
dotnet add package BlazorSessionProvider
```

# 2. Configure in Program.cs
Import the library to your `Program.cs` file and add the session service after the builder:

```csharp
using BlazorSessionProvider;

var builder = WebApplication.CreateBuilder(args);
...
builder.Services.AddSessionProvider(config => {
  config.TimeDelay           = new TimeSpan(0, 0, 30);
  config.SessionExpiredUrl   = "/logout";
  config.SessionNotFoundUrl  = "/";
  config.KeyId               = "";
  config.SyncProviderOnStart = true;
  config.UseHttpOnlyCookies  = true;
  
  config.OnSessionExpired    += state => { };
  config.OnSessionStart      += state => { };
  config.OnSessionEnd        += state => { };
});
```

The session provider uses a configuration object, wich includes:

- `TimeDelay` is the time interval for each session to be expired
- `SessionExpiredUrl` is the URL of the application to which it will redirect when the session has expired.
- `SessionNotFoundUrl` is the URL of the application to which it will redirect when the application does not find the session key.
- `KeyId` is the key value used to identify user sessions in their cookies.
- `SyncProviderOnStart` is set to `true` if you want `ISessionProvider` to retrieve the session identifier value.
- `UseHttpOnlyCookies` is set to `true` if you want BSP to handle cookies as `HttpOnly` and in secure mode (`Secure`).
    - By doing this, you are telling BSP to use the internal `IHttpContextAccessor` service it manages. Make sure to call the methods provided by `ISessionBridge` when `IHttpContextAccessor` is available.
    - By default, `ISessionProvider` retrieves the session ID from the `HttpOnly` cookies during initialization if this value is set to `true`, which means the following methods can be executed even when `IHttpContextAccessor` is not available:
        - `GetSession`
        - `SetSession`
        - `ExistKeyInSession`
        - `SubscribeToKeeper`
        - `UnsubscribeToKeeper`
        - `HasSession`
    - However, the following methods **must** be executed while `IHttpContextAccessor` is available:
        - `CreateNewSession`
        - `RemoveSession` — You can call this method outside the context, but if `UseHttpOnlyCookies` is set to `true`, it will not correctly remove the session.
    - It is important to note that once the `HttpOnly` cookie value is set, `ISessionProvider` must be re-initialized in order to read it. This is done by reloading the application page (a topic covered in [the AuthenticationStateProvider tutorial](https://github.com/oscardsoto/BlazorSessionProvider/wiki/BSP-&-AuthenticationStateProvider)).
- `OnSessionExpired` is the event triggered when a session expires within the application.
- `OnSessionStart` is the event triggered when a session has just started within the application.
- `OnSessionEnd` is the event triggered when a session ends within the application.  

All these events receive a `SessionState` object as a parameter. Their purpose is to allow you to monitor sessions, either through logs or through custom user-defined actions.

> **Important**  
> Using this method will also register the `HttpContextAccessor` service.
# 3. Configuring your own SessionBridge

`SessionBridge` is the scoped service that retrieves the user’s identifier value to determine their session state.  
By default, `SessionBridge` uses a `Guid` as the identifier and stores it in a cookie.  
If you want to change this behavior, you can create your own class that inherits from `SessionBridge`:

```csharp
public class MySessionBridge : ISessionBridge
{
	public async Task<string> SetNewSessionId()
	{
		string id = GenerateId();
		// Your code to save the id here...
		return id;
	}

	public async Task<string> GetSessionId()
	{
		string id = ""; // Your method to get the session id here...
		return id;
	}

	public async Task RemoveSessionId()
	{
		// Your method to remove the id here...
	}
	
	string GenerateId()
	{
		...
	}
}
```

This class will be registered as a scoped service, and you must set it as the type parameter for `AddSessionProvider`:

```csharp
...
builder.Services.AddSessionProvider<MySessionBridge>(config => { ... });
...
```

> **Important**  
> Using this method will **NOT** register the `HttpContextAccessor` service.

# 4. User Considerations

### Rendering

BSP works using the `InteractiveServer` rendering mode.  
This can be set per page:

```csharp
@rendermode InteractiveServer
```

Or, you can set it in `Routes`, inside `App.razor`:
```html
<Routes @rendermode="InteractiveServer" />
```