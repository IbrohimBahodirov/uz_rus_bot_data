# uz_rus_bot_data

Runtime data backup repository for `IbrohimBahodirov/uz_rus_bot`.

This repository is for bot-generated text data only. It should not be connected to Railway deploys.

Expected files:

- `data/messages.db`
- `data/original_text/*.txt`
- `data/russian_text/*.ru.txt`
- optional text exports

Audio files are intentionally excluded by the bot and should not be stored here:

- `data/voices/`
- `*.mp3`, `*.m4a`, `*.ogg`, `*.wav`, `*.webm`, `*.mp4`

Important:

- Keep this repository Private if transcripts may contain business information.
- Do not store tokens, API keys, or Railway variables here.
- The main deploy repository remains `IbrohimBahodirov/uz_rus_bot`.
