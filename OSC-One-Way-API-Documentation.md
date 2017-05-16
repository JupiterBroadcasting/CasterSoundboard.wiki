# One-way API Documentation
The following is a list of open sound control messages that can manipulate the soundboard into doing various things.

## Player OSC Message Commands
Change volume.

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/volume
```
**VALUE (float)**
```
<0.0 through 1.0>
```
---
Track position (percentage based)


**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/track_position_percent
```
**VALUE (float)**
```
<0.0 through 1.0>
```
---
Play a sound from the beginning:

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/play
```
**VALUE (int)**
```
<0 or 1>
```
---
Pause:

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/pause
```
**VALUE (int)**
```
<0 or 1>
```
---
Play a sound from where you paused:

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/resume
```
**VALUE (int)**
```
<0 or 1>
```
---
Stop a sound:

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/stop
```
**VALUE (int)**
```
<0 or 1>
```
---