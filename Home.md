### Installing the package

The package can be installed from PyPI:  
`pip install wedo2`

### Connecting to WeDo 2.0

`from wedo2.smarthub import Smarthub`  
`hub = Smarthub()`

### Giving commands to WeDo 2.0

**Motor commands**  
Turn motor clockwise with 80% power: `hub.turn_motor(80)`  
Turn motor counterclockwise with 20% power: `hub.turn_motor(-20)`  
Stop motor from turning (brake): `hub.motor_brake()`  
Stop motor from turning and let it stop with inertia: `hub.motor_drift()`

**Piezo Tone Player commands**  
Play a note at 440 Hz for 5 seconds (5000 ms): `hub.play_frequency(440, 5000)`  
Play a 4th octave E note for 3 seconds (3000 ms): `hub.play_note(5, 4, 3000)`  
Stop piezo tone player: `hub.stop_playing()`  


### Disconnecting from WeDo 2.0
`hub.disconnect()`

### Further and more detailed documentation can be found in [smarthub.py](https://github.com/jannopet/LEGO-WeDo-2.0-Python-SDK/blob/master/wedo2/smarthub.py) file