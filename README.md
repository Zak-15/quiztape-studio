# QuizTape Studio

[Download QuizTape Studio for Windows x64](https://github.com/Zak-15/quiztape-studio/releases/latest/download/QuizTape-Studio-Setup.exe) · [Release notes and checksum](https://github.com/Zak-15/quiztape-studio/releases/latest) · [Play a quiz](https://quiztape-beta.animequiz-web.workers.dev/)

Make a music quiz on your PC and send one `.quiztape` file to friends. Only the creator needs Studio. This repository holds downloads and notices.

## Windows pilot

The installer is unsigned. Windows may warn about the publisher or block installation. Keep Windows protections enabled. Use the installer from this repository and compare its SHA-256 with the release notes if needed.

1. Open QuizTape Studio and choose **New project**. Add recordings you have permission to use.
2. Keep the original audio or choose **Remove lyrics**. Vocal removal is optional. It can leave traces of singing and needs an authorised UVR Inst HQ 3 model. Studio offers a verified 67 MB download from UVR or a local file.
3. Listen to the clips, adjust the answers and approve each question. Choose **Export .quiztape** and share the file with your host.
4. The host opens [QuizTape Beta](https://quiztape-beta.animequiz-web.workers.dev/) and selects **Load custom quiz**. The file contains playable clips and answers, so share it only with people you trust.

## Updates and privacy

Studio checks GitHub for a newer release on launch. Choose **Updates** to check again or read the notes. Downloads open in your browser. Save your work and close Studio before running a new installer for the same Windows user. Back up `%APPDATA%\QuizTape Studio\Library` to keep a separate copy of your projects and cached model.

Your recordings stay on your PC. You can edit original audio offline. Installing Studio requires no GPT account, Python installation or separate media tools.

See [third-party notices](NOTICES.txt). Each release includes the FFmpeg source archive and the build recipes for the bundled media tools.
