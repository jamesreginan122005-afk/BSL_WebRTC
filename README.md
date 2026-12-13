# Guild Camp: Monster Hunter-Themed WebRTC Video Call (Bonezegei)

## 1. Project Overview & Group Members
Guild Camp is a "hunting party" video call for up to five people, built on [msuiit-ph/BSL_WebRTC](https://github.com/msuiit-ph/BSL_WebRTC), which supports two. The Bonezegei server relays signaling over a secure WebSocket; audio and video travel directly between browsers (mesh WebRTC).

| Member | GitHub username | Contributions |
|---|---|---|
| _Full name_ | @_username_ | _e.g. signaling server (`app.bzg`)_ |
| _Full name_ | @_username_ | _e.g. WebRTC client logic_ |
| _Full name_ | @_username_ | _e.g. UI redesign_ |
| _Full name_ | @_username_ | _e.g. testing and screenshots_ |
| _Full name_ | @_username_ | _e.g. documentation_ |

_Delete unused rows. Solo: keep one row and write "Solo project"._

## 2. Setup & Installation Guide
Requirements: Bonezegei v1.3.4, OpenSSL, and a modern browser with a camera and microphone.

```bash
git clone https://github.com/YOUR-USERNAME/BSL_WebRTC.git
cd BSL_WebRTC
bonezegei --version
bzg install

# generate a self-signed certificate (the cert folder is not tracked)
mkdir cert
openssl req -x509 -newkey rsa:4096 -nodes -days 365 -keyout cert/key.pem -out cert/cert.pem -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

bzg run
```
Open `https://localhost` and accept the browser's self-signed certificate warning. To join from other devices on your network, add `,IP:<your-LAN-IP>` to `subjectAltName`, regenerate, and open `https://<your-LAN-IP>`.

Never commit your private key. The `cert` folder is removed from tracking; keep `cert/` and `lib/` in `.gitignore`.

The TURN relay is optional. Set `TURN_USER` and `TURN_PASS` in `public/index.html` locally, and do not commit real credentials.

## 3. WebRTC & WebSocket Implementation and UI Redesign

### Server implementation (`app.bzg`)
The starter tracked two clients in `peer1` and `peer2`. We replaced them with an array of five slots, where `-1` means empty.
```js
var MAX = 5;
var slots = [-1, -1, -1, -1, -1];
```

**Joining.** `countPeers()` counts the occupied slots, and a sixth client receives `full`. Otherwise, each existing participant is told about the newcomer, and the newcomer takes a free slot and receives its own ID with the list of peers already in the call.
```js
server.send(slots[i], "{\"type\":\"peer-joined\",\"peerId\":" + clientId + "}");
```
```js
slots[free] = clientId;
server.send(clientId, "{\"type\":\"welcome\",\"id\":" + clientId + ",\"peers\":[" + list + "]}");
```

**Targeted relay.** With several participants, each signaling message must reach one specific peer. The client sends `<targetId>|<json>`. The server reads the ID before the first `|` and forwards the message only to that participant, adding the sender's ID in front. The recipient therefore gets `<senderId>|<targetId>|<json>`.
```js
var target = substr(message, 0, bar);
for (var i = 0; i < MAX; i = i + 1) {
    if (slots[i] != -1 && slots[i] != clientId && slots[i] == target) {
        server.send(slots[i], "" + clientId + "|" + message);
    }
}
```

**Leaving.** The server frees the slot and sends `peer-left` to everyone still in the call, so their browsers can remove that participant.
```js
server.send(slots[j], "{\"type\":\"peer-left\",\"peerId\":" + clientId + "}");
```

### Client implementation (`public/index.html`)
The browser keeps one `RTCPeerConnection` per remote hunter in `peers`, so each participant in a full party holds four connections (mesh WebRTC).

**Creating a connection.** Each new connection receives the local audio and video tracks, gets its own video tile, and sends ICE candidates only to that peer.
```js
const pc = new RTCPeerConnection({ iceServers });
peers[id] = pc;
queues[id] = [];
stream.getTracks().forEach(track => pc.addTrack(track, stream));
```

**Who sends the offer.** The newcomer receives `welcome` and offers to everyone already in the call. Existing participants receive `peer-joined`, prepare a connection and answer. This keeps both sides from offering at once.
```js
for (const id of msg.peers) {
  const pc = createPeer(id);
  const offer = await pc.createOffer();
  await pc.setLocalDescription(offer);
  if (gen === generation && peers[id] === pc) relay(id, { type: "offer", description: pc.localDescription });
}
```

**Sending and reading messages.** `relay` adds the target ID. Incoming relayed messages look like `<from>|<to>|<json>`, so the client reads the sender and strips both prefixes before parsing.
```js
socket.send(to + "|" + JSON.stringify(obj));
```
```js
const a = text.indexOf("|");
const from = Number(text.slice(0, a));
const rest = text.slice(a + 1);
await onSignal(from, JSON.parse(rest.slice(rest.indexOf("|") + 1)));
```

**Early ICE candidates** that arrive before the remote description are queued, then added by `flush()`.
```js
if (pc.remoteDescription) await pc.addIceCandidate(data.candidate);
else queues[from].push(data.candidate);
```

**Mic and camera state.** Toggling a track sends a `state` message to every peer, which updates the "Mic muted" label and the "Camera is off" placeholder on their screens.
```js
track.enabled = !track.enabled;
renderToggles();
Object.keys(peers).forEach(sendState);
```

**Connectivity.** The client uses STUN servers, and adds a Metered TURN relay for phones and strict networks when a TURN password is configured.

### UI redesign: Monster Hunter theme
The interface is styled as a hunters' guild camp, with dark brown panels, gold borders and accents, an emblem and serif headings.

| Element | Starter | Guild Camp |
|---|---|---|
| Header | "Video call" | "Guild Camp, Hunting party video call" with emblem |
| Video tiles | "You" and "Other participant" | Gold-framed cards labeled "You", "Hunter 1", "Hunter 2", and so on |
| Connection state | One status line | "Party linked" indicator and a "linked" badge on each remote tile |
| Participant count | None | "Active participants" counter in the header |
| Microphone and camera | No controls | "Mic on" and "Camera on" buttons, with a "Mic muted" label on remote tiles |
| Join and leave | "Join call", "Leave call" | "Join quest", "Leave quest" in a bottom control bar |

## 4. Terminal Output Logs
Run in Windows PowerShell.

`bonezegei --version`:
```text
PS C:\Projects\BSL_WebRTC> bonezegei --version
Bonezegei Script Interpreter v1.3.4
Author: Jofel A. Batutay (Bonezegei)
Build Version: v1.3.4a (New Repo)
Platform: Windows
```
`bzg install`:
```text
PS C:\Projects\BSL_WebRTC> bzg install
Reading dependencies from package.json...
 Installed   'http' for arch=x86
```
`bzg run`:
```text
PS C:\Projects\BSL_WebRTC> bzg run
Running 1 script(s) concurrently...
[bzg run] Starting 'start': bonezegei app.bzg
WebRTC example listening on https://localhost
```

## 5. Application Screenshots

**Four hunters in a live call**, two of them with muted mics:

![Guild Camp with four participants](docs/screenshots/git_2.png)

**Three hunters in a live call:**

![Guild Camp with three participants](docs/screenshots/git1.png)

## License
MIT, as in the starter repository.
