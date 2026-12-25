# Product requirements — Jarvis

## User experience
- Build a mobile-friendly, dark-mode personal AI voice assistant named Jarvis, visually guided by the user's supplied cyan holographic HUD reference.
- Provide a central glowing animated orb that starts/stops voice listening, visible system/voice status, and a clean transcript of user prompts and assistant replies.
- Provide a text-entry backup to voice input and a settings dialog/drawer to enter, save, edit, and clear Groq API key, ElevenLabs API key, and ElevenLabs Voice ID.
- Keep API settings in browser `localStorage`; never hardcode credentials or send them to a project-owned backend.

## AI and voice behavior
- Send chat completions directly from the browser to `https://api.groq.com/openai/v1/chat/completions`, defaulting to `llama-3.3-70b-versatile`.
- System personality: warm, friendly, caring, conversational young female best friend; natural Hinglish (Hindi + English), concise 2–3 sentences unless detail is requested.
- Use browser `SpeechRecognition`/`webkitSpeechRecognition` in `hi-IN` for voice input, with graceful unsupported/permission/error states.
- For each assistant reply, request audio from ElevenLabs `https://api.elevenlabs.io/v1/text-to-speech/{VOICE_ID}` with `eleven_multilingual_v2`, then automatically play it when returned.
- API credentials must be present in settings before provider calls; show actionable errors for missing credentials, provider/network failures, or rejected audio playback.

## Privacy and security expectations
- Explain in the settings UI that browser `localStorage` is not encrypted and that direct browser API calls expose keys to the browser/device and provider requests; advise using a trusted device and clearing keys when finished.
- Mask key inputs by default; never print credentials in UI, logs, sample code, or transcript.
- Do not hardcode real API credentials.

## Scope
- No app-owned server, account system, database, or cloud persistence is needed; settings stay on this browser. Transcript can remain in current page state.
- Use a responsive single-page React app in the initialized managed Web project.
