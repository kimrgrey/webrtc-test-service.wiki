# Signaling Websocket Protocol

## Registering User

Send `register`, no data.

Receive `registered`, data `{ id: <user id> }`.

## Room Interactions

### Joining Room

Send `join`, data `{ id: <room id> }`.

Receive `members`, data

    {
      <member id>: { id: <member id> },
      ...
    }

Other members will receive `joined`, data `{ id: <new member id> }`.

### Leaving Room

Send `leave`, no data.

Other members will receive `left`, data `{ id: <member id> }`.

### WebRTC Data Transmission

Send `webrtc`, data

    {
      type: <message type>,
      sender: <sender user id>,
      receiver: <receiver user id>,
      <payload>
    }

Message types are `video-offer`, `video-answer`, `new-ice-candidate`.

Message payload for `video-offer` and `video-answer` - `sdp: <SDP string>`.

Message payload for `new-ice-candidate` - `candidate: <ICE candidate string>`.

### Text Messaging

Send `message`, data

    {
      sender: <user id>,
      text: <message text>
    }

Other members will receive message with same structure.

### Audio and Video Toggle Notifications

Send `toggle-audio`, data `{ sender: <user id>, on: <boolean value> }`.

Other members will receive message with same structure.

Send `toggle-video`, data `{ sender: <user id>, on: <boolean value> }`.

Other members will receive message with same structure.
