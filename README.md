# Gangio bot starter

Send `!ping` in one test channel and your bot replies `Pong! 🏓`. Requires Node.js 22.4+ with built-in fetch and WebSocket. No dependencies.

1. Choose **Use this template → Create a new repository** or download the ZIP. Open the project folder in a terminal.
2. In [My Bots](https://gangio.chromemt2.fun/settings/bots), create a bot. Use **Share → Invite bot** to add it to your test server. Allow viewing and sending messages in one channel.
3. Copy `.env.example` to `.env` (`Copy-Item .env.example .env` in PowerShell or `cp .env.example .env` on macOS and Linux). Fill in the bot token from **Keys** and the channel ID from the last segment of its URL.
4. Run `npm start`. Wait for **Ready**, then type `!ping` in the channel. Ctrl+C stops it.

Keep the token on the machine running the bot. Never commit it, put it in a browser or paste it into chat. If exposed, reset it in **Keys**, update your local file and restart.

## Make your own command

In [ping-bot.mjs](ping-bot.mjs), change `event.content === "!ping"` to `event.content === "!rules"` and replace `Pong! 🏓` with your rules. Restart the process. Keep the channel, author and webhook checks to avoid reply loops.

## Troubleshooting

- **401** — check the bot token, including any accidental whitespace.
- **403** — check role and channel overrides for the bot.
- **Ready but no reply** — check the channel ID and exact command. The sample waits two seconds between replies.
- **Disconnected** — restart the example. For a persistent service, add reconnect backoff and stop on authentication failure.

[Overview](https://gangio.chromemt2.fun/developers) · [Quickstart](https://gangio.chromemt2.fun/developers/quickstart) · [HTTP and gateway reference](https://gangio.chromemt2.fun/developers/api)
