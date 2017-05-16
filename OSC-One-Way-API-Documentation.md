# One-way API Documentation
The following is a list of open sound control messages that can manipulate the soundboard into doing various things.

## OSC Address Formats + Examples
### How to target a tab currently on the soundboard
**SOUNDBOARD ADDRESS FORMAT:**
```
/castersoundboard/board/<tab-name>
```
As an example, let's say use have a soundboard with multiple tabs open and you want to target a particular tab on it.


![](http://i.imgur.com/dRJeNAKg.png)


For the sake of example, let's say you wanna target the "Jar Jar Binks" tab. You would do that by using the following address in your OSC message:
```
/castersoundboard/board/Jar Jar binks
```


**PLAYER ADDRESS FORMAT:**
```
/castersoundboard/board/<tab-name>/player/<player-name>
```

To play a sound on a board you also need to target a particular player.


![](http://i.imgur.com/7dEoITe.png)


If you wanted to play the clip "What meesa saying" on player "W", you would need to target that player with the following address:
```
/castersoundboard/board/Jar Jar binks/player/W
```