# Nookorgni Scribe

**Private, on-device dictation, recording, and screen-text capture for macOS — by Nookorgni Labs.**

Every word is processed with Apple's built-in speech and language models on this Mac. There are no accounts, no analytics, and no cloud.

- **Version:** 1.0 (build 1)
- **Bundle ID:** `com.nookorgnilabs.scribe`
- **URL scheme:** `nookorgni-scribe://`
- **Installer:** `dist/NookorgniScribe-1.0.dmg` (drag to Applications)

## Download and install

1. Download **[NookorgniScribe-1.0.dmg](dist/NookorgniScribe-1.0.dmg)** and its **[SHA-256 checksum](dist/NookorgniScribe-1.0.dmg.sha256)**.
2. Open the DMG and drag **Nookorgni Scribe** onto the **Applications** folder.
3. Eject the disk image, then launch the app from Applications.

On first launch the app walks through a six-step onboarding, then asks for permissions only when you use the matching mode.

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

Also built in: `⌘F` search/ask, `⌥⌘K` ask about selection, and per-shortcut recording in Settings with conflict detection.

## URL scheme

```
nookorgni-scribe://dictate?handsFree=true|false
nookorgni-scribe://record?kind=voiceNote|meeting|lecture
nookorgni-scribe://capture?mode=text|barcodes
nookorgni-scribe://screen-text
nookorgni-scribe://stop
nookorgni-scribe://ask?q=What%20did%20we%20decide%3F
nookorgni-scribe://open?id=<item-uuid>
```

## Shortcuts and Siri

App Intents are provided for Start Recording (kind parameter), Dictate, Capture Text, Start Screen Text, and Ask Nookorgni Scribe. They appear automatically in the Shortcuts app and as Siri phrases such as “Record with Nookorgni Scribe”.

## Privacy

- Microphone, screen content, and accessibility typing are used only while you are in an active mode, and the HUD/menu bar state is always visible.
- Recordings and screenshots are encrypted with ChaChaPoly keys held in the Login Keychain. Decrypted playback files in the temporary folder are deleted on quit and at next launch.
- The app locks with Touch ID when enabled; Settings → Privacy offers delete-all and an explicit data folder shortcut.
- No network access is used for transcription, OCR, search, or answering.
- `PrivacyInfo.xcprivacy` declares no tracking, no collected data, and UserDefaults access (`CA92.1`).

## Nookorgni Notch

The **Nookorgni Notch Module** window (Library menu → Open Notch Module) is the compact host surface: live waveform, latest transcription snippet, stop control, and direct access to the four modes. It is sized and placed for docking under a notch-style host window.

## Build from source

Requires Xcode 26 or later (developed against Xcode 27.2). No third-party Swift packages.

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcodebuild -project NookorgniScribe.xcodeproj \
  -scheme "Nookorgni Scribe" \
  -configuration Debug \
  -derivedDataPath build/DerivedData \
  build
```

The Debug app lands at `build/DerivedData/Build/Products/Debug/Nookorgni Scribe.app`.

For a release build that runs on both Apple silicon and Intel:

```sh
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer \
xcodebuild -project NookorgniScribe.xcodeproj \
  -scheme "Nookorgni Scribe" \
  -configuration Release \
  -destination 'generic/platform=macOS' \
  -derivedDataPath build/DerivedData-Release \
  build
```

## Build the DMG

The packaging script builds the universal Release app, verifies its code signature, draws the branded installer background, and writes a compressed DMG plus checksum:

```sh
./Tools/create-dmg.sh              # build + package
./Tools/create-dmg.sh --skip-build # package the existing Release build
```

Output:

```
dist/NookorgniScribe-<version>.dmg
dist/NookorgniScribe-<version>.dmg.sha256
```

The DMG creation step uses [dmgbuild](https://github.com/dmgbuild/dmgbuild). The script creates a local virtual environment under `build/dmgvenv` and installs it on first use (one-time network access).

Related files:

- `Tools/DMGBackground.swift` — draws the installer window background.
- `Tools/dmg-settings.py` — Finder window, icon positions, and volume settings.
- `Tools/create-dmg.sh` — end-to-end build and packaging.

## Publishing a GitHub release

1. Bump `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` in the Xcode project.
2. Run `./Tools/create-dmg.sh`.
3. Tag and publish:

```sh
git tag v1.0
git push origin v1.0
gh release create v1.0 dist/NookorgniScribe-1.0.dmg dist/NookorgniScribe-1.0.dmg.sha256 \
  --title "Nookorgni Scribe 1.0" \
  --notes "First release: on-device dictation, recording, capture, screen text, and library search."
```

Without notarization, users will need the one-time Open Anyway step above. A Developer ID certificate plus `notarytool` removes that friction for public distribution.

## Implementation notes and deviations

- Speech uses `SpeechAnalyzer`/`SpeechTranscriber` on macOS 26+ Apple silicon and `SFSpeechRecognizer` with on-device recognition on macOS 15–25 or when the new engine is unavailable. No model downloads.
- OCR uses Vision (`RecognizeTextRequest`, `DetectBarcodesRequest`); semantic search uses NaturalLanguage embeddings; answers use Foundation Models.
- The library database uses SQLite with FTS5 (system SQLite). The design paper suggested SQLCipher; the database folder is protected by the app lock and filesystem permissions rather than page-level encryption.
- Speaker separation is a placeholder: multi-speaker meetings currently use one speaker label per recording, matching Apple's available on-device APIs.
- Screen Text uses ScreenCaptureKit at a low frame rate and only retains text that is new after normalization.
- The project uses a file-system synchronized group, so files added under `NookorgniScribe/` are included automatically.
- The app is ad-hoc signed. Notarization is intentionally out of scope until a Developer ID is available.

## Brand

- Ink `#151A24`, slate `#343F54`, teal `#2DD4BF`.
- Type ramp 12/13/15/17/22/28; spacing 4/8/12/16/24/32/48; radii 8/16/pill.
- No gradients or purple; red is reserved for recording and destructive actions.
- Logo, wordmark, and icon sources are in `docs/brand/`.

© 2026 Nookorgni Labs. All rights reserved.
