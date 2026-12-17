DAVID FINAL EXAM — VERCEL STATIC SITE

This is a static HTML website.
- Entry point: index.html
- Build command: leave empty
- Output directory: leave empty (or use the project root)
- Install command: not required

Deploy the contents of this folder as the Vercel project root.
The vercel.json file enables clean URLs and adds basic security headers.

BROWSER-ONLY VOICE NOTE IMPLEMENTATION
- Uses the browser SpeechRecognition / webkitSpeechRecognition API when available.
- Uses interim results for live, in-progress transcription.
- Microphone interaction is tap-to-start / tap-to-stop (Duolingo-style), rather than press-and-hold.
- If browser speech recognition is unavailable or fails, the answer field can use the iPhone/iPad keyboard Dictation feature or normal typing.
- No paid speech-to-text API, external speech service integration, API key, or backend is included.

IMPORTANT LIMITATIONS
- SpeechRecognition support and behavior vary by browser, OS version, device, and language.
- Safari/iOS may not expose a reliable SpeechRecognition implementation on every device/version. When unavailable, live automatic transcription cannot be provided by this static site alone.
- The keyboard Dictation fallback is provided by iOS, not by this website. Its availability and accuracy are controlled by iOS settings and language support.
- MediaRecorder can record audio but cannot transcribe speech by itself; a transcription engine would be required for that.
- Browser speech recognition may use browser/OS-managed online services. This implementation does not guarantee offline recognition or control how the browser vendor processes audio.
- Syntax validation was run for the embedded JavaScript. Real-device testing on Safari iPhone is still required before production use.

The page embeds a YouTube album player (official Vevo playlist), so visitors need an internet connection
and YouTube may show ads or be unavailable in some regions.
