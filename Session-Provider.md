[SessionProvider.cs](https://github.com/oscardsoto/BlazorSessionProvider/blob/main/Sessions/SessionProvider.cs)

This is where the magic begins! 🪄🔮

Its primary role is to manage user session data within a Blazor application, handling the storage, retrieval, and lifecycle of sessions.

It provides methods to:

- Create a new session.
- Check for the existence and validity of a session.
- Get, set, and remove session data.
- Handle session expiration and not-found scenarios by navigating to configured URLs.
- Trigger an event when session data changes.

It uses dependency injection for managing session state (with the SessionKeeper), interacting with the client-side storage (with the SessionBridge) and accessing configuration options for the correct control of the session (via SessionProviderConfig).

## Configuration

The configuration object ([SessionProviderConfig](https://github.com/oscardsoto/BlazorSessionProvider/blob/main/Sessions/SessionProviderConfig.cs)) has the next properties:

- `TimeDelay`: The duration after which a session should expire.
- `KeyId`: The key used to store the session identifier (in local storage by default).
- `SessionNotFoundUrl`: The URL to redirect to if a session is not found.
- `SessionExpiredUrl`: The URL to redirect to if a session has expired.
- `OnSessionStart`: An action to be executed when a new session starts.
- `OnSessionEnd`: An action to be executed when a session ends.
- `OnSessionExpired`: An action to be executed when a session expires.

Essentially, it holds all the customizable settings for how the session management system should operate.

## Events

- `OnSessionStart`
	- It takes an `object` in parameter. The object can be 2 options:
		1. A `null` object, indicating that a new session was stored with no keys
		2. A `KeyValuePair<string, object>` object, indicating that a new session was stored, being the parameter a new key.

- `OnSessionEnd`
	- It takes the last `SessionState` of the user before it ends. This event is triggered by `RemoveSession`, from the Provider.

- `OnSessionExpired`
	- It takes the last `SessionState` of the user before it expires. This event is triggered when a value will be readed, and the SessionKeeper indicates that the session is expired and negate the reading.

- `SessionDataChanged`
	- It takes a `KeyValuePair<string, object>` of the session value that will de stored. This event is triggered when a new session value was created, or an existent value is modified.