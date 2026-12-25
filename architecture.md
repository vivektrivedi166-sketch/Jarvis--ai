# Jarvis architecture and design

## Approved direction
Implement the confirmed Blueprint: a responsive, dark-mode personal voice assistant inspired by the supplied cyan holographic HUD reference. Retain the existing React/Vite static frontend; no separate backend or database is required.

## Design system
- **Movement:** cinematic sci-fi command console, restrained holographic HUD rather than a dense cockpit recreation.
- **Principles:** calm focus, luminous precision, readable conversation, clear privacy feedback.
- **Color:** near-black navy surfaces establish depth; cool cyan and restrained mint mark active voice/system states; muted slate keeps secondary information quiet.
- **Layout:** wide desktop console with a compact rail, orb-led main stage, and transcript panel; collapse into a single-column mobile view with a bottom-aligned composer.
- **Signature elements:** concentric animated rings around the voice orb; thin angular borders and subtle grid/scanline texture; small telemetry/status chips.
- **Interaction:** provide one obvious listen/stop control, clear pending/listening/speaking/idle labels, and accessible focus/keyboard affordances.
- **Motion:** slow orbital/ring movement at idle, stronger glow and waveform response while listening, respect `prefers-reduced-motion`.
- **Typography:** use a crisp geometric sans for headings and highly legible sans for chat, with small uppercase tracked HUD labels.
- **Brand:** Jarvis is warm, capable, and quietly futuristic—clear, caring, reassuring. Example copy: “Main yahin hoon. Bolo, kya chal raha hai?” / “Mic ready hai — ya type karke bata do.”
- **Mark:** simple cyan radial core/orb icon, not a stock illustration.
- **Signature color:** electric cyan.

## Runtime and data flow
- React single-page app built and served by the initialized Vite static development command.
- Browser-local settings module reads/writes only three user-owned values (`groqApiKey`, `elevenLabsApiKey`, `elevenLabsVoiceId`) to `localStorage`; no credential literals, backend calls, or cloud sync.
- Chat module calls Groq chat completions from the browser with a fixed Hinglish personality system prompt and current turn history.
- Voice-input hook wraps native `SpeechRecognition`/`webkitSpeechRecognition`, sets `lang = "hi-IN"`, and reports unsupported/permission states. Text composer shares the same submit path.
- Speech-output module calls ElevenLabs TTS using `eleven_multilingual_v2`, creates a temporary object URL, and plays the response; clean up object URLs/audio on replacement or unmount.
- Keep transcript in React state only. Catch provider, JSON, HTTP, permission and playback failures into concise in-app errors.

## Security note
`localStorage` is not encrypted. Keys are accessible to scripts in this origin and to anyone with access to the browser profile; direct provider requests also originate from the browser. Mask key fields and clearly disclose these tradeoffs; do not imply encrypted or server-side secret storage.
