---
name: add-speech-to-text
description: Add Saidwire speech-to-text to the user's app. Use when the user wants voice notes, a record button, live captions, meeting transcripts, subtitles or dictation in code they are building.
---

# Add Saidwire to an app

Read the project first and use its server framework and file layout. If it has no server, add the smallest one that fits. Follow the Saidwire rule in this plugin, and use only the API facts in it.

## Steps

1. Put the key in a server-side secret called `SAIDWIRE_API_KEY`. Add it to `.env`, confirm `.env` is in `.gitignore`, and add a placeholder to `.env.example`. Do not ask the user to paste the key into the chat.
2. Add a server route that takes the audio and calls Saidwire. The browser calls this route, never Saidwire.
3. Protect the route with the app's login, because it spends the user's audio hours. If the app has no login yet, tell the user, and allow only the app's own origin for now.
4. For a recording in the browser, use `MediaRecorder` with `audio/webm;codecs=opus` if `MediaRecorder.isTypeSupported` says yes. If not, capture 16-bit PCM with an `AudioWorklet` and build a WAV.
5. For live words, open the WebSocket from the server, not the browser. The host must keep a WebSocket open for the whole recording, and many serverless platforms limit this, so check first.
6. Show the user a plain message on errors, and log the `x-request-id` header.
7. Run the app and its tests.

Full guide for AI coding tools: https://github.com/SaidwireLLC/saidwire-integrations/blob/main/docs/AGENT_QUICKSTART.md
