Header: [SensorADC.h](https://github.com/RensselaerMotorsport/ControlSystemsUnit/blob/main/Frameworks/Scheduler/SensorADC.h)

## Public Functions

- [void Handler(int signo)](#void-handlerint-signo)
- [void InitADC(void)](#void-initadcvoid)
- [void SetChannelGroup(int channelGroup)](#void-setchannelgroupint-channelgroup)
- [UDOUBLE FetchSensor(int muxChannel, int port)](#udouble-fetchsensorint-muxchannel-int-port)

## Detailed Description

Allows the analog sensors to pull data from the Waveshare ADC.

## Member Function Documentation

### void Handler(int signo)

**Description**: This function serves as a signal handler, primarily for handling system exit signals (like SIGINT which is triggered by Ctrl+C). When invoked, it prints a termination message, performs module deinitialization using DEV_Module_Exit(), and then exits the program.

-- Note to devs: This shouldn't be public, it is used directly by init()

**Example Usage**:
```cpp
signal(SIGINT, Handler);
```

### void InitADC(void)

**Description**: Initializes the Analog-to-Digital Converter (ADC). It sets up signal handling for graceful exits, initializes GPIO settings on the Jetson Nano, and configures the ADC's mode and sampling rate. It also includes exception handling for ADC initialization failures.

**Example Usage**:
```cpp
InitADC();
```

### void SetChannelGroup(int channelGroup)

**Description**: Configures the channel group on the multiplexer. Based on the channelGroup argument, it sets the appropriate GPIO pins to select the desired channel group. This function is essential for directing the multiplexer to the correct group of channels for subsequent operations.

**Example Usage**:
```cpp
NOT USED YET
```

### UDOUBLE FetchSensor(int muxChannel, int port)

**Description**: Retrieves the voltage reading from a specified sensor. It first sets the correct channel group on the multiplexer, then fetches the raw data from the specified ADC channel. The function converts this raw data into a voltage value, taking into account the reference voltage and the data's sign bit.

**Returns**: Voltage value of raw data. See: [UDOUBLE]()

**Example Usage**:
```cpp
NOT USED YET
```