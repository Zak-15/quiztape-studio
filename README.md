# QuizTape Studio

[Download QuizTape Studio for Windows x64](https://github.com/Zak-15/quiztape-studio/releases/latest/download/QuizTape-Studio-Setup.exe) · [Release notes and checksum](https://github.com/Zak-15/quiztape-studio/releases/latest) · [Play a quiz](https://quiztape.animequiz-web.workers.dev/)

Make a music quiz on your PC and send one `.quiztape` file to friends. Only the creator needs Studio. This repository holds downloads and notices.

**[Make your first music quiz with screenshots](https://quiztape.animequiz-web.workers.dev/?guide=studio)**

Follow a five-song example from adding recordings to picking clips and exporting. [Try the answer examples](https://quiztape.animequiz-web.workers.dev/?guide=studio#answers) to see how song, artist, anime, film, TV, game and custom guesses work.

## Windows pilot

The installer is unsigned. Windows may warn about the publisher or block installation. Keep Windows protections enabled. Use the installer from this repository and compare its SHA-256 with the release notes if needed.

1. Open QuizTape Studio and choose **New project**. Add recordings you have permission to use.
2. Keep the original audio or choose **Remove lyrics**. Vocal removal is optional. It can leave traces of singing and needs an authorised UVR Inst HQ 3 model. Studio offers a verified 67 MB download from UVR or a local file.
3. Listen to the clips, adjust the answers and approve each question. Choose **Export .quiztape** and share the file with your host.
4. The host opens [QuizTape](https://quiztape.animequiz-web.workers.dev/) and selects **Load custom quiz**. The file contains playable clips and answers, so share it only with people you trust.

## Optional AI assistance

In Studio 0.1.5 or later, choose **Get AI Assistance** near the project picker. Install and sign in to a compatible local Windows client such as Codex or Claude Code. Choose the client, follow the setup shown for your PC, start a fresh chat and paste the copied prompt. Studio includes the MCP server, runtime and guides.

Ask for a walkthrough without sharing a project. For editing help, compare the number shown by your assistant with Studio and share only the open project. Your AI provider may receive quiz text and charge for use. Keep secrets out of quiz fields. Studio’s tools keep audio, private notes and invite codes out of the conversation. Any separate permissions you give the client are outside Studio’s control.

Review suggestions and listen before approving clips. Applying selected changes returns edited recordings to draft. You decide when and where to save an export. **Disconnect**, switch projects or quit Studio to stop sharing. Closing the popup keeps the connection open.

## Optional submissions

If Zak has invited you, choose **Submit for review** in Studio 0.1.4 or later. Paste your code and check the sharing notice. Only submit material you have permission to share publicly. Codes work once and expire in seven days. Keep your receipt. An interrupted upload can resume with the same code and unchanged quiz for up to one hour.

Submitting sends your finished quiz, including approved MP3 clips, answers, title and timer, to a private Cloudflare inbox. The owner can review it, decline it or publish it to the main QuizTape site. Pending submissions expire after 14 days. Declined and published submissions are removed from the inbox. Published quizzes and owner backups are retained. Cloudflare may keep [recovery history](https://developers.cloudflare.com/durable-objects/api/sqlite-storage-api/) for up to 30 days.

To share only with friends, use **Export .quiztape** instead. No invitation or upload is required.

## Updates and privacy

Studio checks GitHub for a newer release on launch. Choose **Updates** to check again or read the notes. Downloads open in your browser. Save your work and close Studio before running a new installer for the same Windows user. Back up `%APPDATA%\QuizTape Studio\Library` to keep a separate copy of your projects and cached model.

Your original recordings and editable projects stay on your PC. You can edit original audio offline. Installing Studio requires no GPT account, Python installation or separate media tools.

See [third-party notices](NOTICES.txt). Each release includes the FFmpeg source archive and the build recipes for the bundled media tools.
