# Multi-Participant WebRTC & WebSocket Video Calling

## 1. Project Overview & Group Members

**Project Overview:**
A multi-participant video calling application built on Bonezegei Scripting Language (BSL) v1.3.4. It uses WebRTC mesh topology to connect up to 5 participants simultaneously without requiring a login. The backend (`app.bzg`) serves as a WebSocket signaling server, while the frontend (`public/index.html`) manages peer-to-peer connections and a fully redesigned user interface.

**Group Members:**

| Name | GitHub Username | Specific Contributions |
| :--- | :--- | :--- |
| [Your Name] | @[yourhandle] | Backend `app.bzg` signaling (dynamic peers, relay, disconnect) |
| [Member 2] | @[member2] | Frontend multi-peer map, WebRTC logic in `index.html` |
| [Member 3] | @[member3] | UI Redesign (header, responsive grid, media controls) |

*(Note: Replace the names above with your actual group members. If working solo, list yourself and note "Solo Status".)*

---

## 2. Setup & Installation Guide

**1. Update BSL to v1.3.4 (Linux/Codespaces):**
```bash
wget https://github.com/bonezegei/Bonezegei_Scripting_Language/raw/refs/heads/main/Release/Latest/Bonezegei-x86.deb
sudo apt update && sudo apt install -y ./Bonezegei-x86.deb
bonezegei --version # Verify it shows v1.3.4

mkdir -p cert
openssl req -x509 -newkey rsa:4096 -keyout cert/key.pem -out cert/cert.pem -sha256 -days 365 -nodes -subj "/CN=localhost"

bzg install
bzg run # (Use 'sudo bzg run' on Linux if binding to port 443)

MAX_PEERS = 5
peers = {}

server.onConnect("/signal", function(client)
    // Check capacity
    count = 0
    for k in peers { count = count + 1 }
    if count >= MAX_PEERS {
        client.send("full")
        client.close()
        return
    }
    
    id = "p" + (count + 1)
    peers[id] = client
    
    // Send existing peers to the newcomer, notify others
    client.send({type:"welcome", id:id, peers:peerList()}.toJson())
    broadcast({type:"peer-joined", peerId:id}, id)

    // Targeted Relay: Only send to the specified recipient
    client.onData(function(data)
        msg = json.parse(data)
        if msg["to"] != null && peers[msg["to"]] != null {
            peers[msg["to"]].send(msg.toJson()) 
        }
    end)

    // Handle disconnect
    client.onDisconnect(function()
        peers.remove(id)
        broadcast({type:"peer-left", peerId:id}, id)
    end)
end)
