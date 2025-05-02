[SessionBridge.cs](https://github.com/oscardsoto/BlazorSessionProvider/blob/main/Sessions/SessionBridge.cs)

This class is responsible for managing a session identifier for a user.

By default, it interacts with the browser's localStorage using JavaScript interop (IJSRuntime) to perform the following actions:

- **GetSessionId**: Retrieves the stored session ID from localStorage.
- **RemoveSessionId**: Removes the session ID from localStorage.
- **SetNewSessionId**: Generates a new unique session ID (a GUID) and stores it in localStorage.

The key used for storing and retrieving the session ID in localStorage is obtained from the "KeyId" parameter, from [SessionProviderConfig](https://github.com/oscardsoto/BlazorSessionProvider/blob/main/Sessions/SessionProviderConfig.cs).

To create another way to get the session identifier, see the [I don't want to use Localstorage]() section.