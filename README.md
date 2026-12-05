# OpenClaw Config Generator

A single-file browser tool that builds a valid OpenClaw `config.json` and the matching
`openclaw config set` commands.

**Use it online: <https://openclawagent.us/tools/openclaw-config-generator.html>**

## What it covers

- `model.provider`, `model.model`, `model.apiKey`
- `channels.cli`, `channels.telegram` (bot token), `channels.discord` (bot token)
- `permissions.sandbox`
- optional `openclaw schedule add --cron "..." --task "..."`

Every field maps to a setting documented in the OpenClaw configuration guides. Nothing is
sent to any server — the generator runs entirely in the browser, so an API key typed into
the form never leaves the page.

## Run it locally

Open `index.html` in any modern browser. No build step, no dependencies.

## Related guides

- [OpenClaw config.json explained](https://openclawagent.us/guides/configure-openclaw-config.html)
- [Connect OpenClaw to a model provider](https://openclawagent.us/guides/connect-openclaw-model-provider.html)
- [Connect OpenClaw to a Telegram bot](https://openclawagent.us/guides/connect-openclaw-telegram-bot.html)
- [Connect OpenClaw to Discord](https://openclawagent.us/guides/connect-openclaw-discord.html)
- [Schedule OpenClaw tasks with cron](https://openclawagent.us/guides/schedule-openclaw-cron-tasks.html)

## License

MIT
