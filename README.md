# Handheld Embedded Device

A custom ESP32-based handheld embedded system designed and developed around the Arduino Nano ESP32. The device integrates a touchscreen interface, physical button controls, local flash storage, real-time clock functionality, and audio playback into a single portable platform.

The firmware is written in C++ and organized around a modular architecture that separates hardware management from application-level interfaces.

## Project Overview

This project is a custom-built handheld embedded platform that combines multiple hardware peripherals with independently developed applications. Rather than relying on a prebuilt operating system or commercial handheld platform, the device uses custom firmware to manage its display, user input, storage, real-time clock, and audio functionality.

The system currently supports several applications, including:

- **Bible Reader:** A locally stored Bible containing all 66 books of the NIV translation.
- **Daily Verse:** A date-based scripture feature that provides a daily reading.
- **MP3 Player:** Audio playback through an external audio module.
- **Drawing Application:** A touchscreen-based drawing interface.

The project involved hardware integration, embedded C++ development, peripheral communication, filesystem management, and user interface design.

## Project Motivation

This project began as a personal birthday gift, inspired by the idea of creating something meaningful through time, effort, and intention rather than purchasing something conventional.

The original concept was relatively simple: build a small ESP32-powered handheld device that could recognize a specific birthday, display a personalized greeting, and play a birthday song. However, as development progressed, the idea evolved beyond its original scope.

I wanted to create something that could offer more than a one-time birthday experience. The concept gradually developed into a personalized devotional and media device, centered around daily scripture, music, and an interface designed specifically for its intended purpose.

This led to the development of a custom Bible reader containing all 66 books of the NIV translation, a daily verse feature that updates with the date, MP3 playback, and a collection of additional applications. What initially started as a small personal project eventually required integrating multiple hardware peripherals, developing a modular C++ firmware architecture, implementing local filesystem management, and designing an interactive user interface.

Rather than approaching the project as a conventional engineering assignment, I approached it as something I wanted to build with a particular person in mind. Every feature was developed with the intention of making the device personal, functional, and meaningful beyond the day it was given.

Although the project eventually grew into a substantial embedded systems development effort, its original motivation never changed: to create something that carried more thought and intention than something that could simply be bought.

## Features

- Custom C++ firmware developed for the Arduino Nano ESP32.
- 2.4-inch ILI9341 TFT touchscreen display.
- XPT2046 resistive touchscreen controller.
- Six physical buttons using an analog resistor ladder.
- PCF8523 real-time clock integration.
- DF1201S audio module for MP3 playback.
- LittleFS local flash filesystem.
- Locally stored Bible text and daily verse data.
- Modular application and hardware manager architecture.
- Multiple application interfaces with screen navigation.
- SPI, I2C, UART, and ADC peripheral communication.

## Hardware Design

The device was assembled around the Arduino Nano ESP32, with each peripheral serving a dedicated function within the overall system.

### Hardware Prototype

<p align="center">
  <img src="docs/img/IMG_4119.jpeg" width="80%" alt="Front view of the handheld embedded device hardware prototype">
  <br>
  <em>Hardware prototype — component layout and peripheral integration.</em>
</p>

<p align="center">
  <img src="docs/img/IMG_4118.jpeg" width="80%" alt="Rear view of the handheld embedded device showing wiring and connections">
  <br>
  <em>Hardware prototype — rear wiring and electrical connections.</em>
</p>

### Hardware Components

| Component | Purpose |
|---|---|
| Arduino Nano ESP32 | Main microcontroller and application processing |
| ILI9341 TFT | Visual display and graphical interface |
| XPT2046 | Resistive touchscreen input |
| Six physical buttons | Navigation and user interaction |
| Analog resistor ladder | Button input through ADC |
| PCF8523 RTC | Real-time date and time tracking |
| DF1201S | MP3 audio playback |
| LittleFS | Local flash filesystem |

---

## System Architecture

The following diagram illustrates the relationship between the device's hardware peripherals, communication interfaces, C++ firmware, application screens, system managers, and internal flash storage.

```mermaid

flowchart TB
    MCU["Arduino Nano ESP32<br/>(ESP32-S3)"]

    subgraph HW["Hardware Peripherals"]
        TFT["ILI9341 TFT Display<br/>240 × 320"]
        TOUCH["XPT2046<br/>Touch Controller"]
        BTN["6 Push Buttons<br/>Analog Resistor Ladder"]
        RTC["PCF8523<br/>Real-Time Clock"]
        MP3["DF1201S<br/>MP3 Module"]
        AUDIO["Headphone Output"]
    end

    MCU <-->|SPI| TFT
    MCU <-->|SPI| TOUCH
    BTN -->|ADC - A0| MCU
    MCU <-->|I2C| RTC
    MCU <-->|UART| MP3
    MP3 --> AUDIO

    subgraph FW["Firmware Architecture - C++"]
        APP["Application Controller<br/>AppState / Navigation"]

        subgraph SCREENS["Application Screens"]
            HOME["HomeScreen"]
            BIBLE["BibleScreen"]
            MUSIC["MusicScreen"]
            PAINT["PaintScreen"]
        end

        subgraph MANAGERS["System Managers"]
            DISPLAYM["DisplayManager"]
            BUTTONM["ButtonManager"]
            RTCM["RTCManager"]
            BIBLEM["BibleManager"]
            MUSICM["MusicManager"]
            PAINTM["PaintManager"]
        end

        APP --> HOME
        APP --> BIBLE
        APP --> MUSIC
        APP --> PAINT

        HOME --> DISPLAYM
        HOME --> RTCM
        HOME --> BIBLEM
        BIBLE --> BIBLEM
        MUSIC --> MUSICM
        PAINT --> PAINTM

        APP --> BUTTONM
        APP --> DISPLAYM
    end

    subgraph STORAGE["Internal Flash Storage"]
        FS["LittleFS"]
        BOOKS["Bible Text Files"]
        VERSES["365 Daily Verses"]
        FS --> BOOKS
        FS --> VERSES
    end

    MCU -.-> APP
    DISPLAYM -.-> TFT
    BUTTONM -.-> BTN
    RTCM -.-> RTC
    MUSICM -.-> MP3
    BIBLEM --> FS

    classDef controller fill:#245b86,color:#fff,stroke:#153a57
    classDef hardware fill:#dceaf6,color:#183b5c,stroke:#6594bb
    classDef screen fill:#e4f2e9,color:#235d3d,stroke:#75ab89
    classDef manager fill:#f3eafb,color:#603c80,stroke:#b99bd9
    classDef storage fill:#fbebcf,color:#795015,stroke:#cda35d

    class MCU,APP controller
    class TFT,TOUCH,BTN,RTC,MP3,AUDIO hardware
    class HOME,BIBLE,MUSIC,PAINT screen
    class DISPLAYM,BUTTONM,RTCM,BIBLEM,MUSICM,PAINTM manager
    class FS,BOOKS,VERSES storage
```

## Communication Interfaces

The system uses several hardware communication protocols to connect the microcontroller to its peripherals.

| Interface | Connected Hardware | Function |
|---|---|---|
| SPI | ILI9341 / XPT2046 | Display communication and touchscreen interaction |
| I2C | PCF8523 | Real-time clock communication |
| UART | DF1201S | Audio module communication |
| ADC | Analog resistor ladder | Physical button input |
| Internal Flash | LittleFS | Local data storage |

## Storage Management

The device uses the ESP32's internal flash storage through LittleFS to maintain local application data.

This allows the device to access stored content without depending on an external network connection or removable storage.

Stored resources include:

- NIV Bible text files.
- Daily verse information.
- Application-related data.
- Locally stored resources used by the firmware.

## Development Environment

| Technology | Usage |
|---|---|
| C++ | Embedded firmware development |
| Arduino Framework | Microcontroller development environment |
| PlatformIO | Build system and project management |
| SPI | Display and touchscreen communication |
| I2C | RTC communication |
| UART | Audio module communication |
| ADC | Analog button input |
| LittleFS | Embedded filesystem |

## Building and Uploading

The project uses PlatformIO for building and uploading firmware.

### Clone Repository

```bash
git clone https://github.com/ArianR03/handheld_device_1022.git
cd handheld_device_1022
```

### Build Firmware

```bash
pio run
```

### Upload Firmware

```bash
pio run -t upload
```

### Upload Filesystem

```bash
pio run -t uploadfs
```

## Engineering Considerations

Several engineering considerations influenced the design and development of the device:

- **Peripheral Integration:** Coordinating multiple hardware peripherals through different communication protocols.
- **Memory Management:** Managing application resources within the memory limitations of an embedded microcontroller.
- **User Interface Design:** Developing a responsive interface that supports both touchscreen and physical button interaction.
- **Modular Firmware:** Separating hardware management from application functionality.
- **Local Storage:** Implementing filesystem access for locally stored application content.
- **Hardware Assembly:** Integrating the components into a compact physical platform while maintaining functional electrical connections.

## Repository

**GitHub:** [Handheld Embedded Device](https://github.com/ArianR03/handheld_device_1022)

---

Developed by **Arian Rasoli**  
Embedded Systems | C++ | ESP32 | Hardware Integration
