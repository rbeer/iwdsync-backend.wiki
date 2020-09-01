# Websocket API

## /ws/caster/{caster}

Endpoint for casters to send commands to viewers.

Requires session (/admin) and logged in user being assigned to Caster with `url_path == {caster}`

### Messages
##### HEARTBEAT
```js
⇧ { "type":"HEARTBEAT", "youtube_time": Number }
```
```js
⇩ { "status": "ok" }
```

Send value of [player.getCurrentTime()](https://developers.google.com/youtube/iframe_api_reference#getCurrentTime) to server and relay value to connected viewers.

##### CONTROL

```js
⇧ { "type":"CONTROL", "action": <"PLAY", "PAUSE", "SET_VIDEO">[, "videoId": String]}
```
Send changes to the [player's state](https://developers.google.com/youtube/iframe_api_reference#getPlayerState) to server and relay to connected viewers. Valid values for `action` are `"PLAY"`, `"PAUSE"` and `"SET_VIDEO"`. The latter also expects a `videoId` field in the message.

---

## /ws/viewer/{caster}

Endpoint for viewers to receive commands from caster.

### Messages
##### HEARTBEAT
```js
⇩ { "type":"HEARTBEAT", "youtube_time": Number }
```
Receives `HEARTBEAT` messages whenever caster updates `youtube_time`. Use the value - plus Twitch's broadcaster delay - for [player.seekTo()](https://developers.google.com/youtube/iframe_api_reference#seekTo) to synchronize with the caster.

##### CONTROL
```js
⇩ { "type":"CONTROL", "action": <"PLAY", "PAUSE", "SET_VIDEO">[, "videoId": String]}
```
Receives `CONTROL` messages sent by caster. Forward to [player.playVideo|pauseVideo](https://developers.google.com/youtube/iframe_api_reference#playVideo). `"SET_VIDEO"` messages ialso send the new `videoId`.
