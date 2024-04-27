# Pi-Shazam Wiki

**Team Members:** Timothy Ninan, Ignatius Djaynurdin, Jimin Hwang

Georgia Institute of Technology | ECE 4180 (Spring 2024)

Demonstration: [https://youtu.be/dUziRmKeH2s?feature=shared](https://youtu.be/dUziRmKeH2s?feature=shared)

<img width="894" alt="Screenshot 2024-04-17 at 1 04 27 PM" src="https://github.com/Tim9N/PiShazam/assets/48391797/805bc22f-2958-4e8e-a45a-85023b3f2691">

## Table of Contents
* [Project Summary](#project-summary)
    * [Parts List](#parts-list)
    * [Application Flow](#application-flow)
    * [Device](#device)
* [Code](#code)
* [Usage](#usage)
* [Future](#future)

## Project Summary
Pi-Shazam is an all-in-one solution to provide the power of music recognition wherever you go.
Integration of a Raspberry Pi with various APIs brought forth a device capable of identifying songs being played and displaying relevant information such as tile, lyrics, artist, and cover art. Using audio recognition technology, the Raspberry Pi will listen to ambient 
sound to match the audio fingerprint to an extensive database of songs. Once identified, the device will fetch and display the song's lyrics, artist biography, album cover, and additional information on a connected display.

### Parts List
* Raspberry Pi 4 - [Adafruit](https://www.adafruit.com/product/4295?gad_source=1&gclid=CjwKCAjw5v2wBhBrEiwAXDDoJSQPsrIHKzvc5uWM4dFaE3wK7b8pJ3qAoUsxmpf6tazPlkuhjpLrJRoCF4wQAvD_BwE)
* Housing with Display - [Amazon](https://www.amazon.com/Miuzei-Raspberry-Full-Angle-Heatsinks-Raspbian/dp/B07XBVF1C9/ref=asc_df_B07XBVF1C9/?tag=hyprod-20&linkCode=df0&hvadid=647148730756&hvpos=&hvnetw=g&hvrand=9336044598883695615&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1015254&hvtargid=pla-979416725518&psc=1&mcid=01424fc756913a0aa3d36f6f04cda14b)
* USB-A Microphone - [Adafruit](https://www.adafruit.com/product/3367?gad_source=1&gclid=CjwKCAjw5v2wBhBrEiwAXDDoJYAHPYSOAACpf7_GorCyIBdlnikaaegm9tCG_HPGHqDj2RS4Fa83exoCLzoQAvD_BwE)

### Application Flow
![image](https://github.com/Tim9N/PiShazam/assets/48391797/0e748fa4-79eb-40ed-8fca-8974f327dc68)

### Device
<img width="894" alt="Screenshot 2024-04-17 at 1 06 21 PM" src="https://github.com/Tim9N/PiShazam/assets/48391797/284b1bcc-cf8d-42c8-bdb2-7fbba6db9c9c">

<img width="894" alt="Screenshot 2024-04-17 at 1 07 48 PM" src="https://github.com/Tim9N/PiShazam/assets/48391797/7f21dd78-bd4c-4a05-9131-b60a2c0edaed">

## Code

Running in a constant loop with a duration that users can set, audio data is recorded from the USB microphone (record.py). The data is saved in a .wav file which is then sent to the ACRCloud API. The response is parsed for Spotify ID, which is then used to access the Spotify API to receive artist information, album image, and ISRC id. This IRSC is used to receive lyrics from the Musixmatch API. All this information is compiled and displayed on a simple HTML web server running on the Pi (identify.py). By executing main.py, the device will enter an infinite loop that alternately runs record.py and identify.py. 
All code used is available in the repository. 

## Usage

### Update Python Installation

First, update and upgrade the system's packages:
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
In the future, we hope to streamline setup with multiple APIs by creating appropriate methods. 
There are several improvements we would like to make in the future:
1. Make the device completely wireless by embedding a battery to enhance portability.
2. Use multiple threads (loops to record the song/audio) to shorten the screen update duration.
3. Update the Pi driver to improve the touchscreen's smoothness.
4. Add a function to track the lyrics [Challenge].

