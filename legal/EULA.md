# End User License Agreement (EULA) — vovdesk

**Effective Date**: 2026-12-10 (Public Beta)  
**Software**: `vovdesk` (Windows Host / Desktop Shell and Android Controller Applications)  
**Copyright**: All Rights Reserved. Proprietary software unless expressly noted for third-party components in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

## 1. Grant of License

Subject to your compliance with this Agreement, the licensor grants you a limited, revocable, non-exclusive, non-transferable license to install and use the `vovdesk` client and host software solely on devices that you own or are explicitly authorized to administer.

## 2. Restrictions and Authorized Remote Access

You agree that you will **NOT**:
1. Reverse engineer, decompile, disassemble, or attempt to derive source code from the proprietary portions of `vovdesk`, except to the extent expressly permitted by mandatory applicable law;
2. Redistribute, resell, rent, lease, or sublicense `vovdesk` binaries without prior written permission;
3. Use `vovdesk` to access, monitor, control, or exfiltrate data from any computer or device without the explicit, informed authorization of the device owner;
4. Circumvent security controls, cryptographic signature verification, privilege boundaries, or fair-use relay bandwidth quotas.

You bear sole legal and operational responsibility for obtaining and maintaining authorization on every remote device you pair with or control via `vovdesk`.

## 3. Operating Modes and System Privileges (Windows)

`vovdesk` offers two distinct Windows host operating modes:
- **Standard User Mode (No UAC Required)**: Runs under your standard signed-in Windows user account with per-user configuration under `%APPDATA%\vovdesk`. Does not require administrator privileges and cannot capture or inject input across Windows lock screen or UAC secure desktop prompts.
- **Commercial System Service Mode (`LocalSystem`)**: Optional mode installed via the full-system installer into protected `Program Files` with isolated configuration under `C:\ProgramData\vovdesk`. Enables unattended reboot access, lock screen / UAC secure desktop interaction, and Ctrl+Alt+Del (SAS) injection while dropping privileges to the active console user for received file writes. Switching modes uses strictly isolated host identities and requires explicit re-pairing.

## 4. Software Updates

- **Direct Distribution Track**: Applications distributed directly from official release channels support cryptographically verified (Ed25519 + SHA-256) in-app update checks and user-confirmed upgrades.
- **App Store Distribution Track**: Applications distributed via official app stores (such as Google Play or Apple App Store) receive updates solely through the respective store platform and do not contain in-app package installation functionality.

## 5. Disclaimer of Warranties and Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, OR NON-INFRINGEMENT. IN NO EVENT SHALL THE LICENSOR BE LIABLE FOR ANY INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR PUNITIVE DAMAGES, OR LOSS OF DATA, PROFITS, OR BUSINESS INTERRUPTION ARISING FROM USE OF OR INABILITY TO USE THE SOFTWARE.

## 6. Third-Party Components and Cisco OpenH264 Binary License Notice

`vovdesk` incorporates or optionally interoperates with third-party open-source software listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

In particular, on Windows systems where hardware or OS-provided Media Foundation H.264/H.265 encoding is unavailable, `vovdesk` provides an optional user-controlled L4 fallback that downloads Cisco's official precompiled OpenH264 binary directly from `https://ciscobinary.openh264.org/` (never bundled inside offline installers). Users may enable, disable, or re-enable this fallback at any time in desktop settings. Per Condition 4 of Cisco's `BINARY_LICENSE.txt`, the complete verbatim Cisco OpenH264 Binary License Notice and Conditions are reproduced below and in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md):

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
