# Live Dub (Japanese → English)

Plays an English voice over Japanese videos on your Android phone, live and mostly offline.

Pipeline: phone audio (Android 10+ playback capture) → TinyASR Japanese speech-to-text (on-device)
→ ML Kit Japanese→English translation (on-device) → Android text-to-speech (English).

## Build the APK without a laptop (GitHub Actions)
1. Create a new GitHub repo and upload all these files (keep the folders).
2. Open the repo's Actions tab → "Build APK" runs automatically (or press Run workflow).
3. When it finishes (~5–10 min), open the run → Artifacts → download LiveDub-apk → unzip → install app-debug.apk
   (allow "Install unknown apps" for your browser/files app).

## Build with Android Studio
Open the folder, let Gradle sync, Run on your phone (USB debugging on).

## Use
1. Open Live Dub → "Download models" (once, needs internet, about 70 MB).
2. Tick/untick "Mute the original video sound" → "Start dubbing" → allow screen/audio capture.
3. Open YouTube, play a Japanese video. English speech follows each sentence (1–3 s behind).

## Known limits
- Netflix/Prime and some apps block audio capture: you'll hear nothing.
- On some phones muting media volume also silences the capture. If the log says "Hearing silence",
  untick Mute and just turn the video volume down, or use headphones.
- Voice is the phone's default TTS voice (install Google Speech Services for a better one).
- Korean later: change PACK/LANG in Models.kt to "ko" and TranslateLanguage.JAPANESE to KOREAN in two places.
