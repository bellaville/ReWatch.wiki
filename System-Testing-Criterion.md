# Testing Reasoning

Before moving forward with the program, we must know statistics about our watch that is unpublished, which includes things like accelerometer accuracy, timing drift and more. Below represents comprehensive testing that must be performed in order to ensure the truth of these.

## 1. Time Sync Accuracy

### Background
WearOS watches cannot have their system times modified by a third-party, meaning synching times between the server, the watch and the web browser can result in incorrect results.

### Pre-Testing Requirements
- Middleman Server with Python and Dependencies
- 2 devices with access to a web browser and Wi-Fi
- Wi-Fi Connection
- High Speed Camera

### Test Steps
1. Connect the 2 browsing devices and server onto the same Wi-Fi connection
2. Start the middleman web server script `TimeSyncPassthrough.py`
3. By checking the output of the script, enter the specified `IP:Port` into the a web browsing device
4. In the second web browsing device, enter `IP:Port/sender`
5. Press "begin":
    - The sender measures time t1, and sends a message to the middleman server
    - The middleman receives the websocket, and forwards it to the receiver
    - The receiver gets it and records time t2
    - The receiver records time t3, and sends a response with t2 and t3 to the middleman
    - The middleman forwards the message to the sender
    - The sender records packet t4, and saves the data
    - This repeats 10 times
6. For each result, the script will calculate travel delay with ((t2 - t1) + (t4 - t3)) / 2
7. The script takes the median delay and called it `travelDelay`
8. Begin recording in slow motion on the camera
9. Now:
    - The sender decides to display something on screen in X ms (X between 2000 and 3000ms) at time T
    - Sender sends a message over the webserver indicating the travelDelay and a displayDelay of T - currentTime
    - The receiver receives this, and calculates the future time it expects the event to happen at (displayDelay - travelDelay)
    - These last 2 steps repeats every 100ms for the next second
    - The receiver records the median expected timestamp
    - Both the sender and the receiver display an indicator at the time they believe the indicator is meant to be displayed

### Passing Criterion
1. Delay Std. Dev. < 8ms from the sender to the receiver
2. Button display within 20ms of one another

### Outcomes
This confirms that the network delay won't vary much when the watch and the web browser communicate with one another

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

## 3. Drop Accelerometer Accuracy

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

## 4. Oscillation Accelerometer Accuracy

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
