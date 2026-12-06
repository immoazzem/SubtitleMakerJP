# Subtitle Maker JP

On-device Japanese video → subtitles (.srt) for Android. Inspired by the WhisperJAV approach
(VAD first, anti-hallucination settings, repetition cleanup), built on whisper.cpp. No server, no API key.

## Build the APK (no Android Studio needed)
1. Create a **private** GitHub repo and push this folder (the repo contains a personal signing key).
2. Go to **Actions → Build APK → Run workflow**. First build takes ~10–15 min.
3. Open the finished run → **Artifacts → SubtitleMakerJP-apk**, download, unzip, install the APK.
   (Allow "install unknown apps" for your browser/file manager.)

## Use
Pick a model, choose output (English translate / Japanese transcribe), choose a video, tap Generate.
Models download on first use (and are cached). The .srt is saved to `Downloads/SubtitleMaker/`.
Load it in VLC / MX Player as an external subtitle.

| Model | Size | Notes |
|---|---|---|
| Small q5 | 190 MB | fastest, ok quality |
| Medium q5 | 540 MB | good balance |
| Large-v3 q5 | 1.1 GB | best English translation, slowest |
| Large-v3-turbo q5 | 570 MB | best Japanese text, cannot translate |

Tip for best English: generate Japanese with turbo, then translate with an LLM, or use Large-v3 translate directly.

## How it works
- `AudioExtractor` decodes the audio track with Android MediaCodec to 16 kHz mono (downmix favours the centre channel on 5.1).
- `Transcriber` processes ~5 min blocks, cutting at the quietest moment so words aren't split; applies loudness lift.
- Native whisper.cpp runs with Silero VAD, `no_context` (prevents repetition loops), non-speech token suppression and
  temperature fallback; then repeated/hallucinated lines ("ご視聴ありがとうございました" etc.) are removed.
- Runs in a foreground service with a wake lock, so it keeps going with the screen off.

## Limits
- Audio codecs the phone can't decode (some AC3/DTS tracks) fail with a clear message; re-encode audio to AAC.
- arm64 only (all modern phones). CPU inference: expect roughly real-time or slower on the large models.
