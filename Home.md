# Pi-Shazam Wiki

**Team Members:** Timothy Ninan, Ignatius Djaynurdin, Jimin Hwang

Georgia Institute of Technology | ECE 4180 (Spring 2024)

Demonstration: [coming soon]

[image of project coming soon]

## Table of Contents
* [Project Summary](#project-summary)
    * [Parts List](#parts-list)
    * [Application Flow](#application-flow)
    * [Diagram](#diagram)
* [Code](#code)
* [Usage](#usage)
* [Future](#future)

## Project Summary
Pi-Shazam is an all-in-one solution to provide the power of music recognition wherever you go.
Integration of a Raspberry Pi with various APIs brought forth a device capable of identifying songs being played and displaying relevant information such as tile, lyrics, artist, and cover art. Using audio recognition technology, the Raspberry Pi will listen to ambient 
sound to match the audio fingerprint to an extensive database of songs. Once identified, the device will fetch and display the song's lyrics, artist biography, album cover, and additional information on a connected display.

### Parts List
* Raspberry Pi 4 - [link]
* Housing with Display - [link]
* USB-A Microphone - [Link]

### Application Flow


### Diagram

## Code

[short description on how it works]

## Usage

### Update Python Installation

First, update and upgrade system's packages:
```bash
sudo apt-get update
sudo apt-get upgrade
```

### Install Required Python Packages

Install the necessary Python packages:
```bash
sudo apt install python3-requests
sudo apt install python3-pyaudio
```

### Identify Microphone Devices

To identify the microphone devices available on your RaspberryPi, run:
```bash
python3 getdevices.py
```
From the output, check what line number something like this `bcm2835 Headphones: - (hw:3,0)` is on. Set the `dev_index = #` on line 9 of `record.py` to the index of the line when starting counting at 0. (If `bcm2835 Headphones: - (hw:3,0)` is the third line of the output, set `dev_index` to `2`).

### Record Audio

To record audio, execute:
```bash
python3 record.py
```

### Identify Audio

To analyze the recorded audio file, use:
```bash
python3 identify.py test1.wav
```

### Start the Localhost

To start a simple HTTP server on localhost:
```bash
python3 -m http.server 8000
```

### Loop Execution

To run the main loop of the application, do:
```bash
python3 main.py
```
This will run the recording, identify, also setting up the server and open the localhost in the device. If you want to run the whole system, just run this after Identify Microphone Devices Step.

## Future