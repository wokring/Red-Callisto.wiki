Several milestones of progress have been developed to ensure the success and progress of the project can be tracked. These include:

1). Base 1 can get the accelerometer data from mobile 1. This will be achieved by having mobile 1 capable of generating the accelerometer values, making itself advertisable under BLE operations and then having base 1 connecting to it and subscribing for notifications.

2). Base 1 can get RSSI data from base 2. Similar to above case but change accelerometer data to RSSI data.

3). Base 1 can send the RSSI and accelerometer data to base 2. Similar case to 1) but will now have RSSI and accelerometer data as the *data field. 

4). Audio can be played at base 2. This will be achieved by sending a pure square wave to an analogue speaker with an amplifier.

5). Audio can be modified using RSSI and accelerometer data. The RSSI will affect the play back speed, with the closer base 2 and base 3 are then the faster the audio will playback and subsequently the further away the two are the slower the audio will play back. 
The accelerometer data on the other hand will affect the frequency by changing the pitch based on what level of rotation the board has currently experienced. 

6). The GUI can show the current playback speed and frequency (pitch) based on the RSSI and accelerometer data. This will be achieved by having an icon for the frequency and playback speed update (visually) based on what the current frequency and playback speed for audio generation is