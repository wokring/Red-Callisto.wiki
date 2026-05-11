<img width="2083" height="1186" alt="image" src="https://github.com/user-attachments/assets/318d0440-e13e-478c-b816-6d72b1eaee0b" />
Source: https://www.jeffwinterinsights.com/insights/dikw-pyramid

### Data
Raw RSSI's: -50dB, -52dB, -58dB, -78dB, -80dB

Raw accelerometer data: (0, 0, 9.8), (0, 9.8, 0), (0, 0, -9.8), (0, -9.8, 0), (0, 0, 9.8)


### Context
A lower (closer to 0) RSSI value will indicate that the signal is stronger (i.e the two devices are closer) whereas a higher (further from 0, on the -ve side) will indicate that the devices are further away. Thus, it can be seen that the two devices are getting further away as the RSSI values are getting further from 0. 

Accelerometer data is presented in the form of (x, y, z). Thus, by looking at the data, it can be seen that the accelerometer (board) is initially in the +ve z axis, then +ve y, then -ve z, then -ve y and then back to +ve z.

### Knowledge
Since the accelerometer is located on the board, which in turn is controlled by a human, we can use the accelerometer data to infer in what position the user's hand was. That the board was first flat on the desk (normal), then it was being held by the user pointing to the left, then facing downwards, then pointing to the right and then back to laying on the desk.

We can use RSSI values to determine distance, as we have a formula for it. Thus, we can then use distance, combined with the constant time upon which data is transferred to figure out the speed that the board wielder must have been moving away from the base (or base away from mobile, same thing). 
e.g rssi->distance -> (0.707m, 0.76m, 0.96m, 2.07m, 2.23m). If signals are coming in at 1 signal per second -> (0m/s, 0.053m/s, 0.2m/s, 1.11m/s, 0.16m/s)
Can now see that he was initially stationary, then picked up speed for first 3 seconds then slowed down.

### Wisdom
Will use these RSSI and accelerometer values to change the playback speed and frequency (respectively) of the song being played. Thus, from the song's current playback speed and frequency (pitch) will be able to deduce the distance of base 1 from base 2 and what rotation (plane) the accelerometer is facing on mobile 1.  