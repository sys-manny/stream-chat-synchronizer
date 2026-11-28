# Stream Chat Synchronizer

A Rust-first desktop application for combining YouTube and Twitch live chats in one interface and sending a response to either platform or both.

## Status

Planning stage. Chat connections, authentication, and the desktop interface are not implemented yet.

## Planned features

- Unified incoming chat feed with platform badges and filters.
- One composer with Both, Twitch, and YouTube destinations.
- Independent delivery status and retry controls for each platform.
- Duplicate suppression for outgoing messages received back through chat feeds.
- Connection status, automatic reconnection, and token refresh.
- Credentials stored securely in the operating system credential store.

The combined feed lives in this application. Relaying every viewer message between platforms is outside the initial scope.

## Proposed architecture

- **Rust:** application logic, authentication, message normalization, and delivery tracking.
- **Tokio:** asynchronous connections and background tasks.
- **Tauri:** desktop application shell with a thin web interface.
- **Twitch:** EventSub chat events and the Send Chat Message API.
- **YouTube:** Live Streaming API streaming reads and message insertion.

Each platform connector feeds a shared message model. Outgoing messages are dispatched independently, so a partial failure can be retried without reposting to the successful destination. Messages are sent under the connected account on each platform.

## Initial milestones

1. Establish the Rust workspace and shared chat types.
2. Add account authorization and secure credential storage.
3. Receive Twitch and YouTube chat messages.
4. Build the merged feed and message composer.
5. Add delivery tracking, duplicate handling, and reconnection.

## Development

Build and setup instructions will be added with the initial application scaffold.

Never commit access tokens, refresh tokens, client secrets, or local credential files.

## License

This project is licensed under the [MIT License](LICENSE).
