# Two-Way OSC API Documentation
The following is a list of open sound control messages that an OSC client can send to manipulate the soundboard into doing various things. Also, a list of open sound control messages sent by CasterSoundboard to the update OSC client.

## Definitions
`<player-name>`:= Name of player on the **currently** selected and active **soundboard tab**.

## Notes
* All possible `<player-name>` names are:
```
1 | 2 | 3 | 4 | 5 | 6 | 7 | 8
Q | W | E | R | T | Y | U | I
A | S | D | F | G | H | J | K
Z | X | C | V | B | N | M | ,
```
## Global OSC Message Commands (Inbound)
Kill **all** soundboards (stop all sounds).

**ADDRESS**
```
/glo/m/all_p_s/stop
```
**VALUE (int)**
```
<1>
```
---
Toggle audio ducking.

**ADDRESS**
```
/glo/m/audio_d_s
```
**VALUE (int)**
```
<0 or 1>
```
---
Switch to next tab.

**ADDRESS**
```
/glo/m/current_tab/next
```
**VALUE (int)**
```
<1>
```
---
Switch to previous tab.

**ADDRESS**
```
/glo/m/current_tab/prev
```
**VALUE (int)**
```
<1>
```
---
Make CasterSoundboard update/refresh the OSC client's user interface.

**ADDRESS**
```
/glo/sync
```
**VALUE (int)**
```
<1>
```
---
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
Change track position (percentage based).


**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/track_position_percent
```
**VALUE (float)**
```
<0.0 through 1.0>
```
---
Play a sound from the beginning.

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/play
```
**VALUE (int)**
```
<1>
```
---
Pause.

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/pause
```
**VALUE (int)**
```
<1>
```
---
Play a sound from where you paused.

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/resume
```
**VALUE (int)**
```
<1>
```
---
Stop a sound.

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/play_state/stop
```
**VALUE (int)**
```
<1>
```
---
Toggle looping a sound.

**ADDRESS**
```
/castersoundboard/board/<tab-name>/player/<player-name>/modify/loop_state
```
**VALUE (int)**
```
<0 or 1>
```
---