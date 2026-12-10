# Third-Party Software Notices and Licenses (vovdesk)

This product incorporates or optionally interoperates with the third-party software components listed below under their respective open-source or binary licenses.

All direct bundled dependencies listed below use permissive open-source licenses (MIT, Apache-2.0, BSD, ISC) with zero bundled GPL binaries.

---

## 1. Cisco OpenH264 Video Codec (Optional On-Demand Windows L4 Fallback Binary)

> **OpenH264 Video Codec provided by Cisco Systems, Inc.**

- **Distribution Mode**: `vovdesk` does **NOT** compile OpenH264 from source and does **NOT** bundle OpenH264 inside offline installers. When explicitly enabled by the user as an optional L4 software fallback on Windows systems lacking hardware or OS Media Foundation encoding, `vovdesk` independently downloads the official Cisco precompiled binary (`openh264-2.6.0-win64.dll.bz2`) directly from `https://ciscobinary.openh264.org/`, verifies both compressed `.bz2` and decompressed `.dll` SHA-256 digests, and loads it via `LoadLibraryExW(..., LOAD_LIBRARY_SEARCH_SYSTEM32)`. Disabling the setting immediately stops active L4 encoding and aborts any in-flight download.
- **Official License Source**: `https://www.openh264.org/BINARY_LICENSE.txt`

### Complete Verbatim Cisco OpenH264 Binary License (`BINARY_LICENSE.txt` v1.0)

```text
-------------------------------------------------------
About The Cisco-Provided Binary of OpenH264 Video Codec
-------------------------------------------------------

Cisco provides this program under the terms of the BSD license.  

Additionally, this binary is licensed under Cisco's AVC/H.264 Patent Portfolio License from MPEG LA, at no cost to you, provided that the requirements and conditions shown below in the AVC/H.264 Patent Portfolio sections are met.  

As with all AVC/H.264 codecs, you may also obtain your own patent license from MPEG LA or from the individual patent owners, or proceed at your own risk.  Your rights from Cisco under the BSD license are not affected by this choice.  

For more information on the OpenH264 binary licensing, please see the OpenH264 FAQ found at http://www.openh264.org/faq.html#binary 

A corresponding source code to this binary program is available under the same BSD terms, which can be found at http://www.openh264.org

-----------
BSD License
-----------

Copyright (c) 2014 Cisco Systems, Inc.

All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.  IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

-----------------------------------------
AVC/H.264 Patent Portfolio License Notice
-----------------------------------------

The binary form of this Software is distributed by Cisco under the AVC/H.264 Patent Portfolio License from MPEG LA, and is subject to the following requirements, which may or may not be applicable to your use of this software: 

THIS PRODUCT IS LICENSED UNDER THE AVC PATENT PORTFOLIO LICENSE FOR THE PERSONAL USE OF A CONSUMER OR OTHER USES IN WHICH IT DOES NOT RECEIVE REMUNERATION TO (i) ENCODE VIDEO IN COMPLIANCE WITH THE AVC STANDARD ("AVC VIDEO") AND/OR (ii) DECODE AVC VIDEO THAT WAS ENCODED BY A CONSUMER ENGAGED IN A PERSONAL ACTIVITY AND/OR WAS OBTAINED FROM A VIDEO PROVIDER LICENSED TO PROVIDE AVC VIDEO.  NO LICENSE IS GRANTED OR SHALL BE IMPLIED FOR ANY OTHER USE.  ADDITIONAL INFORMATION MAY BE OBTAINED FROM MPEG LA, L.L.C. SEE HTTP://WWW.MPEGLA.COM

Accordingly, please be advised that content providers and broadcasters using AVC/H.264 in their service may be required to obtain a separate use license from MPEG LA, referred to as "(b) sublicenses" in the SUMMARY OF AVC/H.264 LICENSE TERMS from MPEG LA found at http://www.openh264.org/mpegla

---------------------------------------------
AVC/H.264 Patent Portfolio License Conditions
---------------------------------------------

In addition, the Cisco-provided binary of this Software is licensed under Cisco's license from MPEG LA only if the following conditions are met:

1. The Cisco-provided binary is separately downloaded to an end user's device, and not integrated into or combined with third party software prior to being downloaded to the end user's device;

2. The end user must have the ability to control (e.g., to enable, disable, or re-enable) the use of the Cisco-provided binary;

3. Third party software, in the location where end users can control the use of the Cisco-provided binary, must display the following text:

       "OpenH264 Video Codec provided by Cisco Systems, Inc."

4.  Any third-party software that makes use of the Cisco-provided binary must reproduce all of the above text, as well as this last condition, in the EULA and/or in another location where licensing information is to be presented to the end user.  
 


                          v1.0
```

---

## 2. Rust Workspace & Desktop Shell Direct Dependencies (`Cargo.toml` / `Cargo.lock`)

All workspace crates (`Cargo.lock`, registry-checksum verified) and `apps/desktop-ui/src-tauri` (`Cargo.lock`, registry-checksum verified) use permissive open-source licenses:

| Component | Version Range | License | Usage |
|---|---|---|---|
| `ring` | `0.17` | Apache-2.0 / ISC / OpenSSL-style | AEAD, HKDF-SHA256, HMAC-SHA256, ECDH-P256, Ed25519 |
| `rustls` | `0.23` | Apache-2.0 OR ISC OR MIT | LAN TLS 1.3/1.2 transport |
| `rcgen` | `0.13` | MIT OR Apache-2.0 | Host self-signed TLS identity generation |
| `rusty-opus` | `1.2.1` | BSD-3-Clause | Pure-Rust RFC 6716 / RFC 8251 Opus audio encoder (zero C/FFI dependencies) |
| `serde` / `serde_json` | `1` | MIT OR Apache-2.0 | IPC and control JSON serialization |
| `base64` | `0.22` | MIT OR Apache-2.0 | Base64URL encoding for tokens and certificates |
| `subtle` | `2.6` | BSD-3-Clause | Constant-time equality comparisons |
| `image` | `0.25` | MIT OR Apache-2.0 | Clipboard BMP/JPEG/PNG/WebP transcoding |
| `qrcode` | `0.14` | MIT OR Apache-2.0 | Desktop pairing QR SVG generation |
| `windows` / `windows-core` | `0.62` | MIT OR Apache-2.0 | Win32 / DXGI / D3D11 / Media Foundation / WASAPI / WinHTTP / SCM bindings |
| `tauri` / `tauri-build` | `2` | MIT OR Apache-2.0 | Desktop UI shell and system tray integration |
| `tempfile` (dev/test only) | `3` | MIT OR Apache-2.0 | Sandboxed test directories |

### Desktop UI Frontend Packages (`apps/desktop-ui/package.json`)

| Package | Version | License | Usage |
|---|---|---|---|
| `@tauri-apps/api` | `^2.5.0` | MIT OR Apache-2.0 | Desktop frontend IPC bridge |
| `@tauri-apps/cli` (dev) | `^2.5.0` | MIT OR Apache-2.0 | Build tooling |
| `typescript` / `vite` / `vitest` (dev) | `5.8` / `6.2` / `3.0` | Apache-2.0 / MIT | Build, typecheck, and unit testing |

---

## 3. Android Application Direct Dependencies (`apps/android/app/build.gradle.kts`)

| Component | Version | License | Usage |
|---|---|---|---|
| `sherpa-onnx` Android AAR (`sherpa-onnx-2.0.1.aar`) | `2.0.1` | Apache-2.0 | On-device offline streaming ASR runtime (JNI `arm64-v8a`) |
| Offline ASR Model (`x-asr-480ms-v1`, from `sherpa-onnx-x-asr-480ms-streaming-zipformer-transducer-zh-en-punct-int8-2026-06-05.tar.bz2`) | `2026-06-05` | Apache-2.0 (per upstream release) | Bundled offline streaming Chinese/English speech recognition model |
| `com.journeyapps:zxing-android-embedded` | `4.3.0` | Apache-2.0 | Pairing QR camera scanner |
| `com.google.zxing:core` | `3.5.3` | Apache-2.0 | QR decoding core |
| `androidx.core:core` | `1.13.1` | Apache-2.0 | Android compatibility helpers |
| `junit:junit` / `org.json:json` (test only) | `4.13.2` / `20240303` | EPL-1.0 / JSON License | JVM unit testing |

---

## 4. Audio & Future Media Components

- **Opus** (`RFC 6716`, BSD-3-Clause, royalty-free patent license at `https://opus-codec.org/license/`): Implemented for remote computer audio streaming via pure-Rust `rusty-opus 1.2.1` (Windows host encoder) and Android OS-native `MediaCodec("audio/opus")` (zero additional native binaries or permissions).
- **AV1** (AOMedia Patent License 1.0 participant grant at `https://aomedia.org/license/patent-license/`): Reserved for future OS-native hardware codec integration.
