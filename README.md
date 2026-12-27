# Puara Module Examples for Arduino

**Société des Arts Technologiques (SAT)**  
**Input Devices and Music Interaction Laboratory (IDMIL)**

---

This repository contains several Arduino templates to be used as a base to create devices that can be controlled over the network.

---

## Overview

Puara Module facilitates embedded system development by providing a set of pre-defined modules that manage the configuration, the web server, and the network connections so users can focus on prototyping the rest of their system.

### Why Use This?

This project is designed for artists and creators interested in:
- Developing distributed systems
- Creating interactive installations
- Building network-based projects
- Innovating digital instruments
- Designing new forms of creative interfaces

---


## Dependencies

 ⚠️ Download [Arduino 2.0 IDE](https://www.arduino.cc/en/software/) for build/upload of program.

 ⚠️ ESP32 board library: 
 - Open **Boards Manager** icon in Arduino 2.0 IDE
 - Type **esp32** in the Boards Manager **search bar**
 - Install *esp32* by *Espressif Systems*.

 ⚠️ Partition table and partition scheme:
 The examples include a `partitions.csv` file, and the Arduino IDE gives this file precedence over the `Tools/Partition Scheme` menu. Keep this file in the sketch folder.
 The IDE still compares the size of the sketch with the limit of the scheme selected in the menu, so select `Tools/Partition Scheme/Minimal SPIFFS` or another option with a larger application.
 Some boards do not have this option (for example the XIAO ESP32-S3, whose default scheme already allows more than 3 MB).

 ⚠️ OSC and BLE Arduino Libraries: Some templates require CNMAT's `OSC` or the `NimBLE-Arduino` library. The library manager of the Arduino 2.0 IDE offers to install them with `puara-module`, and you can also install them separately.

---

## How to Use Puara Modules

1. **Install Arduino 2.0 IDE**

2. **Dowload the `puara-module` library from library manager**

3. **Open a puara template in Arduino IDE**: 
  - Open Arduino IDE, go to File/Examples/puara-module/ and select the template of your choice. 

4. **Configure the board**
  - Ensure the `board` and `port` variables in the IDE match your board. 

5. **Check the partition scheme**
  - Go to `Tools/Partition Scheme/` and select `Minimal SPIFFS` or a similar option. With the default scheme of many boards, a larger sketch (for example `ble-advertising`) stops with the error `Sketch too big`.

6. **Edit the template**
  - Edit the template according to your board/needs.

7. **Edit the defaults**
  - Open the `puara_defaults.h` tab of the sketch:
    - Modify the network name (`wifiSSID`) and password (`wifiPSK`) in `puara_default_config`.
    - Modify or add variables in `puara_default_settings`.
  - Save your modifications.

8. **Build and upload the firmware**
  - Use the Arduino IDE to build and upload the firmware to your board. The web pages and the defaults are part of the firmware, so there is no filesystem to upload (only the `filesystem` example has files, see below).

9. **Test your IoT device and validate communication between systems**
- At this point your board should either connect to your specified network if it can find it. In either case, if it does or doesn't connect, your board will create an Access Point you can connect to directly. Use the board's IP address to communicate with it when needed. More details below.


> #### ⚠️ **Important detail for users**
> The firmware contains the web pages and the default configuration and settings of the device (`puara_defaults.h`). The values saved from the web pages or the serial port stay on the device after a firmware upload, and they take precedence over the defaults. To return a device to its defaults, send `/*/factoryreset` in the serial monitor (see [Control over USB](https://puara.github.io/puara-module/usb_control.html)).
>
> **Updating from 1.x**: A device updated from version 1.x does not read its old filesystem. It starts with the defaults of its sketch, so enter its network and settings again. To update your own sketches, follow [Updating a Project That Used a Filesystem](https://puara.github.io/puara-module/storage.html#updating-a-project-that-used-a-filesystem).

--- 

## How It Works

**Every template related to Puara Module has a different set of options but they all generally respect the following explanation.**
The following sections are detailed more thoroughly in the [Puara Module](https://github.com/Puara/puara-module) doumentation.

### 1. Establishing WiFi 

When initiating the program, the module manager will try to connect to the WiFi Network (SSID) defined in the configuration (`puara_defaults.h`, or the values saved on the board). 
The `puara-module` supports three modes of operation:

1. **Station - Access Point (STA-AP) Mode** (Default):
   - The device connects to an existing WiFi network (station). 
   - The device creates its own WiFi network (access point).
   - User has two ways to communicate with the board.
   
2. **Access Point (AP) Mode**:
   - The device does not connect to an existing WiFi network. 
   - The device creates its own WiFi network (access point).

3. **Station (STA) Mode**:
   - The device connects to an existing WiFi network.
   - The Access Point is turned off with `persistent_AP=0`
   - Useful to limit Wifi pollution and securing device.


### 2. Making the Web Server Accessible

Browser-accessible pages available for configuring, scanning, and managing settings on your device are made availabe through Puara Module.

Once the web server is running, you can access it in two ways:

1. **Via IP Address**: Navigate to the device's IP address in your web browser (e.g., `http://192.168.4.1` for AP mode, or the assigned IP in STA/STA-AP modes which can be retrieved using `puara.staIP()`).

2. **Via mDNS Hostname**: If mDNS is enabled, you can access the device using its hostname (e.g., `http://your-device-name.local`). The default configuration enables mDNS with the name Puara_001, and the browser reaches the device at `puara_001.local`. 

By default, anyone on the same network can open these pages. To protect them with the access point password of the device, call `puara.require_web_password();` before `puara.start();` (see [Password Protection](https://puara.github.io/puara-module/web.html#password-protection)).

### 3. Updating the Firmware from the Browser

A device can receive a new firmware from its web page, without a USB cable. The updates are off by default. To allow them, call `puara.allow_web_updates();` before `puara.start();`, choose your own access point password, and upload the sketch once with a USB cable. The steps are in [Updates over the Network](https://puara.github.io/puara-module/updates.html).

### 4. Using the Saved Values in the Sketch

Using the web browser, users can modify variables that keep their value after reboot/shutdown of device without needing to rebuild/upload their program.
Access these values in the program by using:

```cpp
// For text fields
std::string my_string = puara.getVarText("variable_name");

// For number fields (all numbers are `doubles` -- see JSON documentation for explanation)
double my_number = puara.getVarNumber("variable_name");
```

#### Making of Custom Variables

The default settings of an example (`puara_default_settings` in `puara_defaults.h`) are an array of name-value pairs:

```json
{
    "settings": [
        {
            "name": "user_defined_text",
            "value": "user defined value"
        },
        {
            "name": "variable3",
            "value": 12.345
        }
    ]
}
```
Add or modify fields in this array, then build and upload the firmware. A device that already saved a setting keeps its saved value until a factory reset.

--- 

For more detailed documentation, please refer to the mdBook in the puara-module's github repository.

--- 


## Examples

The [puara-arduino](https://github.com/Puara/puara-arduino) repository includes six Arduino sketches that demonstrate different use cases and functionalities. 
All examples are identical to the PlatformIO templates available in [puara-module-templates](https://github.com/Puara/puara-module-templates).

Each example keeps its default configuration and settings in `puara_defaults.h`, and its partition table in `partitions.csv`. The web pages are part of the firmware.


### 1. Basic Example

**File**: `examples/basic/basic.ino`

A minimal example demonstrating core Puara Module functionality. This example:
- Initializes the Puara module manager
- Gives the default configuration and settings of the device, and reads the values saved on the board
- Outputs dummy sensor data to the serial monitor
- Demonstrates how to access custom configuration variables using `getVarText()` and `getVarNumber()`

This is the best starting point for learning how to use the Puara framework.

### 2. OSC-Send Example

**File**: `examples/OSC-Send/OSC-Send.ino`

Demonstrates how to set up a basic OSC transmitter. This example:
- Sends dummy sensor data as OSC messages to a specified IP address and port
- Configurable OSC IP/port via the web interface without rebuilding/reflashing
- Shows how to use the `onSettingsChanged()` callback to update parameters dynamically
- Includes example code for reading analog sensors and digital signals

**Note**: Please refer to [CNMAT's OSC repository](https://github.com/CNMAT/OSC) on GitHub for more details on OSC.

### 3. OSC-Receive Example

**File**: `examples/OSC-Receive/OSC-Receive.ino`

Demonstrates how to receive and process OSC messages. This example:
- Listens for incoming OSC messages on a configurable UDP port
- Parses OSC messages and extracts data from them
- Demonstrates example processing of float values to control device outputs (e.g., LED brightness)
- Shows how to use the `onSettingsChanged()` callback for dynamic configuration

The example expects a float between [0,1] on the OSC address `/led/brightness` with the format: `/led/brightness f 0.34`

**Note**: Please refer to [CNMAT's OSC repository](https://github.com/CNMAT/OSC) on GitHub for more details on OSC.

### 4. OSC-Duplex Example

**File**: `examples/OSC-Duplex/OSC-Duplex.ino`

Combines both OSC-Send and OSC-Receive functionality in a single sketch. This example:
- Sends dummy sensor data to a remote OSC address
- Simultaneously receives OSC messages from remote sources
- Demonstrates full duplex OSC communication patterns
- Useful for bidirectional device communication scenarios

**Note**: Please refer to [CNMAT's OSC repository](https://github.com/CNMAT/OSC) on GitHub for more details on OSC.

### 5. BLE Advertising Example

**File**: `examples/ble-advertising/ble-advertising.ino`

Demonstrates BLE (Bluetooth Low Energy) advertising without requiring device connections. This template:
- Uses BLE advertising to broadcast device information
- Encodes sensor data as CBOR payloads in BLE manufacturer data packets
- Broadcasts at configurable frequency (default 50Hz)
- Works seamlessly with the [BLE-CBOR-to-OSC script](https://gitlab.com/sat-mtl/collaborations/2024-iot/ble-cbor-to-osc)

**Key Features**:
- **Broadcast without connection**: Receive data from hundreds of BLE devices simultaneously without establishing individual connections
- **Range**: Tested with ~120 devices in a 0-150 metre range with updates every 500ms
- **CBOR encoding**: Efficient binary encoding for minimal payload
- **Device identification**: Each device can be assigned a unique ID in the configuration for easy tracking

**Use Case**: Ideal for IoT scenarios where you need to monitor many sensor devices simultaneously (e.g., distributed sensor networks, interactive installations) and is well-suited for lower data-rate transmission.

#### Getting Started with BLE Advertising

1. **Build and Upload**: Build and upload the firmware to your ESP32 board
2. **Configure Device**: Optionally modify the device name and ID in `puara_defaults.h`
3. **Run BLE-CBOR-to-OSC Script**: 
   - Clone the [BLE-CBOR-to-OSC repository](https://gitlab.com/sat-mtl/collaborations/2024-iot/ble-cbor-to-osc)
   - Create a Python virtual environment : `python -m venv venv`
   - Activate the venv : `source ./venv/bin/activate`
   - Install Python dependencies: `pip install -r requirements.txt`
   - Run: `python ble-cbor-to-osc.py`
4. **Receive OSC Messages**: The script forwards BLE advertising data as OSC messages to `127.0.0.1:9001` (configurable)

#### BLE Configuration

You can customize the BLE advertising behavior:
- **Frequency**: Modify `target_frequency` variable (default 50Hz)
- **Sensor Data**: Replace dummy `sensor1` and `sensor2` with actual pin readings

For more information, see the [BLE-CBOR-to-OSC script documentation](https://gitlab.com/sat-mtl/collaborations/2024-iot/ble-cbor-to-osc).

### 6. Filesystem Example

**File**: `examples/filesystem/filesystem.ino`

Keeps files on the device with LittleFS. puara-module does not need a filesystem, so use this example only when your project has its own files. This example:
- Reads a sequence of values from a text file of its `data/` folder, and prints one value per second
- Chooses the file with a setting of the web interface, without a new upload
- Writes a file on the device (the number of times the device started)

To upload the files, install the [arduino-littlefs-upload](https://github.com/earlephilhower/arduino-littlefs-upload) extension, upload the firmware, and close the serial monitor. Then press `[Ctrl]` + `[Shift]` + `[P]` (`[⌘]` + `[Shift]` + `[P]` on macOS) and choose `Upload LittleFS to Pico/ESP8266/ESP32`. This upload replaces all the files of the device, and it does not change the saved configuration and settings.
