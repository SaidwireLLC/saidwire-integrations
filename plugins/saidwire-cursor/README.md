# Saidwire Speech-to-Text for Cursor

Transcribe recordings from Cursor, and add speech-to-text to the app you are building. This plugin is built and maintained by [Saidwire](https://saidwire.com), the company that runs the speech-to-text service.

## What is in it

| Part | What it does |
|---|---|
| `skills/transcribe` | Transcribes a file or a public audio link to text, subtitles or word timestamps |
| `skills/add-speech-to-text` | Adds Saidwire to your app, with the key kept on your server |
| `rules/saidwire.mdc` | Gives the agent the correct API facts and the key rules |
| `mcp.json` | Runs the Saidwire MCP server, with the tools `transcribe_file` and `transcribe_url` |

## What you need

- A Saidwire API key. Get one at [saidwire.com/dev](https://saidwire.com/dev). The API includes 120 free hours with no card, then costs $0.30 per audio hour, billed per second.
- [uv](https://docs.astral.sh/uv/getting-started/installation/), which runs the MCP server.

## Set it up

Set the `SAIDWIRE_API_KEY` variable for the plugin. On a team, an admin sets it under **Plugins** in the Cursor dashboard. Never commit the key.

## Use it

- "Transcribe ~/Downloads/standup.mp3 and list the action items."
- "Make subtitles for https://example.com/talk.mp3 and save them to ~/talk.srt."
- "Add a record button that saves what I said as a note."

English speech only. Files can be up to 100 MB and 60 minutes. There are no speaker labels.

## What it runs and what it sends

- **Runs:** `uvx saidwire-mcp==0.1.1`, which downloads that exact version of the open-source [`saidwire-mcp`](https://pypi.org/project/saidwire-mcp/) package from PyPI and runs it on your computer. Its source is at [`packages/saidwire-mcp`](https://github.com/SaidwireLLC/saidwire-integrations/tree/main/packages/saidwire-mcp).
- **Sends:** the audio you ask it to transcribe, and your API key, to `api.saidwire.com` over HTTPS.

Read the [API terms](https://saidwire.com/legal/api-terms) and the [API privacy notice](https://saidwire.com/legal/api-privacy).

## Support

[Open an issue](https://github.com/SaidwireLLC/saidwire-integrations/issues), or email support@saidwire.com.

## Licence

MIT. See [LICENSE](LICENSE).
