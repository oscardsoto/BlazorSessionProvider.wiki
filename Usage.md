## 1. Managing sessions

### 1.1 Creating a session
You can create a session with or without first key:

```csharp
// With
SESS.CreateNewSession(new KeyValuePair("userId", Guid.NewGuid()));

// Without
SESS.CreateNewSession();
```

During this procedure, the session bridge will create a new key to access the session. By default, it stores this key in the browser's `localStorage` , but you can [configure](https://github.com/oscardsoto/BlazorSessionProvider/wiki/I-don't-want-to-use-localStorage) where it is stored.

To ensure that a session is enabled, you can call the `HasSession` method:

```csharp
var id = await SESS.HasSession();
// If is expired     -> id = ""
// If doesn't exist  -> id = null
```

Creating a session this way triggers the `OnSessionStart` event from the configuration object.
### 1.2 Add a value in the session
After created, you can now add values to the session:
```csharp
SESS.SetSession("userId", "admin00980");
SESS.SetSession("userRole", "ADMIN");
SESS.SetSession("pageIndex", 9);
```

You can replace the value of a session by calling the same method:
```csharp
...
SESS.SetSession("pageIndex", 0);
```

Also, if you are waiting for a value in your session to change, you can use the `SessionDataChanged` event:
```csharp
...
SESS.SessionDataChanged = (string key, object value) => {
	if (key.Equals("userRole")){
		// Do something if the role has changed... 
	}
}

...
SESS.SetSession("userRole", "READER");
```

### 1.3 Read and delete a value in the session
You can get the value from a session by:
```csharp
var pageIndex = await SESS.GetSession<int>("pageIndex");
```

And eliminate it by adding a flag in the method:
```csharp
var pageIndex = await SESS.GetSession<int>("pageIndex", true);
```

But, if you want to delete the entire session, you must do `RemoveSession` instead:
```csharp
SESS.RemoveSession();
```

Removing a session this way triggers the `OnSessionEnd` event from the configuration object.
## Good practices

1.   *Do not store large objects in the session!*
	 The session provider is capable of storing a large number of sessions in RAM. This feature can be compromised if the developers do not check which values are being stored.

2.   *Do not manage sessions in the method `OnInitialized` or `OnInitializedAsync`, because BlazorSessionProvider use JavaScriptInterop to get the key session in the browser.*

```csharp
protected override async Task OnInitializedAsync()
{
	string errorSess = await SESS.GetSession<string>("your_session_name");
}

/*
	This will throw the next exception:
	InvalidOperationException: JavaScript interop calls cannot be issued at this time...
*/
```

Manage your sessions inside (or after) `OnAfterRender` or `OnAfterRenderAsync` to avoid this error

```csharp
protected override async Task OnAfterRenderAsync(bool firstRender)
{
	...
	string goodSess = await SESS.GetSession<string>("your_session_name");
	...
}
```