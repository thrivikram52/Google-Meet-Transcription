# Google-Meet-Transcription

Simple, private Google Meet transcripts — captured locally in your browser and saved as a text file at the end of every meeting.

> A personal fork of [**TranscripTonic** by Vivek G](https://github.com/vivek-nexus/transcriptonic). All original work and design credit goes to the upstream author — see [Credits](#credits).

## Features

- **Automatic transcripts** of your Google Meet calls, downloaded as a text file when the meeting ends.
- **Shrink captions on screen** — keep captions on (required to capture) but collapse them to a faint single line, so a shared screen stays fully visible. Toggle it in the popup.
- **Webhooks** — optionally post each transcript to any tool that accepts a webhook.

## Install

Not on the Chrome Web Store. To run it:

1. Open `chrome://extensions`
2. Enable **Developer mode** (top-right)
3. **Load unpacked** → select the `extension/` folder

## Usage

- **Auto mode** — records every meeting (captions enabled for you).
- **Manual mode** — you turn captions on with the CC icon when you want to record.

> Captions must be **on** for capture to work — the extension reads Google Meet's caption text.

## Privacy

Everything stays in your browser. Transcripts never leave your device unless you configure a webhook and choose to send them. (Anonymous error reports and a download timestamp are inherited from the upstream project.)

## Credits

Fork of [**TranscripTonic**](https://github.com/vivek-nexus/transcriptonic) by [Vivek G](https://vivek-nexus.github.io).

## License

[MIT](/LICENSE) — same as upstream; the original copyright notice is retained.
