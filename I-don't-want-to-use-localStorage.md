By default, the user's session identifier is stored in `localStorage` using a key whose name is specified in the configuration object.

This can pose a potential security risk due to CSRF/XSS attacks, where an attacker could extract the identifier from a user's local storage and inject it into their own browser to gain access to the session.

Consider using an alternative method to set, retrieve, and remove the session identifier if:

- Your product prototype using `BlazorSessionProvider` no longer needs to use `localStorage` for the session identifier.

- Your product is in production and the risk of a session security breach is high.

To change this behavior, you must configure a scoped service that implements the `ISessionBridge` interface, which is responsible for managing user session identifiers, and register it in your application’s service collection.

To do this, create a new class that implements `ISessionBridge`:

```csharp
public class MySessionBridge : ISessionBridge
{
	public async Task<string> SetNewSessionId()
	{
		// Your code here...
	}

	public async Task<string> GetSessionId()
	{
		// Your code here...
	}

	public async Task RemoveSessionId()
	{
		// Your code here...
	}
}
```

This class will be used as the type parameter for the `AddSessionProvider` method:

```csharp
// ...
builder.Services.AddSessionProvider<MySessionBridge>(config => {
  config.TimeDelay           = new TimeSpan(0, 0, 30);
  config.SessionExpiredUrl   = "/logout";
  config.SessionNotFoundUrl  = "/";
});
// ...
```

With this setup, you will have full control over how each user session identifier is handled.