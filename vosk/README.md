# EchoRead precise mode — offline speech recognition files

These files power **precise mode** in [EchoRead](https://echoread.web.app): speech recognition that runs
on the student's own device (WebAssembly), so audio never leaves it. A browser downloads them once
(about 47 MB) and keeps them for offline use.

| File | What it is | Licence |
|---|---|---|
| `vosk.js` | [vosk-browser](https://github.com/ccoreilly/vosk-browser) 0.0.8 (WebAssembly build of [Vosk](https://alphacephei.com/vosk/)), with one EchoRead change: a `#name` on the model address names the copy stored in the browser, so the model is downloaded only once. | Apache-2.0 (`LICENSE-vosk-browser.txt`, `NOTICE-vosk-browser.txt`) |
| `vosk-model-small-en-us-0.15.tar.gz` | Vosk small US-English model by Alpha Cephei, unchanged. SHA-256 `f0b24bb92a48ca575b6a96500d6b543f0f079c573dfe85bbe16001fc0404e1d8` | Apache-2.0 (`LICENSE-model.txt`) |

Served from GitHub Pages (which allows other sites to load them), not from the app's Firebase Hosting,
to keep within Firebase's free daily transfer.
