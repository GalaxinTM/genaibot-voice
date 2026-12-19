# GenAI Bot Voice Chat

Reads and remembers user messages from voice chat, then generates a new message and speaks it out loud.

## Prerequisites

This bot requires an external instance of `talkmodachi` to generate TTS audio, which cannot be included due to legal reasons.

Follow the setup instructions on the official repository: [dylanpdx/talkmodachi](https://github.com/dylanpdx/talkmodachi) (either locally or via Docker).

## Running with Docker

`docker-compose.yml` runs the bot, the generator service and TalkModachi. The Whisper server runs on the host.

1. Initialise the generator submodule: `git submodule update --init generator-service`
2. Clone [talkmodachi](https://github.com/dylanpdx/talkmodachi) into `./talkmodachi` and place your patched ROM at `talkmodachi/US_patched.cxi`.
3. Copy `.env.example` to `.env` and set `DISCORD_TOKEN`.
4. Start Whisper on the host: `scripts/start-whisper-server.bat` (listens on port 4000).
5. Start everything else: `docker compose up -d --build`

Transcripts are stored in `./messages`, which the bot and the generator share. The generator and TalkModachi are reachable only inside the compose network. The bot reaches Whisper at `host.docker.internal:4000`. If that connection is refused, start Whisper with `--host 0.0.0.0`.
