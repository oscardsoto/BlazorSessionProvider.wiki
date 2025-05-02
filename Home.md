# Introduction
BlazorSessionProvider is a .NET library that handle sessions inside Blazor Server. It uses `localStorage` to save the unique ID session for the user to access all the key-value pairs inside the SessionManager.

The library is easy to use and install to reduce implementation times.

Install the package via NuGet
```console
dotnet add package BlazorSessionProvider
```

Import the library in your `Program.cs` file, and add the session service after created the builder
```csharp
using BlazorSessionProvider;

var builder = WebApplication.CreateBuilder(args);
...
builder.Services.AddSessionProvider(config => {
  config.TimeDelay           = new TimeSpan(0, 0, 30);
  config.SessionExpiredUrl   = "/logout";
  config.SessionNotFoundUrl  = "/";
});
```

The session provider uses a configuration object:
- `TimeDelay` is the time interval for each session to be expired
- `SessionExpiredUrl` is the URL of the application to which it will redirect when the session has expired.
- `SessionNotFoundUrl` is the URL of the application to which it will redirect when the application does not find the session key.

Import the library and the injection dependency on `_Imports.cs`
```csharp
@using BlazorSessionProvider.Sessions
@inject ISessionProvider SESS
```

Use "InteractiveServer" on each page you want to manage your sessions:
```csharp
@rendermode InteractiveServer
```

## Content

- [Session Keeper](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Session-Keeper)
- [Session Provider](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Session-Provider)
	- [Configuration](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Session-Provider#Configuration)
	- [Events](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Session-Provider#Events)
- [Session State](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Session-State)
- [Session Bridge](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Session-Bridge)
- [Usage](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Usage)
        - [Good practices](https://github.com/oscardsoto/BlazorSessionProvider/wiki/Usage#Good-practices)
- [I don't want to use localStorage](https://github.com/oscardsoto/BlazorSessionProvider/wiki/I-dont-want-to-use-localStorage)

## License

Licensed under the [MIT](https://github.com/oscardsoto/BlazorSessionProvider/blob/main/LICENSE) license (and it will allways be)

Made with ❤️ by Oscar D. Soto