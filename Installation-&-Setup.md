## Prerequisite software

* [Arduino IDE](https://www.arduino.cc/en/software)
* [HiveMQ](https://github.com/hivemq/hivemq-community-edition)
* [SMCE-gd](https://github.com/ItJustWorksTM/smce-gd)

*and their prerequisites*

## Installation

1. Install all prerequisite software as advised on the respective pages.
2. Clone this repository.
3. Start HiveMQ (run.bat on windows, run.sh on UNIX (Linux, macOS) systems)
4. Start SMCE
    1. Select Start Fresh
    2. Select the **+** on the top left of the screen
    3. Select "Add New"
    4. Navigate to the cloned repository, then /arduino and select the SMCE sketch
    5. Select the sketch in SMCE
    6. Select "Compile"
    7. Select "Start"

#### If using Java tool for testing

5. Open the project in your IDE of choice
6. If you need to make modifications to the messages and topics, you can do so, but note that the arduino sketch will need to be updated as well. In which case, you only need to save and recompile the sketch in SMCE.
7. Have fun!

#### If using the Android app

5. Download and install the apk
    * Alternatively open the project in Android Studio or another android IDE and compile and run there.
6. Make sure you are connected to the same network as the computer being used to run SMCE
    * Using mobile hotspot is a viable alternative.
7. Connect to the MQTT broker
8. Have fun!

*Note that this installation page is WIP and missing some configuration steps*