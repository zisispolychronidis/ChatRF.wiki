# 🛠️ Hardware Configuration Guide

This page outlines different hardware setups for running a ChatRF station or repeater, along with practical examples and configuration notes.

---

## Overview

ChatRF is designed to be flexible and supports multiple hardware configurations depending on your use case:

* **Full duplex repeater setup (RX + TX radios)**
* **Simplex setup (single radio for both TX/RX)**
* **PTT control via GPIO (recommended)**
* **VOX-based transmission (alternative method)**

At its core, ChatRF runs on a computer and interfaces with radios using audio devices.

---

## 1. Standard Repeater Configuration (RX + TX Radios)

This is the original and most robust ChatRF setup.

### Hardware Required

* Raspberry Pi
* 2 radios:

  * 1 Receiver (RX)
  * 1 Transmitter (TX)
* USB sound card
* Audio cables:

  * A 2.5mm to 3.5mm audio cable
  * A standard 3.5mm audio cable

### How It Works

* The RX radio receives incoming audio and feeds it into the Raspberry Pi.
* ChatRF processes the audio.
* Audio is sent out through the TX radio in real time.
* ChatRF can also inject generated responses into the TX chain.

### Notes

* This setup allows **simultaneous receive and transmit paths**, making it ideal for repeater systems.
* Provides the best performance and (usually) the lowest latency.
* Works well with high-duty-cycle operation.

---

## 2. Simplex Configuration (Single Radio)

ChatRF also supports a simplified setup using a single radio.

### Hardware Required

* Raspberry Pi
* 1 radio (shared RX/TX)
* USB sound card
* Audio cables (same as above)

### Launch Argument

To enable this mode, run ChatRF with:

```
python repeater.py --no-audio-repeat
```

### How It Works

* The same radio is used for both receiving and transmitting.
* ChatRF does **not** continuously repeat audio.
* Instead, it:

  * Listens for input
  * Processes it
  * Switches to transmit only when needed

### Notes

* This behaves like a **simplex AI station**, not a repeater.
* There is an inherent delay due to RX/TX switching.
* Best suited for:

  * Personal stations
  * Integrating with pre-existing repeaters (like Echolink)
  * Testing environments

---

## 3. PTT Control Methods

### A. GPIO PTT Control (Recommended)

This is the most reliable and precise way to control transmission.

#### Features

* Direct control from Raspberry Pi GPIO pins
* Instant and deterministic keying
* No false triggers

#### Implementation

* Use a simple transistor or optocoupler circuit connected to:

  * Raspberry Pi GPIO pin
  * Radio PTT line

You can follow the dedicated [GPIO PTT setup guide](https://github.com/zisispolychronidis/ChatRF/wiki/Getting-Started#-ptt-setup-raspberry-pi-only) for wiring and configuration details.

---

### B. VOX (Voice Operated Transmit)

VOX is an alternative when GPIO control is not available.

#### Requirements

* Radio with VOX support
* Audio cables (same as above)
* **Audio ground loop isolator (important!)**

#### Why the Isolator Matters

Without isolation:

* PTT will always trigger unintentionally due to shared ground between TX and RX
* Ground loops can introduce noise and make VOX trigger unintentionally

#### How It Works

* ChatRF outputs audio to the TX radio
* VOX detects audio and automatically keys the transmitter

### Launch Argument

To enable this mode, run ChatRF with:

```
python repeater.py --no-ptt
```

#### Limitations

* Less precise than GPIO control
* Can be triggered by noise
* May cut off the start of transmissions
* Requires careful audio level tuning

---

## 4. Example Setups

### Example 1: Full Repeater Node

* Raspberry Pi 5 16GB with AI HAT+ 2
* 2 VHF/UHF transceivers
* USB sound card
* GPIO PTT control

**Use case:** Permanent repeater installation

---

### Example 2: Budget Repeater

* Raspberry Pi
* 2 handheld radios (e.g., Baofeng-type)
* USB sound card
* VOX control

**Use case:** Low-cost deployment or experimentation

---

### Example 3: Portable Simplex AI Station

* Raspberry Pi
* 1 handheld radio
* USB sound card
* VOX control
* `--no-audio-repeat`

**Use case:** Field use, demos

---

## 5. General Tips

* Keep audio levels properly adjusted:

  * Avoid clipping
  * Avoid levels too low for VOX detection
* Use shielded cables to reduce interference
* Prefer GPIO PTT for reliability in repeater setups
* Test each component individually before full integration

---

## Final Notes

ChatRF is intentionally hardware-agnostic, meaning you can experiment with different radios, audio interfaces, and control methods. The configurations above are proven setups, but you're encouraged to adapt them to your needs.

If you build something unusual or interesting, consider documenting it and sharing it with the community 🚀
