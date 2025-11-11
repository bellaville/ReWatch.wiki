# Testing Reasoning

Before moving forward with the program, we must know statistics about our watch that is unpublished, which includes things like accelerometer accuracy, timing drift and more. Below represents comprehensive testing that must be performed in order to ensure the truth of these.

## 1. Time Sync Accuracy

### Background
WearOS watches cannot have their system times modified by a third-party, meaning synching times between the server, the watch and the web browser can result in incorrect results.

### Pre-Testing Requirements
- Capable camera (240Hz +)
- WearOS Watch
- Web Browsing Touch Screen Device
    - Must have Bluetooth

### Test Steps
1. Connect the WearOS watch via Bluetooth to the web browsing device
2. Begin measuring time on the web browsing device
3. Send a message over Bluetooth from the web browsing device to the watch
4. On receipt by the wacth, have the watch send a return message to the web browsing device
5. On receipt by the web browser, stop recording the time and note the delay
6. Rerun steps 2-5 9 more times
7. Rerun steps 2-6, but this time have the watch be the sender of the message
8. Note down the average and standard deviation delay from both the watch and browser
9. Point the camera at both devices and begin recording
10. Send a message from the browser informing the watch to take an action in 2 seconds, along with the average RTT from the browser as observed earlier
11. On receipt by the watch, wait for the time delay sent by the browser minus the RTT / 2
12. Have both the browser and watch screen display an indicator after the specified delay for 1 second
13. Repeat steps 10-12 4 more times
14. Stop recording
15. Note down the delay between the two indicators appearing as per the recorded video

### Passing Criterion
1. Average RTT < 20ms from both the watch and the browser
2. RTT Std. Dev. < 8ms from both the watch and the browser
3. Average indicator delay < 10ms

### Outcomes
This provides confirmation that the two systems can be synced accurately, and thus that reaction time movement data can be meaningfully observed and utilized in testing

## 2. Stationary Accelerometer Accuracy

### Background
No published results exist on the accuracy of the Galaxy Watch 7 accelerometer. Checking the readings at rest can give a reference point of the accuracy of these measurements.

### Pre-Testing Requirements
- WearOS Watch

### Test Steps
1. Place the watch face up on a table
2. Begin observing 100Hz measurements from the X, Y and Z accelerometers for 60 seconds
3. Stop observing data

### Passing Criterion
1. Average absolute acceleration for any direction < 0.01 m/s^2
2. Maximum absolute acceleration for any direction < 0.02 m/s^2
3. Average absolute acceleration for combined reading < 0.015 m/s^2
4. Maximum absolute acceleration for combined reading < 0.025 m/s^2
5. Average acceleration for any direction between -0.005 and 0.005 m/s^2

### Outcomes
The first 4 criterion ensure overall low readings from the watch accelerometers regardless of direction. Meanwhile, the 5th criterion tries to ensure that the acceleration is not skewed in any direction for each of the sensors. This would mean that, statically, the watch accelerometer appears accurate.

## 3 Drop Accelerometer Accuracy

### Background
No published results exist on the accuracy of the Galaxy Watch 7 accelerometer. Checking the readings at a predictable acceleration can give a reference point of the accuracy of these measurements.

### Pre-Testing Requirements
- WearOS Watch
- Tape Measure
- Soft Surface, such as pillows

### Test Steps
1. Place the pillows on the ground
2. Raise the watch to 4.9m above the surface of the pillows
3. Begin watch data collection
4. Drop the watch
5. End watch data collection
6. Repeat steps 2-5 4 more times

### Passing Criterion
1. 1 ± 0.02 Gs of acceleration should be observed during all tests
2. The duration of the drops should be 1 ± 0.01 seconds

### Outcomes
These criterion ensure that the watch is correctly able to detect total applied acceleration on it, which helps confirms the accuracy of the sensors in applications such as wrist movements

## 4 Oscillation Accelerometer Accuracy

### Background
No published results exist on the accuracy of the Galaxy Watch 7 accelerometer. Checking the readings during predictable movements can help assess it's efficacy.

### Pre-Testing Requirements
- WearOS Watch
- Tape
- Tape Measure
- Metronome

### Test Steps
1. Place a piece of tape on the edge of a table
2. Measure 50cm away, and place another piece of tape on the edge of the table there
3. Begin the metronome at 60 beats per minute
4. Begin data collection from the accelerometers in the watch at 100Hz
5. Each second, tap one piece of tape, and then cycle to the other, and then return, for 60 seconds
6. Stop data collection

### Passing Criterion
1. Total acceleration should peak and trough on average every 1 ± 0.05 seconds
2. The double integral of acceleration should result in 0.5 ± 0.1 meters between two peaks or troughs

### Outcomes
These criterion ensure check the accuracy of the watch during a predictable movement
