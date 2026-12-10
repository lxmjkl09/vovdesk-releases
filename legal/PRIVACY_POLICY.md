# Privacy Policy and End-to-End Encryption Disclosure — vovdesk

---

## 1. Core Privacy Principles

1. **End-to-End Encrypted Remote Sessions**: All remote screen frames, keyboard/mouse/touch input events, clipboard contents, and transferred files are encrypted directly between your paired controller device and host computer (TLS 1.3/1.2 with leaf certificate SHA-256 pinning and authenticated AEAD media channels using AES-256-GCM or ChaCha20-Poly1305). Optional WAN relay nodes forward opaque ciphertext only and cannot decrypt or inspect your screen, inputs, or files.
2. **100% On-Device Offline Voice Recognition**: Built-in speech-to-text (`sherpa-onnx` + versioned local acoustic models) runs entirely offline on your Android device. Microphone audio is **never** uploaded to any cloud server or stored permanently by `vovdesk`.
3. **Minimal Permission Footprint (Android Main Controller App)**:
   - The `vovdesk` Android controller app (`com.vovdesk.app`) intentionally **does NOT request** Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`), screen capture (`MediaProjection`), system overlay (`SYSTEM_ALERT_WINDOW`), contacts, SMS, call log, or location permissions;
   - Camera permission is used solely on demand for scanning pairing QR codes;
   - Microphone permission is used solely on demand when you hold/activate local offline voice input;
   - Notification permission (Android 13+) is used solely to display active remote session status while connected;
   - `REQUEST_INSTALL_PACKAGES` is physically excluded at compile time from the App Store / Google Play (`play`) distribution build.

## 2. Local Credential and Configuration Storage

- **Windows Host**: Pairing tokens, TLS private keys, and optional WAN relay endpoint credentials are stored locally under `%APPDATA%\vovdesk` (User Mode) or `C:\ProgramData\vovdesk` (Service Mode, restricted to `SYSTEM` and `Administrators` ACL) and encrypted at rest using Windows DPAPI.
- **Android Client**: Paired device credentials and tokens are stored locally using atomic private files with AES-256-GCM encryption backed by Android Keystore (`fail-closed`; plaintext credential fallback is disabled). Android cloud backup is disabled (`android:allowBackup="false"`).
- **Sensitive Clipboard Filtering**: On Android 13+, clipboard items marked `EXTRA_IS_SENSITIVE` (such as passwords or OTP codes) are excluded from remote clipboard synchronization.

## 3. Optional Anonymized Connectivity Telemetry (Future Beta)

When public WAN traversal beta telemetry is introduced in future releases:
- Telemetry will be strictly opt-in / toggleable by the user;
- Only coarse, non-identifying diagnostics (such as NAT topology class, IPv6 reachability boolean, carrier category, and connection setup latency) may be collected;
- Raw public IP addresses, pairing secrets, device names, screen frames, clipboard data, and file contents are never included in telemetry.

## 4. Data Retention and Deletion

Because `vovdesk` stores pairing data locally on your devices, you can revoke any paired device immediately from the PC host app or forget any host from the Android app at any time. Uninstalling the application removes its private app data; uninstalling the Windows system service preserves or deletes local directories according to your explicit uninstaller selection.
