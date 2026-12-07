# Nookorgni Scribe

**Private, on-device dictation, recording, and screen-text capture for macOS — by Nookorgni Labs.**

Every word is processed with Apple's built-in speech and language models on this Mac. There are no accounts, no analytics, and no cloud.

- **Version:** 1.0 (build 1)
- **Bundle ID:** `com.nookorgnilabs.scribe`
- **URL scheme:** `nookorgni-scribe://`
- **Installer:** `dist/NookorgniScribe-1.0.dmg` (drag to Applications)



### If macOS blocks the app

This build is ad-hoc signed but not notarized (the repository has no Developer ID). If you download it from GitHub, macOS may show *“Apple could not verify…”*. Use one of these once:

- Right-click the app in Applications → **Open** → **Open**, or
- System Settings → Privacy & Security → **Open Anyway**, or
- Terminal:

```sh
xattr -dr com.apple.quarantine "/Applications/Nookorgni Scribe.app"
```

Verify the download first:

```sh
cd ~/Downloads
shasum -a 256 -c NookorgniScribe-1.0.dmg.sha256
```

## Requirements

| | Minimum | Recommended |
| --- | --- | --- |
| **macOS** | 15.0 Sequoia | 26 Tahoe (enables Apple Intelligence) |
| **Chip** | Apple silicon M1, or Intel Mac supported by macOS 15 | Apple silicon M2 / M3 / M4 or later |
| **RAM** | 8 GB | 16 GB or more |
| **Free disk** | ~500 MB, plus library space | 2–5 GB free |
| **Display** | Any built-in or external display | Retina, any size |
| **Input** | Built-in or external microphone | Microphone, keyboard, trackpad |
| **Internet** | Only once, if Apple speech assets need downloading | — |

**Supported Macs (Apple silicon, macOS 15+):** MacBook Air (M1, 2020) and later, MacBook Pro (M1, 2020) and later, Mac mini (M1, 2020) and later, iMac (24-inch, M1, 2021) and later, Mac Studio (2022) and later, Mac Pro (2023) and later.

**AI features:** Ask-your-library answers, smart summaries, and action items need **macOS 26 Tahoe on Apple silicon with Apple Intelligence enabled**. Without them the app falls back to extractive summaries and standard search.

**Intel Macs:** the universal binary runs on Intel Macs that support macOS 15–25 using Apple's legacy on-device speech engine. Apple Intelligence is unavailable, and macOS 26 on Intel is not a tested configuration.

### Permissions the app uses

| Feature | Permission |
| --- | --- |
| Dictation, voice notes, meetings, lectures | Microphone + Speech Recognition |
| Typing into other apps | Accessibility |
| Capture, Screen Text | Screen Recording |
| Global shortcuts | Input Monitoring |
| Completion notifications | Notifications |
| App lock | Touch ID (optional) |

### Storage

The app is about 12 MB. Recordings are encrypted and grow by roughly 0.5–1.5 MB per minute; screenshots add a few MB each. Data lives at:

```
~/Library/Application Support/NookorgniScribe/
  library.sqlite
  Attachments/
```

Settings → Privacy can reveal this folder, empty the trash, or delete everything.

## Modes

| Mode | What it does |
| --- | --- |
| **Dictate** | Hold the chosen modifier key (default Right Option) or start hands-free dictation. Final text is inserted into the frontmost app through Accessibility. |
| **Record** | Voice note, meeting, or lecture with a live transcript, bookmarks, summaries, and action items. |
| **Capture** | Select a screen region or window and copy its text or QR codes, or import/drop an image. |
| **Screen Text** | Watch a screen region and build a deduplicated, searchable text timeline without video. |

All finished sessions land in the same encrypted local library, searchable in full text or by meaning. The menu bar popover, Notch module, Shortcuts actions, and URL scheme drive the same mode state machine.

## Library and assistant

- SQLite + FTS5 for keyword and phrase search.
- `NLEmbedding` sentence vectors for semantic search, blended with the text rank.
- The Ask sheet answers questions across one item or the whole library, with citations that jump to the matching item and timestamp.
- Summaries and answers use the on-device Foundation Models framework when available; older Macs use extractive summaries.

## Keyboard shortcuts

Defaults (all editable in Settings → Shortcuts):

| Action | Default |
| --- | --- |
| Dictation toggle | `⌃⌥Space` |
| Recording toggle | `⌃⌥R` |
| Capture | `⌃⌥4` |
| Screen text toggle | `⌃⌥S` |
| Flag this moment | `⌃⌥F` |
| Open library | `⌃⌥L` |


## Shortcuts and Siri

App Intents are provided for Start Recording (kind parameter), Dictate, Capture Text, Start Screen Text, and Ask Nookorgni Scribe. They appear automatically in the Shortcuts app and as Siri phrases such as “Record with Nookorgni Scribe”.

## Privacy

- Microphone, screen content, and accessibility typing are used only while you are in an active mode, and the HUD/menu bar state is always visible.
- Recordings and screenshots are encrypted with ChaChaPoly keys held in the Login Keychain. Decrypted playback files in the temporary folder are deleted on quit and at next launch.
- The app locks with Touch ID when enabled; Settings → Privacy offers delete-all and an explicit data folder shortcut.
- No network access is used for transcription, OCR, search, or answering.
- `PrivacyInfo.xcprivacy` declares no tracking, no collected data, and UserDefaults access (`CA92.1`).



## Implementation notes and deviations

- Speech uses `SpeechAnalyzer`/`SpeechTranscriber` on macOS 26+ Apple silicon and `SFSpeechRecognizer` with on-device recognition on macOS 15–25 or when the new engine is unavailable. No model downloads.
- OCR uses Vision (`RecognizeTextRequest`, `DetectBarcodesRequest`); semantic search uses NaturalLanguage embeddings; answers use Foundation Models.
- The library database uses SQLite with FTS5 (system SQLite). The design paper suggested SQLCipher; the database folder is protected by the app lock and filesystem permissions rather than page-level encryption.
- Speaker separation is a placeholder: multi-speaker meetings currently use one speaker label per recording, matching Apple's available on-device APIs.
- Screen Text uses ScreenCaptureKit at a low frame rate and only retains text that is new after normalization.
- The project uses a file-system synchronized group, so files added under `NookorgniScribe/` are included automatically.
- The app is ad-hoc signed. Notarization is intentionally out of scope until a Developer ID is available.

==
© 2026 Nookorgni Labs. All rights reserved.
