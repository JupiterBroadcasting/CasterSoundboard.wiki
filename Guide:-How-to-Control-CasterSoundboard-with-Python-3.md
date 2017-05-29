# How to Control CasterSoundboard with Python 3

## Steps to send a one-way message
1. Install [python-osc](https://github.com/attwad/python-osc) from the command-line (requires python3):
```bash
pip3 install python-osc
```
2. Open up CasterSoundboard

3. Create a new tab called `test` *

4. Add a sound to the `1` key *

5. Open the OSC settings dialog by pressing the <img src="https://raw.githubusercontent.com/JupiterBroadcasting/CasterSoundboard/master/CasterSoundboard/res/img/open_sound_control.png" alt="OSC Settings" width="20" height="20"> button**

6. Click `Start`

7. `Close` the conformation window

8. Open a Python 3 interpreter by invoking one from the command line:
```bash
python3
```

9. Import `pythonosc` and initialise the client:
```python
>>> from pythonosc import udp_client

>>> client = udp_client.SimpleUDPClient('127.0.0.1', 5051)
```

10. Play the clip we added:
```python
>>> client.send_message('/castersoundboard/board/test/player/1/modify/play_state/play', 1)
```

******************************************************************************************************************
\* You don't **need** to follow these steps exactly, you'll just have to adapt some of the later steps if you pick your own names/keys.

\** It doesn't really matter when you do this step, as long as you do it before trying to talk OSC to CasterSoundboard! 

## Further information
You should now be up and running! Check out the following pages for more information:
* [API overview](Open-Sound-Control-APIs)
* [API quick reference](OSC-API-Quick-Reference)
* [one-way commmands](OSC-One-Way-API-Documentation)
* [two-way commmands](OSC-Two-Way-API-Documentation)
