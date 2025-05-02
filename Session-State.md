[SessionState](https://github.com/oscardsoto/BlazorSessionProvider/blob/main/Sessions/SessionState.cs)

This class represents a single session's state and data. It is responsible for:

- Storing the session's key-value data in a thread-safe dictionary.
- Keeping track of when the session started (`SessionTime`) and when it is set to expire (`SessionLimit`).
- Providing a flag (`IgnoreExpired`) to optionally bypass the expiration check.
- Offering methods to interact with the session data:
	- `Exists(string key)`: Check if a specific key exists in the session data.
	- `Get(string key)`: Retrieve a value by its key, respecting expiration unless ignored.
	- `Set(string key, object value)`: Add or update a value for a given key, respecting expiration unless ignored.
	- `Pull(string key)`: Retrieve a value by its key and then remove it from the session data, respecting expiration unless ignored.
- Providing a method (`HasExpired()) to check if the session has passed its expiration limit.

In essence, SessionState encapsulates the data and basic lifecycle logic for an individual user session.