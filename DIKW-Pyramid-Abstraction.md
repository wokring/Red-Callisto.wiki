<img width="2083" height="1186" alt="image" src="https://github.com/user-attachments/assets/318d0440-e13e-478c-b816-6d72b1eaee0b" />
Source: https://www.jeffwinterinsights.com/insights/dikw-pyramid

Data: -50dB, -52dB, -60dB, -77dB, -80dB
(0, 0, 9.8), (0, 9.8, 0), (0, 0, -9.8), (0, -9.8, 0), (0, 0, 9.8)


Context: Raw RSSI and accelerometer data

Knowledge: A lower (closer to 0) RSSI value will indicate that the signal is stronger (i.e the two devices are closer) whereas a higher (further from 0, on the -ve side) will indicate that the devices are further away. Thus, it can be seen that the two devices are getting further away as the RSSI values are getting further from 0. 
Accelerometer data is presented in the form of (x, y, z). Thus, by looking at the data, it can be seen that the accelerometer (board) is initially in the +ve z axis, then +ve y, then -ve z, then -ve y and then back to +ve z.

Wisdom: Will use these RSSI and accelerometer values to change the playback speed and frequency (respectively) of the song being played. Thus, from the song's current playback speed and frequency (pitch) will be able to deduce the distance of base 1 from base 2 and what rotation (plane) the accelerometer is facing on mobile 1.  