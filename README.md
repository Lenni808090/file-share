# File Share – WebRTC signaling

This repository currently tracks the Node.js signaling server for a two-peer WebRTC file-sharing prototype. The Electron desktop implementation exists in the original workspace but is excluded by .gitignore; it is not present in a fresh clone.

## Start the server

```sh
cd webrtc
npm ci
node server.js
```

The server listens on port 3000 using a WebSocket connection. Rooms live in memory and disappear when their last client disconnects.

## Protocol tutorial

Open two browser console sessions on a local page that permits ws://localhost:3000. In the first:

```js
const sender = new WebSocket("ws://localhost:3000");
sender.onmessage = e => console.log(JSON.parse(e.data));
sender.onopen = () => sender.send(JSON.stringify({
  type: "create-room", roomId: "demo-room"
}));
```

After receiving room-created, in the second:

```js
const receiver = new WebSocket("ws://localhost:3000");
receiver.onmessage = e => console.log(JSON.parse(e.data));
receiver.onopen = () => receiver.send(JSON.stringify({
  type: "join", roomId: "demo-room"
}));
```

Both peers receive peer-joined. The second peer also receives success. A full or missing room returns error and closes the joining socket.

| Message type | Purpose |
| --- | --- |
| create-room | Create a room, first client is sender |
| join | Join existing room as receiver |
| offer / answer / candidate | Relay WebRTC session descriptions / ICE candidates |
| room-created / success / peer-joined / error | Server notifications |

The server forwards signaling data; it does not itself implement file transfer or storage. A complete WebRTC client must establish RTCPeerConnection and a data channel separately. See [webrtc/server.js](webrtc/server.js).

The server is an unauthenticated development prototype; use only locally with dummy room IDs. It does not enforce room membership on every relayed message and has no production security guarantee. No automated test suite is configured. This is a source-derived walkthrough of the current working tree, not a live network test.
