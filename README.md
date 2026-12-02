LyricsCraft

Desktop lyrics timing and subtitle editor for TTML, LRC, and SRT workflows on Windows, with MP3, FLAC, and WAV audio playback powered by ffmpeg.exe, .lcproj project files, and a karaoke preview mode.

Repository: https://github.com/killayanightray/LyricsCraft/

Current Build Version: 0.1.0 (pre-1.0 development build while UI and features are being iterated)

Features

Audio Playback & Metadata: Supports .mp3, .flac, and .wav files (decoding compressed formats via ffmpeg.exe and streaming PCM audio through Windows waveOut), reads embedded track title and artist tags when available, and keeps fields editable manually.

Audio-First New Project Flow: Clicking New File opens a dedicated audio selection dialog so a track is attached before entering the lyrics editor.

Single-Folder Project Storage (.lcproj): Saves and opens .lcproj project files in LyricsCraft\Projects\ by default and lists saved projects on the Home screen.

Line-by-Line Timing & Per-Line Audition: Capture timestamps with the > timing button, fine-tune with -100 ms / -10 ms / +10 ms / +100 ms or exact HH:MM:SS.mmm entry, and audition any line from its timestamp using the ▶ button.

Karaoke Preview & Export: Live auto-scrolling karaoke view plus export to TTML, LRC, and SRT (individually or all three at once).

Language Support: Starts in English by default and can be switched between English and Russian in Settings (persisted in lyricscraft_settings.json).
