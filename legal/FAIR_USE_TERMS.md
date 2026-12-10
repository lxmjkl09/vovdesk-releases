# Fair Use Terms (Free and Paid Relay Tiers) — vovdesk

---

## 1. Permanently Unrestricted Local and Direct Connections

The following connection paths do not consume managed commercial relay bandwidth and are not subject to relay data quotas:
- **Local Area Network (LAN)** direct connections (encrypted UDP/TLS);
- **Direct Peer-to-Peer (P2P)** WAN connections (IPv6 direct or NAT-traversed UDP direct);
- **Self-Hosted Private Relay** connections operated on your own infrastructure.

## 2. Managed Commercial Relay Fair Use

When symmetric or multi-exit CGNAT networks prevent direct P2P connectivity, `vovdesk` may route end-to-end encrypted traffic through managed BGP relay servers:
- **Free Tier**: Intended for personal, interactive remote desktop sessions under published baseline frame-rate/bitrate caps and monthly fair-use bandwidth allowances;
- **Paid / Pro Tier**: Provides higher sustained bitrate/frame-rate limits and priority relay routing for heavy interactive productivity, coding, and high-refresh workflows.

## 3. Prohibited Abuse of Managed Relay Infrastructure

To protect low latency and reliability for all users, you may **NOT** use managed `vovdesk` relay servers to:
1. Run automated, unattended 24/7 continuous video streaming, bulk file distribution, cryptocurrency mining coordination, or non-interactive bandwidth-exhaustion loops;
2. Resell, proxy, or tunnel third-party network traffic unrelated to interactive `vovdesk` remote desktop sessions;
3. Attempt to flood, probe, spoof, or overload signaling or relay slots (automated rate limits and slot eviction caps apply).

## 4. Enforcement

Accounts or clients exhibiting abusive traffic patterns on managed relay nodes may be rate-limited, temporarily throttled, or suspended from managed relay access without affecting local LAN functionality.
