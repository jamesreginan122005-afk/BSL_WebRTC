# Multi-Participant WebRTC & WebSocket Video Calling (BSL v1.3.4)

A group video calling app built on **Bonezegei Scripting Language (BSL) v1.3.4**. It uses WebSocket signaling (`app.bzg`) and a WebRTC **mesh** topology in `public/index.html` to support up to **5 simultaneous participants** with **no login required**. Includes a full UI/UX redesign: responsive video grid, status bar, participant counter, and media controls (mic/camera).

- Starter repo: https://github.com/msuit-ph/BSL_WebRTC
- Runtime: BSL v1.3.4
- Max participants: 5 (mesh)

---

## 1. Project Overview & Group Members

Mesh WebRTC call: each participant opens a `RTCPeerConnection` to every other participant. The BSL server only relays signaling messages (offer/answer/ICE) over WebSocket — media is peer-to-peer.

| Name | GitHub Username | Contributions |
|------|-----------------|---------------|
| (Your Name) | @yourhandle | Backend `app.bzg` (dynamic peers, targeted relay, disconnect handling), README |
| (Member 2) | @member2 | Frontend multi-peer map + ICE queues, video grid |
| (Member 3) | @member3 | UI redesign (header, controls, responsive grid) |
| (Member 4) | @member4 | Mic/camera toggle logic, testing |
| (Member 5) | @member5 | Screenshots, terminal logs, QA |

> Solo? Replace the table with one row and note "Solo — tested with 2 devices/accounts."

---

## 2. Setup & Installation

### Update BSL to v1.3.4
**Windows:** Uninstall old BSL → Microsoft Store → install/update *Bonezegei Scripting Language* → verify:
```bash
bonezegei --version   # must print v1.3.4
