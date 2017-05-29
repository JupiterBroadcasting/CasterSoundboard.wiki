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

## Example script using two-way communication
This script is from a [gist](https://gist.github.com/maelstrom59/9d2c077d4b50052af0d638f0ac19f1d0), the raw text can be [downloaded here](https://gist.githubusercontent.com/maelstrom59/9d2c077d4b50052af0d638f0ac19f1d0/raw/6c225d9d117801a9610ff9258880bd8c2bac6462/csb_osc_comms.py).

For this to work, you'll need to set the `Outbound Traffic` client IP address to `127.0.0.1` in the OSC settings dialog in CasterSoundboard.
Save the script as a Python file like `csb_osc_comms.py` then run it with `python3 csb_osc_comms.py`.
When running, it will print any OSC message sent by CasterSoundoard as well as send a start/stop command to an associated player when you press a key on your keyboard. Send a `.` to quit the program.

```python
#!/usr/bin/env python3
import threading
from sys import exit

from pythonosc import dispatcher
from pythonosc import osc_server
from pythonosc import udp_client


def global_information(addr, val):
    addr = addr.split('/')

    if addr[3] == 'audio_d_s':
        print('Global: Duck state = {}'.format(bool(val)))
    elif addr[3] == 'label':
        if addr[4] == 'tab_name':
            print('Global: Tab name = {}'.format(val))


def player_information(addr, val):
    addr = addr.split('/')
    key = addr[2]

    if addr[4] == 'vol':
        print('{}: Volume = {:.2f}%'.format(key, val*100))
    elif addr[4] == 't_p_p':
        print('{}: Track position = {:.2f}%'.format(key, val*100))
    elif addr[4] == 'l_s':
        print('{}: Set to loop = {}'.format(key, bool(val)))
    elif addr[4] == 'label':
        if addr[5] == 'tr_name':
            print('{}: Track name = {}'.format(key, val))
        elif addr[5] == 'time':
            print('{}: Track position = {}'.format(key, val))
        elif addr[5] == 'p_s':
            print('{}: Play state = {}'.format(key, val))


dispatcher = dispatcher.Dispatcher()
dispatcher.map('/glo/*', global_information)
dispatcher.map('/cbp/*', player_information)

server = osc_server.ThreadingOSCUDPServer(('127.0.0.1', 9000), dispatcher)
server_thread = threading.Thread(target=server.serve_forever)
server_thread.daemon = True
server_thread.start()

client = udp_client.SimpleUDPClient('127.0.0.1', 5051)


while True:
    command = input('Press a key to start/stop ("." to exit)...\n')
    if command == '.':
        exit()
    else:
        client.send_message('/cbp/{}/m/p_s/play_stop'.format(command), 1)
```

## Further information
You should now be up and running! Check out the following pages for more information:
* [API overview](Open-Sound-Control-APIs)
* [API quick reference](OSC-API-Quick-Reference)
* [one-way commmands](OSC-One-Way-API-Documentation)
* [two-way commmands](OSC-Two-Way-API-Documentation)
