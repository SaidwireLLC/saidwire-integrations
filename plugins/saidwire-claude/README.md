# Saidwire Speech-to-Text for Claude

Turn recordings into text from a conversation with Claude. Ask for a transcript, subtitles or word timestamps, for a file on your computer or a public audio link. This plugin is built and maintained by [Saidwire](https://saidwire.com), the company that runs the speech-to-text service.

## What you get

- A `transcribe` skill that tells Claude how to pick the right format, handle limits and explain errors.
- The Saidwire MCP server, with two tools: `transcribe_file` and `transcribe_url`.

## What you need

- A Saidwire API key. Get one at [saidwire.com/dev](https://saidwire.com/dev). New keys include 120 free hours with no card. After that it costs $0.30 per audio hour, billed per second.
- [uv](https://docs.astral.sh/uv/getting-started/installation/), which runs the server.
- Claude Code, or Cowork running on your computer. The server runs on your machine, so it does not load in claude.ai chat.

When you enable the plugin, Claude asks for your API key and keeps it in secure storage.

## Use it

Try prompts like these:

- "Transcribe ~/Downloads/standup.mp3 and list the action items."
- "Make subtitles for https://example.com/talk.mp3 and save them to ~/talk.srt."
- "Give me word timestamps for ~/Desktop/interview.wav."

English speech only. Files can be up to 100 MB and 60 minutes. WAV, MP3, FLAC, Ogg/Opus, WebM and AAC work. M4A/MP4 works when the file index is at the start of the file. There are no speaker labels.

## What it runs and what it sends

- **Runs:** `uvx saidwire-mcp==0.1.1`, which downloads that exact version of the open-source [`saidwire-mcp`](https://pypi.org/project/saidwire-mcp/) package from PyPI and runs it on your computer. Its source is in this repository at [`packages/saidwire-mcp`](https://github.com/SaidwireLLC/saidwire-integrations/tree/main/packages/saidwire-mcp).
- **Reads:** only the files you ask it to transcribe.
- **Fetches:** for `transcribe_url`, the audio file at the link you give it, up to 100 MB.
- **Sends:** the audio and your API key to `api.saidwire.com` over HTTPS.
- **Returns:** the transcript to Claude. If you ask for it, it also saves the result to a file you choose.

How the service treats your audio is set out in the [API privacy notice](https://saidwire.com/legal/api-privacy). Use of the API is covered by the [API terms](https://saidwire.com/legal/api-terms).

## Support

[Open an issue](https://github.com/SaidwireLLC/saidwire-integrations/issues), or email support@saidwire.com.

## Licence

MIT. See [LICENSE](LICENSE).
