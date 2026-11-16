# Handheld Embedded Device (Birthday Gift M1022)

A custom handeld embedded system built around the **ESP32-S3**, combining a touchscreen interface, physical controls, local storage, real-time clock, audio playback, and multiple custom applications into a single portable device.

---

## Overview

This project is a custom handheld device designed and developed from the ground up, including both the embedded firmware and hardware integration.

The device provides several applications through a custom touchscreen/physical-button interface:

- **Bible Reader** - Browse books, chapters, and verses stored locally on flash.
- **MP3 Player** - Play, pause, skip, shuffle, and control volume through a DF1201S audio module.
- **Paint** - Draw directly on the touchscreen canvas using selectable colors and pen sizes.
- **Home Screen** - Displays greeting, date, daily verse, and system navigation.
- **Real-Time Clock** - Maintain the device's date and time.
- **Physical Controls** - Analog button interface for navigation and device control.

---

## System Architecture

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

## Firmware Architecture

The firmware is organized into **Managers** and **Screens**.

```text
├───include
│   ├───managers
│   │       bible.h
│   │       buttons.h
│   │       display.h
│   │       music.h
│   │       paint.h
│   │       rtc.h
│   │       
│   └───screens
│           bible_screen.h
│           home_screen.h
│           music_screen.h
│           paint_screen.h
│           
└───src
    │   main.cpp
    │   
    ├───managers
    │       BibleManager.cpp
    │       ButtonManager.cpp
    │       DisplayManager.cpp
    │       MusicManager.cpp
    │       PaintManager.cpp
    │       RTCManager.cpp
    │       
    └───screens
            BibleScreen.cpp
            HomeScreen.cpp
            MusicScreen.cpp
            PaintScreen.cpp
```

**Managers** abstract hardware and system functionality, while **Screens** manage UI rendering, navigation, and user interactions.

---

## Hardware

| Component | Purpose |
| :--- | :--- |
| **Arduino Nano ESP32 / ESP32-S3** | Main MCU |
| **ILI9341 240x320 TFT** | Main display w/ touch capabilities |
| **6-button analog interface** | Physical controls |
| **PCF8523 RTC** | Real-time clock |
| **DF1201S MP3 Module** | Audio playback |
| **LittleFS** | Local application and Bible data |

## Communication Interface

- **SPI** - TFT display and touchscreen
- **I2C** - RTC
- **UART** - MP3 module
- **ADC/GPIO** - Physical control

---

