---
name: transcribe
description: Transcribe speech from an audio file or a public audio link with Saidwire. Use when the user asks to transcribe a recording, turn audio into text, make SRT or VTT subtitles or captions, or get word timestamps for a call, meeting, podcast or voice note.
---

# Transcribe audio with Saidwire

Use the `saidwire` MCP server. It has two tools:

- `transcribe_file(path, format, include_words, output_path)` for a file on this computer. Use an absolute path.
- `transcribe_url(url, format, include_words, output_path)` for a direct link to a public audio file. A link to a page that only plays the audio does not work.

## Steps

1. Find the audio. If the user gave a relative path, turn it into an absolute path first. If no file or link was given, ask for one.
2. Pick the format from what the user wants:
   - `text`: a plain transcript. This is the default.
   - `srt` or `vtt`: subtitles.
   - `json`: the transcript, utterances and per-word timestamps. `include_words=true` adds per-word times to `text` output too.
3. If the user wants the result in a file, pass an absolute `output_path`. Its folder must already exist.
4. Call the tool once per file. Each key handles 2 files at once, so work through large batches a few at a time.
5. Show the result. If the transcript is long, save it to a file and give a short summary with the file path, unless the user asked for the full text.

## Limits

- English speech only. Mono audio.
- 100 MB and 60 minutes per file. Split longer recordings first.
- WAV, MP3, FLAC, Ogg/Opus, WebM and AAC work.
- M4A/MP4 works only when the file index is at the start of the file. Phone recordings often have it at the end, so convert those to MP3 first. If `ffmpeg` is installed: `ffmpeg -i in.m4a -vn -ac 1 -ar 16000 -b:a 64k out.mp3`.
- For video, extract the audio the same way and send the MP3.
- The service does not add speaker labels, translations or summaries. If the user asks who said what, say that the transcript has no speaker labels.

## When something fails

- Tools missing: the `saidwire` server is not running. It starts with `uvx`, so check that `uv` is installed (https://docs.astral.sh/uv/getting-started/installation/).
- `SAIDWIRE_API_KEY is not set` or a 401 error: the key is missing or wrong. Tell the user to get a key at https://saidwire.com/dev and add it in the plugin settings. Never ask the user to paste a key into the chat, and never print a key.
- 402: the included hours are used up. The user can add hours at https://saidwire.com/dev.
- 403: the key was revoked. Tell the user to create a new one at https://saidwire.com/dev.
- 413: the file is too big or too long. Split it.
- 429: too many files at once. Wait, then retry one at a time.
- Anything else: give the user the `request_id` from the error and point them to support@saidwire.com.
