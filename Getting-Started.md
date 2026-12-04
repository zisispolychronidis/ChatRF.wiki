# Getting Started with ChatRF

This guide will walk you through the complete setup process, from installation to your first transmission.

## 📋 Prerequisites

Before you begin, make sure you have:

* A valid amateur radio license (required for transmission)
* A computer running Windows 10+ or Linux (Raspberry Pi recommended)
* Audio interface (USB sound card or built-in audio)
* Basic knowledge of Python and command line
* Internet connection (for downloading models and dependencies)

---

## 💻 Installation

### Step 1: Install Python 3.13+

**🪟 Windows:**

```bash
# Download from https://www.python.org/downloads/
# During installation, check "Add Python to PATH"
# Verify installation:
python --version
```

**🐧 Linux / Raspberry Pi:**

```bash
sudo apt update
sudo apt install python3 python3-pip python3-venv
python3 --version
```

### Step 2: Install System Dependencies

**🪟 Windows:**

```bash
# Most dependencies are included with pip packages
# You may need Microsoft Visual C++ Redistributable
# Download from: https://aka.ms/vs/17/release/vc_redist.x64.exe
```

**🐧 Linux / Raspberry Pi:**

```bash
# Audio libraries
sudo apt install python3.13-dev portaudio19-dev python3-pyaudio pipewire pulseaudio

# System utilities
sudo apt install git ffmpeg
```

### Step 3: Clone the Repository

```bash
git clone https://github.com/zisispolychronidis/ChatRF.git
cd ChatRF
```

### Step 4: Create Virtual Environment (Optional)

**🪟 Windows:**

```bash
python -m venv venv
venv\\Scripts\\activate
```

**🐧 Linux / Raspberry Pi:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 5: Install Python Dependencies

```bash
pip install -r requirements.txt
```

**Key dependencies:**

* `pyaudio` - Audio input/output
* `numpy` - Audio processing
* `faster-whisper` - Speech recognition
* `ollama-python` - AI model inference
* `piper-tts` - Text-to-speech
* `requests` - API calls
* `skyfield` - Satellite tracking
* `pytz` - Timezone handling

If you encounter a missing package error about `pyaudioop`, do `pip install audioop-lts`.

**Note:** Pyaudio is known to often output errors when trying to install. Unfortunately, that is outside of my control and the troubleshooting will have to be done by the user, as solutions vary.

### Step 6: Download AI Models

#### Whisper Model (Speech Recognition)

```bash
# The model downloads automatically on first run
# Default is 'small' (~500MB), good balance of speed/accuracy
# You can change this in aimode_config.ini later
```

Available Whisper models:

* `tiny` - Fastest, lowest accuracy (~75MB)
* `base` - Fast, decent accuracy (~150MB)
* `small` - **Recommended** (~500MB)
* `medium` - Slower, better accuracy (~1.5GB)
* `large` - Slowest, best accuracy (~3GB)

#### Ollama LLM (Conversational AI)

**🪟 Windows:**

```bash
# Install Ollama
irm https://ollama.com/install.ps1 | iex

# Pull a model (choose based on your RAM)
ollama pull gemma4:12b # Or any model you want
```

**🐧 Linux / Raspberry Pi:**

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull a model (choose based on your RAM)
ollama pull gemma3n # Or any model you want
```

You can find all the available models on the [Ollama Library](https://ollama.com/library).

#### Piper Voice (Text-to-Speech)

```bash
# Download Greek voice model
pip install piper-tts

# Download the voice model
python -m piper.download_voices el_GR-joy-medium

# Create models directory and move files
mkdir -p models
mv el_GR-joy-medium.onnx models/
mv el_GR-joy-medium.onnx.json models/
```

**Other language options:**
A list of the available voices for Piper can be found on their [Hugging Face model card](https://huggingface.co/rhasspy/piper-voices/tree/main).

### Step 7: Create Directory Structure (Optional)

ChatRF will create most directories automatically, but you can set them up manually:

```bash
mkdir -p audio/system audio/memes audio/temp
mkdir -p data/cache data/context data/databases
mkdir -p config/settings config/prompts
mkdir -p flags models
```

---

## ⚙️ Configuration

### Step 8: Configure Your Station

The first time you run the repeater, it will create default configuration files. You can also create them manually.

Once the configuration files are made, you can change ChatRF's language:

```
[General]
language = el
```

See the [Configuration Guide](Configuration-Guide) for details and instructions!

### Step 9: Set Up API Keys (Optional but Recommended)

#### OpenWeather API (for weather reports - DTMF 2)

1. Sign up for free at [OpenWeatherMap](https://openweathermap.org/api)
2. Get your API key from your account dashboard
3. Add to `config/settings/config.ini`:

```ini
   [Weather]
   api_key = YOUR_API_KEY_HERE
   city = YourCity,CountryCode
   ```

#### RadioID Database (automatic)

The callsign lookup database downloads automatically from RadioID.net on first run.

### Step 10: Customize System Prompt (Optional)

Edit `config/prompts/system_prompt.txt`:

```text
# Example
Είσαι ένας AI βοηθός ενσωματωμένος σε έναν ραδιοερασιτεχνικό σταθμό (ham radio) 
που βρίσκεται στις Σέρρες, Ελλάδα. Ο κύριος ρόλος σου είναι να βοηθάς τους 
ραδιοερασιτέχνες απαντώντας σε ερωτήσεις σχετικά με το ραδιοερασιτεχνισμό, 
την τεχνολογία, και γενικά θέματα.

You are an AI assistant embedded in a ham radio station located in Serres, Greece.
Your primary role is to help amateur radio operators by answering questions about
ham radio, technology, and general topics. Keep responses concise and friendly.
```

---

## 🎛️ Audio Setup

### Step 11: Setup Your Audio Devices

#### List Available Audio Devices

```bash
python -c "import pyaudio; p=pyaudio.PyAudio(); [print(p.get_device_info_by_index(i)['name']) for i in range(p.get_device_count())]"
```

**Example output:**

```
0: Microsoft Sound Mapper - Input
1: Microphone (USB Audio Device)
2: Microsoft Sound Mapper - Output
3: Speakers (USB Audio Device)
```

#### Using PulseAudio (Linux / Older Raspberry Pi)

On Linux - especially older Raspberry Pi models running Raspbian/Raspberry Pi OS Lite - PyAudio may fail to open audio devices by index, or the device list may look different every reboot. In these cases, routing audio through **PulseAudio** is the most reliable solution.

**Install PulseAudio:**

```bash
sudo apt install pulseaudio pulseaudio-utils
pulseaudio --start
```

To make it start automatically on boot:

```bash
systemctl --user enable pulseaudio
systemctl --user start pulseaudio
```

> **Note:** On Pi OS Lite (no desktop), you may need to add your user to the `audio` group:
> ```bash
> sudo usermod -aG audio $USER
> # Then log out and back in
> ```

**Configure ChatRF to use PulseAudio:**

Once PulseAudio is running, set both device entries to `pulse` in `config/settings/config.ini`:

```ini
[Audio]
input_device = pulse
output_device = pulse
```

ChatRF's device resolver will find the PulseAudio sink/source automatically by name. This works for both `config.ini` and the `aimode_config.ini`.

**Verify PulseAudio is seeing your audio hardware:**

```bash
# List sources (inputs)
pactl list short sources

# List sinks (outputs)
pactl list short sinks
```

You can also use `pavucontrol` (PulseAudio Volume Control) if you have a desktop environment, to verify routing and levels visually.

**Troubleshooting PulseAudio:**

* If `pulseaudio --start` says it's already running, that's fine.
* If audio is choppy or delayed, try: `pulseaudio --kill && pulseaudio --start`
* On very old Pis (Pi 2 / Pi Zero), PulseAudio can be CPU-heavy. If this is a concern, try using the device index directly instead (run the list command above to find it).

---

#### Finding the Right Threshold

The `threshold` setting determines when the repeater considers audio as "signal" vs "silence":

**Guidelines:**

* **Background noise**: 50-200
* **Typical threshold**: 300-800
* **Very quiet audio feed**: 500+ recommended
* **Noisy audio feed**: Lower to 200-400

**This option is the most important one, as most features depend on it, and trial-and-error is usually required to get the desired result.**

### Step 12: Create System Audio Files

ChatRF needs several system audio files for prompts. You have three options:

#### Option A: Use The Audio Files Provided By Me (Recommended Only For Testing)

I have provided some default audio files in the GitHub repository, which should be downloaded automatically when cloning the repository. Keep in mind that these audio files are tailored to my preferences, so you might not wanna choose this option for real integration.

#### Option B: Use Piper TTS to Generate (Easiest)

Create a helper script `generate_audio.py`:

```python
from piper import PiperVoice
import wave

voice = PiperVoice.load("models/el_GR-joy-medium.onnx")

prompts = {
    "audio/system/ai_mode.wav": "Λειτουργία τεχνητής νοημοσύνης ενεργοποιήθηκε.",
    "audio/system/timeout.wav": "Λειτουργία τεχνητής νοημοσύνης απενεργοποιήθηκε.",
    "audio/system/menu.wav": "Πατήστε αστερίσκο για τεχνητή νοημοσύνη, δίεση για μενού...",
    "audio/system/repeater_info.wav": "Καλώς ήρθατε στον αναμεταδότη SV2TMT...",
    "audio/system/callsign_prompt.wav": "Παρακαλώ πείτε το διακριτικό."
}

for filename, text in prompts.items():
    with wave.open(filename, "wb") as wav:
        voice.synthesize_wav(text, wav)
    print(f"Created {filename}")
```

Run: `python generate_audio.py`

#### Option C: Record Your Own (Most Personal, Recommended)

Use Audacity or similar:

* Format: WAV, Mono, 44.1kHz, 16-bit
* Keep files short and clear
* Required files:

  * `audio/system/ding.wav` - Confirmation beep (0.2s)
  * `audio/system/loading_loop.wav` - Can be silent or subtle tone
  * `audio/system/timeout.wav` - "Time's up" message
  * `audio/system/ai_mode.wav` - "AI Mode activated"
  * `audio/system/menu.wav` - DTMF menu instructions
  * `audio/system/repeater_info.wav` - Station info
  * `audio/system/callsign_prompt.wav` - "Please speak callsign"

---

## 🔌 PTT Setup (Raspberry Pi Only)

If you want automatic PTT control via GPIO:

### Understanding Baofeng PTT (Kenwood Connector)

**⚠️ Warning:** This part of the guide has not been tested thoroughly enough, I will test more to guarantee it works!

Baofeng radios (UV-5R, UV-82, BF-F8HP, etc.) use a **2.5mm/3.5mm Kenwood-style connector** with this pinout:

```
 Speaker/Mic Plug (looking at plug face):
 
 2.5mm (Top):          3.5mm (Bottom):
 ┌─────┐               ┌─────┐
 │  S  │ Sleeve = GND  │  S  │ Sleeve = PTT
 │  R  │ Ring = TX Data│  R  │ Ring = MIC
 │  T  │ Tip = Speaker │  T  │ Tip = V+
 └─────┘               └─────┘
```

**For PTT, we only need:**

* **3.5mm Sleeve** = PTT (shorts to ground to transmit)
* **2.5mm Sleeve** = Ground (GND)

### Simple PTT Circuit for Baofeng

**⚠️ Important:** Never connect GPIO directly to radio! Always use a transistor or optocoupler to isolate.

**What you need:**

* 1x 2N2222 NPN transistor (or BC547, 2N3904, any general-purpose NPN)
* 1x 1kΩ resistor
* 1x Kenwood-style audio cable (2.5mm + 3.5mm, or cut from cheap speaker/mic)
* Some jumper wires

### Step-by-Step Wiring

1. **Identify Baofeng cable wires:**

   * Cut open a cheap Kenwood-style speaker/mic cable
   * Use multimeter to identify:

     * **3.5mm Sleeve** = PTT
     * **2.5mm Sleeve** = Ground (GND)

   * You can ignore the microphone, speaker, V+, and TX Data wires

2. **Connect the transistor:**

```
   Transistor Pinout (2N2222, flat side facing you):
        E  B  C
        │  │  │
       ───┴──┴───
   
   E = Emitter (to Ground)
   B = Base (to GPIO via resistor)
   C = Collector (to PTT)
   ```

3. **Wire connections:**

   * **GPIO 18 (Pin 12)** → 1kΩ resistor → **Transistor Base**
   * **RPi Ground (Pin 6)** → **Transistor Emitter**
   * **RPi Ground (Pin 6)** → **2.5mm Sleeve (GND)**
   * **Transistor Collector** → **3.5mm Sleeve (PTT)**

4. **Test the circuit:**

```bash
   # Test PTT manually
   python3 -c "import gpiod; chip=gpiod.Chip('gpiochip0'); line=chip.get_line(18); line.request(consumer='ptt', type=gpiod.LINE_REQ_DIR_OUT, default_vals=[1]); input('PTT active - press Enter'); line.set_value(0); line.release(); chip.close()"
   ```

   Your Baofeng should transmit when GPIO goes HIGH!

   ### Safety Notes

* ⚠️ **Never** connect GPIO directly to PTT - this can damage both devices
* ⚠️ Use a **current-limiting resistor** (1kΩ) on the GPIO pin
* ⚠️ **Test with low power first** (Baofeng on low power setting)
* ⚠️ **Verify wiring** with multimeter before connecting to radio

### Enable PTT in Code

The PTT wrapper is already in your code! Just run normally:

**🐧 Raspberry Pi (with PTT):**

```bash
python repeater.py
```

**🪟 Windows (no GPIO, must disable PTT):**

```bash
python repeater.py --no-ptt
```

The PTT will automatically key up when any audio is detected and release after silence.

---

## 🧪 Testing

### Step 13: First Test Run

Start in safe mode to avoid feedback:

**🪟 Windows:**

```bash
python repeater.py --no-ptt --no-audio-repeat --no-roger
```

**🐧 Raspberry Pi:**

```bash
python repeater.py --no-audio-repeat --no-roger
```

This runs the repeater in **monitor mode** - it listens but doesn't repeat audio.

### Step 14: Test Basic Functions

#### Test CW ID

Wait 10 minutes (or change `id_interval` to 30 seconds for testing) and verify your callsign is transmitted in Morse code.

#### Test DTMF Commands

Connect a radio and try these commands:

* Press `#` - Should play the menu
* Press `1` - Should announce time and date
* Press `0` - Should play repeater info

**If DTMF doesn't work:**

1. Check audio input level
2. Ensure DTMF tones are clear (not distorted)
3. Check `threshold` setting in config

#### Test AI Mode

1. Press `*` - Should announce "AI Mode activated"
2. Wait for "ding" sound
3. Speak clearly
4. Wait for response
5. Press `*` again to exit

### Step 15: Test Audio Repeat

Once basic tests pass, enable audio repeat:

**⚠️ Feedback Warning:** Use separate TX/RX radios and different uplink/downlink frequencies!

```bash
python repeater.py --no-ptt  # Windows
python repeater.py           # Raspberry Pi with PTT
```

Speak via another radio, you should hear your audio repeated, followed by a roger beep. Note: When using Baofeng and similar handheld radios, change the `channels` value to `2` and the `input_channel` to `left` in both config.ini files.

### Step 16: Full System Test

Run with all features enabled:

```bash
# Windows
python repeater.py --no-ptt

# Raspberry Pi  
python repeater.py
```

**Test checklist:**

* [ ] Audio repeats correctly
* [ ] Roger beep at end of transmission
* [ ] CW ID transmits periodically
* [ ] DTMF commands work (`#`, `1`, `2`, etc.)
* [ ] AI mode activates with `*`
* [ ] Weather report works (if API key configured)
* [ ] Satellite passes work
* [ ] No audio distortion
* [ ] No feedback loops
* [ ] PTT triggers properly (Raspberry Pi)

---

## 🚀 Running in Production

### Command-Line Options Reference

```bash
python repeater.py [OPTIONS]

Options:
--no-audio-repeat         Disable audio repeating (monitor only)
--no-roger                Disable roger beep
--no-cw-id                Disable periodic CW identification
--no-voice-id             Disable periodic voice/audio identification
--disable-dtmf [CMD ...]  Disable specific DTMF commands
--no-dtmf                 Disable DTMF command listening
--no-ptt                  Disable PTT control (required on Windows)
--audio-boost N           Set audio boost factor (default: 5.0)
--threshold N             Set detection threshold (default: 500)
```

### Running as a Service

#### 🪟 Windows - Task Scheduler

1. Open Task Scheduler
2. Create Basic Task
3. Trigger: "When the computer starts"
4. Action: "Start a program"
5. Program: `C:\\path\\to\\venv\\Scripts\\python.exe`
6. Arguments: `C:\\path\\to\\chatrf\\repeater.py --no-ptt`
7. Conditions: Uncheck "Start only if on AC power"

#### 🐧 Linux/RPi - systemd User Service

A **user service** (rather than a system service) is required so that ChatRF can access PulseAudio, which runs per-user session.

Create the service file at `~/.config/systemd/user/chatrf.service`:

```bash
mkdir -p ~/.config/systemd/user
nano ~/.config/systemd/user/chatrf.service
```

```ini
[Unit]
Description=ChatRF AI Ham Radio Repeater
After=network.target

[Service]
Type=simple
WorkingDirectory=/home/pi/chatrf
ExecStart=/home/pi/chatrf/venv/bin/python repeater.py
Restart=always
RestartSec=10

[Install]
WantedBy=default.target
```

Enable and start:

```bash
systemctl --user daemon-reload
systemctl --user enable chatrf
systemctl --user start chatrf
systemctl --user status chatrf

# View logs
journalctl --user -u chatrf -f
```

To keep the service running after you log out (important for a headless Pi):

```bash
sudo loginctl enable-linger $USER
```

---

## 🎓 Next Steps

Congratulations! Your ChatRF repeater is now operational.

**Learn more:**

* [**Hardware Configuration Guide**](https://github.com/zisispolychronidis/ChatRF/wiki/Hardware-Configuration) - Learn how to setup your hardware
* [**DTMF Commands Reference**](DTMF-Commands) - Complete command list
* [**AI Mode Guide**](AI-Mode) - Conversation features and customization
* [**Configuration Guide**](Configuration-Guide) - Detailed settings
* [**Adding Features**](Adding-Features) - Extend ChatRF with custom modules

**Optional enhancement ideas:**

* Add custom memes to `audio/memes/`
* Create fun facts in `data/databases/fun_facts.txt`
* Adjust AI personality in system prompt
* Configure satellite tracking for your favorite birds
* Set up remote access

---

## 📞 Your First Contact

When ready for your first QSO:

1. **Announce your presence:**

```
  "CQ CQ CQ, this is [YOUR_CALLSIGN] testing an AI-enhanced repeater system"
  ```

2. **Demonstrate features:**

* "Press 2 on your DTMF pad for local weather"
* "Press star to talk to the AI assistant"
* "Press 6 for upcoming satellite passes"

3. **Be prepared:**

* Monitor audio quality
* Stay ready to disable features if issues arise
* Explain to curious operators what you're running

4. **Be courteous:**

* Respect frequency coordination
* ID properly (CW ID is automatic)
* Don't monopolize the frequency

---

## 🆘 Quick Troubleshooting

**Audio not working?**

* Check device IDs with `python -c "import pyaudio..."`
* Verify audio cables and levels
* Try different `threshold` values
* On Linux/Pi: try setting `input_device = pulse` and `output_device = pulse` in config (see [PulseAudio section](#using-pulseaudio-linux--older-raspberry-pi) above)

**AI mode times out?**

* Check Ollama is running: `ollama list`
* Verify Whisper model downloaded
* Check available RAM

**DTMF not detected?**

* Increase audio input gain
* Reduce background noise
* Try different DTMF tone duration

**PTT not working?** (Raspberry Pi)

* Check GPIO wiring
* Verify transistor circuit
* Test GPIO: `gpio readall`

---

**🎉 You're all set! Enjoy your AI-enhanced ham radio repeater!**

*Questions? Open an issue on GitHub!