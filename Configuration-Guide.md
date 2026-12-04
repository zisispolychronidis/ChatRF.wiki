# Configuration Guide

ChatRF uses two main configuration files to control repeater behavior and AI functionality. This guide explains every setting in detail so you can customize ChatRF for your station.

## 📁 Configuration Files Overview

ChatRF uses INI-format configuration files located in `config/settings/`:

- **`config.ini`** - Main repeater settings, DTMF features, APIs
- **`aimode_config.ini`** - AI Mode specific settings
- **`system_prompt.txt`** - AI personality and behavior (in `config/prompts/`)

Both config files are **automatically created** with default values on first run if they don't exist.

---

## 🎛️ Main Repeater Configuration (`config.ini`)

### [General] Section

General settings.

```ini
[General]
language = el
```

#### `language`
- **Type:** String
- **Default:** `el` (Greek language)
- **Description:** Localization language

### [Audio] Section

Controls audio input/output and signal detection.

```ini
[Audio]
channels = 1
input_channel = left
rate = 44100
chunk = 1024
threshold = 500
min_talking = 0.2
silence_time = 0.5
audio_boost = 5.0
audio_buffer_max_seconds = 300
output_volume = 1.0
input_device = -1
output_device = -1
```

#### `channels`
- **Type:** Integer
- **Default:** `1` (mono)
- **Description:** Number of audio channels
- **Options:**
  - `1` - Mono (recommended for ham radio)
  - `2` - Stereo (use this if you're using a handheld as input)

#### `input_channel`
- **Type:** String
- **Default:** `left` (the default channel baofeng handhelds use for audio)
- **Description:** Audio channel selection
- **Options:**
  - `left` - Left Audio Channel (usually the correct one)
  - `right` - Right Audio Channel
  - `mono` - Mono Audio Output (same as setting `channels` to 1)
  - `stereo` - Stereo Audio Output

#### `rate`
- **Type:** Integer
- **Default:** `44100` (Hz)
- **Description:** Audio sample rate
- **Common values:**
  - `44100` - CD quality, recommended
  - `48000` - Professional audio
  - `22050` - Lower quality, less CPU
- **Note:** Must match your audio interface capabilities

#### `chunk`
- **Type:** Integer
- **Default:** `1024` (samples)
- **Description:** Audio buffer size for processing
- **Impact:**
  - **Smaller** (512): Lower latency, more CPU usage
  - **Larger** (2048): Higher latency, less CPU usage
- **Recommended:** `1024` for good balance

#### `threshold`
- **Type:** Integer
- **Default:** `500`
- **Description:** Audio level needed to trigger repeater
- **How to tune:**
  1. Start with `500`
  2. Too sensitive (background noise triggers)? Increase to `700-1000`
  3. Not sensitive enough (misses signals)? Decrease to `300-400`
- **Typical ranges:**
  - Quiet audio feed: `400-600`
  - Moderate noise: `600-800`
  - Noisy audio feed: `800-1200`

#### `min_talking`
- **Type:** Float (seconds)
- **Default:** `0.2`
- **Description:** Minimum audio duration that is considered speech

#### `silence_time`
- **Type:** Float (seconds)
- **Default:** `0.5`
- **Description:** How long to wait after silence before roger beep
- **Impact:**
  - **Shorter** (0.3): Quick roger beep, may cut off speech
  - **Longer** (1.0): Delays roger beep, more natural
- **Recommended:** `0.5` for most use cases

#### `audio_boost`
- **Type:** Float
- **Default:** `5.0`
- **Description:** Input audio amplification multiplier
- **Examples:**
  - `1.0` - No boost (original volume)
  - `2.0` - Double volume
  - `5.0` - 5x amplification (default)
  - `10.0` - Very loud (risk of distortion)
- **Warning:** High values can cause clipping/distortion
- **Tip:** Start at `5.0` and adjust based on your radio's output level

#### `audio_buffer_max_seconds`
- **Type:** Float (seconds)
- **Default:** `300`
- **Description:** Max duration of shared audio buffer (only affects custom modules)

#### `output_volume`
- **Type:** Float
- **Default:** `1.0`
- **Description:** Output audio gain control (from 0 to 5)

#### `input_device`
- **Type:** String
- **Default:** `-1` (default audio device)
- **Description:** Input Audio Device index or (partial) name

#### `output_device`
- **Type:** String
- **Default:** `-1` (default audio device)
- **Description:** Output Audio Device index or (partial) name

---

### [Paths] Section

File locations for audio, flags, and data.

```ini
[Paths]
cancel_file = flags/cancel_ai.flag
ai_ready_file = flags/ai_ready.flag
loading_file = audio/system/loading_loop.wav
ding_file = audio/system/ding.wav
timeout_file = audio/system/timeout.wav
ai_mode_file = audio/system/ai_mode.wav
menu_file = audio/system/menu.wav
repeater_info_file = audio/system/repeater_info.wav
callsign_prompt_file = audio/system/callsign_prompt.wav
```

**All paths are relative to the project root directory.**

#### Flag Files
- `cancel_file` - Created when user cancels AI Mode (DTMF `*`)
- `ai_ready_file` - Created when AI is ready to accept input

**Note:** You don't need to create these manually; they're managed automatically.

#### System Audio Files
These files must be created/recorded:

| File | Purpose | Typical Length |
|------|---------|---------------|
| `loading_loop.wav` | Plays while AI initializes | 2-5 seconds (loops) |
| `ding.wav` | AI ready notification | 0.2 seconds |
| `timeout_file.wav` | AI session ended | 1-2 seconds |
| `ai_mode.wav` | "AI Mode activated" | 2-3 seconds |
| `menu.wav` | DTMF commands list | 30-60 seconds |
| `repeater_info.wav` | Station information | 20-40 seconds |
| `callsign_prompt.wav` | "Please speak callsign" | 2-3 seconds |

Note: I have provided some example audio files in the repository, but you should make your own for production use!

---

### [CW] Section

Morse code identification settings.

```ini
[CW]
tone_freq = 800
tone_duration = 0.2
tone_volume = 1.0
callsign = N0CALL
wpm = 20
farnsworth_wpm = 
id_interval = 600
voice_id_interval = 1200
```

#### `tone_freq`
- **Type:** Integer (Hz)
- **Default:** `800`
- **Description:** CW tone frequency
- **Typical range:** `600-1000` Hz
- **Standard:** `800` Hz is common for CW

#### `tone_duration`
- **Type:** Float (seconds)
- **Default:** `0.2`
- **Description:** Base duration for tones (unused in current implementation)

#### `tone_volume`
- **Type:** Float
- **Default:** `1.0`
- **Range:** `0.0` to `1.0`
- **Description:** CW volume level
- **Adjust if:** CW ID is too loud or too quiet

#### `callsign`
- **Type:** String
- **Default:** `N0CALL`
- **Description:** **YOUR STATION CALLSIGN** ⚠️ MUST CHANGE
- **Format:** Any valid amateur radio callsign
- **Examples:** `W1ABC`, `SV2AAA`, `VE3XXX`
- **Legal requirement:** Must match your license

#### `wpm`
- **Type:** Integer
- **Default:** `20`
- **Description:** Words per minute for CW transmission
- **Common values:**
  - `15` - Slower, easier to copy
  - `20` - Standard speed (recommended)
  - `25-30` - Faster, for experienced operators

#### `farnsworth_wpm`
- **Type:** Integer or empty
- **Default:** *(empty - disabled)*
- **Description:** Effective WPM with extra spacing between characters
- **Usage:** Makes CW easier to learn
- **Example:** `wpm=20, farnsworth_wpm=15`
  - Characters sent at 20 WPM
  - Spacing stretched to 15 WPM effective speed
- **Leave empty** to disable Farnsworth timing

#### `id_interval`
- **Type:** Integer (seconds)
- **Default:** `600` (10 minutes)
- **Description:** How often to transmit CW ID
- **Legal requirement:**
  - **FCC (USA):** Every 10 minutes maximum
  - **Other countries:** Check local regulations
- **Recommended:** `600` seconds (10 minutes)
- **Testing:** Set to `60` (1 minute) for easier testing

#### `voice_id_interval`
- **Type:** Integer (seconds)
- **Default:** `1200` (20 minutes)
- **Description:** How often to transmit Voice ID
- **Testing:** Set to `60` (1 minute) for easier testing

---

### [Piper] Section

Text-to-speech voice model settings.

```ini
[Piper]
model_path = models/el_GR-joy-medium.onnx
temp_audio = audio/temp/piper_temp.wav
```

#### `model_path`
- **Type:** String (file path)
- **Default:** `models/el_GR-joy-medium.onnx`
- **Description:** Path to Piper TTS voice model
- **Greek voices:**
  - `el_GR-rapunzelina-low.onnx` - Low quality, fast, outdated
  - `el_GR-rapunzelina-medium.onnx` - Medium quality, outdated
  - `el_GR-joy-medium.onnx` - Higher quality, fast, most coherent
- **English voices:**
  - `en_US-lessac-medium.onnx` - Male, clear
  - `en_US-amy-low.onnx` - Female, fast
  - `en_GB-alan-low.onnx` - British accent
- **Download:** `python -m piper.download_voices <voice_name>`

#### `temp_audio`
- **Type:** String (file path)
- **Default:** `audio/temp/piper_temp.wav`
- **Description:** Temporary file for TTS output
- **Note:** Auto-deleted after playback

---

### [Weather] Section

OpenWeatherMap API integration.

```ini
[Weather]
api_key = your_api_key_here
city = Serres,GR
cache_file = data/cache/weather_cache.json
cache_duration = 900
```

#### `api_key`
- **Type:** String
- **Default:** `your_api_key_here`
- **Description:** OpenWeatherMap API key
- **Get one:** [openweathermap.org/api](https://openweathermap.org/api)
- **Free tier:** 1000 calls/day (plenty for repeater use)
- **Required:** Weather feature won't work without this

#### `city`
- **Type:** String
- **Default:** `Serres,GR`
- **Format:** `CityName,CountryCode`
- **Examples:**
  - `London,GB`
  - `New York,US`
  - `Tokyo,JP`
  - `Athens,GR`
- **Find city codes:** [openweathermap.org/find](https://openweathermap.org/find)

#### `cache_file`
- **Type:** String (file path)
- **Default:** `data/cache/weather_cache.json`
- **Description:** Where to cache weather data
- **Purpose:** Reduces API calls, faster responses

#### `cache_duration`
- **Type:** Integer (seconds)
- **Default:** `900` (15 minutes)
- **Description:** How long to cache weather data
- **Recommended:** `900` (15 min) to `1800` (30 min)
- **Why cache?** Weather doesn't change that fast, saves API quota

---

### [Satellite] Section

Amateur satellite tracking configuration.

```ini
[Satellite]
tle_cache_file = data/cache/tle_cache.txt
satellites = ISS (ZARYA), NOAA 15, NOAA 19, RADFXSAT (FOX-1B), SAUDISAT 1C (SO-50)
tle_url1 = https://celestrak.org/NORAD/elements/gp.php?GROUP=stations&FORMAT=tle
tle_url2 = https://celestrak.org/NORAD/elements/gp.php?GROUP=noaa&FORMAT=tle
tle_url3 = https://celestrak.org/NORAD/elements/gp.php?GROUP=amateur&FORMAT=tle
```

#### `tle_cache_file`
- **Type:** String (file path)
- **Default:** `data/cache/tle_cache.txt`
- **Description:** Cached TLE (orbital element) data
- **Update frequency:** Daily

#### `satellites`
- **Type:** Comma-separated list
- **Default:** `ISS (ZARYA), NOAA 15, NOAA 19, RADFXSAT (FOX-1B), SAUDISAT 1C (SO-50)`
- **Description:** Which satellites to track
- **Format:** Exact names from TLE data
- **Popular satellites:**
  ```ini
  satellites = ISS (ZARYA), SO-50, AO-91, AO-92, FO-29, NOAA 15, NOAA 18, NOAA 19
  ```
- **Note:** Names must match TLE data exactly (case-sensitive)

#### `tle_url1`, `tle_url2`, `tle_url3`, ...
- **Type:** String (URL)
- **Description:** Sources for TLE data
- **Default sources:**
  - Celestrak space stations (ISS, etc.)
  - Celestrak NOAA weather satellites
  - Celestrak amateur radio satellites
- **Add more:** Just add `tle_url4`, `tle_url5`, etc.
- **Custom TLE sources:** Any URL returning TLE format

**Example - Add more satellites:**
```ini
tle_url4 = https://celestrak.org/NORAD/elements/gp.php?GROUP=geo&FORMAT=tle
```

---

### [Callsign] Section

Callsign lookup database configuration.

```ini
[Callsign]
radioid_csv_url = https://radioid.net/static/user.csv
radioid_local_file = data/cache/user.csv
database_file = data/databases/callsigns.db
```

#### `radioid_csv_url`
- **Type:** String (URL)
- **Default:** `https://radioid.net/static/user.csv`
- **Description:** RadioID.net callsign database
- **Update frequency:** Auto-downloads on startup
- **Size:** ~15MB CSV file

#### `radioid_local_file`
- **Type:** String (file path)
- **Default:** `data/cache/user.csv`
- **Description:** Local cache of CSV data

#### `database_file`
- **Type:** String (file path)
- **Default:** `data/databases/callsigns.db`
- **Description:** SQLite database for fast lookups
- **Auto-generated:** Converted from CSV on first run

**Note:** Database updates automatically when CSV is re-downloaded.

---

### [Location] Section

Your station's coordinates for weather and satellites.

```ini
[Location]
latitude = 41.08
longitude = 23.55
elevation = 50
timezone = Europe/Athens
```

#### `latitude`
- **Type:** Float (decimal degrees)
- **Default:** `41.08` (Serres, Greece)
- **Range:** `-90.0` to `90.0`
- **Format:** Positive = North, Negative = South
- **Examples:**
  - London: `51.5074`
  - New York: `40.7128`
  - Sydney: `-33.8688`
- **Find yours:** Google Maps right-click → coordinates

#### `longitude`
- **Type:** Float (decimal degrees)
- **Default:** `23.55` (Serres, Greece)
- **Range:** `-180.0` to `180.0`
- **Format:** Positive = East, Negative = West
- **Examples:**
  - London: `-0.1278`
  - New York: `-74.0060`
  - Sydney: `151.2093`

#### `elevation`
- **Type:** Float (meters)
- **Default:** `50`
- **Description:** Height above sea level
- **Impact:** Minor effect on satellite calculations
- **Find yours:** Google "<your location> elevation"

#### `timezone`
- **Type:** String
- **Default:** `Europe/Athens`
- **Description:** IANA timezone identifier
- **Examples:**
  - US Eastern: `America/New_York`
  - US Pacific: `America/Los_Angeles`
  - UK: `Europe/London`
  - Japan: `Asia/Tokyo`
- **Find yours:** [wikipedia.org/wiki/List_of_tz_database_time_zones](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
- **Important:** Used for correct time announcements and satellite passes

---

### [Database] Section

Paths to data files.

```ini
[Database]
fun_facts_file = data/databases/fun_facts.txt
```

#### `fun_facts_file`
- **Type:** String (file path)
- **Default:** `data/databases/fun_facts.txt`
- **Description:** Text file with ham radio facts (one per line)
- **Format:**
  ```text
  Το APRS σημαίνει Automatic Packet Reporting System.
  Ο Marconi έλαβε το πρώτο διατλαντικό σήμα το 1901.
  # Lines starting with # are comments
  ```
- **Encoding:** UTF-8 (for Greek text)

---

### [Commands] Section

Settings for DTMF handling.

```ini
[Commands]
max_commands = 3
window_seconds = 60
dtmf_prefix = 
```

#### `max_commands`
- **Type:** Integer
- **Default:** `3`
- **Description:** Maximum number of commands allowed during the time window

#### `window_seconds`
- **Type:** Integer
- **Default:** `60`
- **Description:** Time window for DTMF commands

#### `dtmf_prefix`
- **Type:** String
- **Default:** *(empty - disabled)*
- **Description:** Prefix for allowing DTMF commands

---

## 🤖 AI Mode Configuration (`aimode_config.ini`)

### [Audio] Section

AI Mode audio capture settings.

```ini
[Audio]
channels = 1
input_channel = left
rate = 44100
chunk = 1024
threshold = 500
min_talking = 0.2
pre_roll_seconds = 0.25
tail_seconds = 0.3
output_volume = 1
input_device = -1
output_device = -1
```

#### `pre_roll_seconds`
- **Type:** Float (seconds)
- **Default:** `0.25`
- **Description:** The duration of audio kept in a deque until speech is confirmed. When the speech threshold trips, they're prepended, so the first word is not cut off

#### `tail_seconds`
- **Type:** Float (seconds)
- **Default:** `0.3`
- **Description:** How much audio of silence after speech is kept

**The rest is the same as the main config [Audio] section.** See above for details.

**Note:** These settings can differ from main repeater if needed (e.g., different threshold for AI input).

---

### [Paths] Section

AI-specific file paths.

```ini
[Paths]
output_file = audio/temp/recorded_audio.wav
cancel_file = flags/cancel_ai.flag
ready_file = flags/ai_ready.flag
context_file = data/context/conversation_context.json
system_prompt_file = config/prompts/system_prompt.txt
```

#### `output_file`
- **Type:** String (file path)
- **Default:** `audio/temp/recorded_audio.wav`
- **Description:** Temporary recording for speech input
- **Note:** Auto-deleted after transcription

#### `context_file`
- **Type:** String (file path)
- **Default:** `data/context/conversation_context.json`
- **Description:** Stores conversation history
- **Format:** JSON with messages and timestamps
- **Persistence:** Survives restarts

#### `system_prompt_file`
- **Type:** String (file path)
- **Default:** `config/prompts/system_prompt.txt`
- **Description:** AI personality and instructions
- **See:** [AI Mode Guide - Customizing Personality](AI-Mode#-customizing-ai-personality)

---

### [AI] Section

Language model settings.

```ini
[AI]
whisper_model_size = small
ollama_model = gemma3
temperature = 0.2
ollama_host = localhost
ollama_port = 11434
ollama_use_https = false
auto_adjust_timeout = true
preload_model = false
```

#### `whisper_model_size`
- **Type:** String
- **Default:** `small`
- **Options:** `tiny`, `base`, `small`, `medium`, `large`

#### `ollama_model`
- **Type:** String
- **Default:** `gemma3`
- **Description:** Which Ollama LLM to use

#### `temperature`
- **Type:** Float
- **Default:** `0.2`
- **Range:** `0.0` to `2.0`
- **Description:** Response randomness/creativity
- **Scale:**
  - `0.0` - Deterministic, same answer every time
  - `0.1-0.3` - **Focused, factual (recommended for technical)**
  - `0.5-0.7` - Balanced, some variation
  - `0.8-1.0` - Creative, varied responses
  - `1.5+` - Very creative, ⚠️ Potentially incoherent
- **For ham radio:** Keep at `0.2-0.7` for accurate technical information

#### `ollama_host`
- **Type:** String
- **Default:** `localhost`
- **Description:** The IP address where the Ollama server is running

#### `ollama_host`
- **Type:** Int
- **Default:** `11434`
- **Description:** The port of the Ollama server

#### `ollama_use_https`
- **Type:** Boolean
- **Default:** `False`
- **Description:** Whether the Ollama server is using the HTTPS protocol

#### `ollama_api_key`
- **Type:** String
- **Default:** ``
- **Description:** For future auth support

#### `auto_adjust_timeout`
- **Type:** Boolean
- **Default:** `True`
- **Description:** Whether the LLM timeout is adjusted when loading the model

#### `preload_model`
- **Type:** Boolean
- **Default:** `False`
- **Description:** Whether to preload the Ollama model

---

### [Timing] Section

Timeout and recording settings.

```ini
[Timing]
default_timeout = 60
silence_limit_seconds = 2
llm_timeout = 45
llm_connect_timeout = 10
```

#### `default_timeout`
- **Type:** Integer (seconds)
- **Default:** `60`
- **Description:** Max time for AI Mode session
- **Impact:**
  - **Too short** (30s): User might get cut off
  - **Too long** (120s): Ties up repeater
- **Recommended:** `60` for single exchanges, `120` for conversations

#### `silence_limit_seconds`
- **Type:** Integer (seconds)
- **Default:** `2`
- **Description:** Silence duration before ending recording
- **Impact:**
  - **Shorter** (1s): Ends recording quickly, may cut off slow speakers
  - **Longer** (3s): More forgiving, but delays transcription
- **Recommended:** `2` seconds for most users

#### `llm_timeout`
- **Type:** Integer (seconds)
- **Default:** `45`
- **Description:** Max time for LLM response
- **Impact:**
  - **Too short** (10s): AI might not finish generation
  - **Too long** (120s): Ties up repeater
- **Recommended:** `30` for smaller models, `60` for larger models

#### `llm_connect_timeout`
- **Type:** Integer (seconds)
- **Default:** `10`
- **Description:** Max time for connecting to the Ollama server
- **Impact:**
  - **Too short** (2s): Might not connect in time
  - **Too long** (30s): Waits too long if not connected

---

### [Context] Section

Conversation history management.

```ini
[Context]
max_context_messages = 20
context_timeout_minutes = 30
```

#### `max_context_messages`
- **Type:** Integer
- **Default:** `20`
- **Description:** How many message pairs to remember
- **Calculation:** 20 messages = 10 user + 10 AI responses
- **Impact:**
  - **More** (40+): Better continuity, more RAM, slower
  - **Less** (10): Faster, less RAM, may lose context
- **Recommended:** `20` for general use, `30-40` for long conversations

#### `context_timeout_minutes`
- **Type:** Integer (minutes)
- **Default:** `30`
- **Description:** Clear context after this much inactivity
- **Impact:**
  - **Shorter** (15): Better privacy, fresh starts
  - **Longer** (60): Maintains context longer
- **Recommended:** `30` minutes

---

### [Piper] Section

AI Mode TTS settings (same as main config).

```ini
[Piper]
model_path = models/el_GR-rapunzelina-low.onnx
temp_audio = audio/temp/piper_ai_temp.wav
```

**See main config [Piper] section above.**

---

### [ThinkingSound] Section

Processing feedback sound.

```ini
[ThinkingSound]
enabled = true
volume = 0.6
```

#### `enabled`
- **Type:** Boolean
- **Default:** `true`
- **Options:** `true` or `false`
- **Description:** Play melody while AI processes
- **Disable if:** You prefer silence during processing

#### `volume`
- **Type:** Float
- **Default:** `0.6`
- **Range:** `0.0` (silent) to `1.0` (full volume)
- **Description:** Thinking sound volume level
- **Adjust:** If too loud or too quiet

---

## 🎯 Configuration Best Practices

### Security

✅ **Do:**
- Keep `config.ini` permissions restricted (`chmod 600`)
- Use `.gitignore` for config files with secrets

❌ **Don't:**
- Share your API keys publicly
- Use default callsign `N0CALL` (change it!)

### Performance

✅ **Do:**
- Match Whisper/Ollama model sizes to your hardware
- Use appropriate cache durations
- Monitor RAM usage with `htop`

❌ **Don't:**
- Use `large` models on Raspberry Pi with less than 8GB RAM
- Set cache_duration too low (wastes API calls)
- Set max_context_messages extremely high

### Reliability

✅ **Do:**
- Test configuration changes before deploying
- Keep backups of working configs
- Document custom settings

❌ **Don't:**
- Edit configs while repeater is running
- Change multiple settings at once (hard to debug)
- Forget to restart after config changes

---

## 🔄 Applying Configuration Changes

### Method 1: Restart the Repeater

```bash
# Stop repeater (Ctrl+C if running in foreground)
# Start again:
python repeater.py

# Or if running as service:
sudo systemctl restart chatrf
```

### Method 2: Edit and Test

1. Stop the repeater
2. Edit config file
3. Start repeater and watch logs
4. Test the changed feature
5. If issues, revert and restart

### Validation

After changing config:

```bash
# Check syntax (no obvious errors)
cat config/settings/config.ini

# Test specific features
# Audio settings: Record and listen
# DTMF commands: Try each command
# AI Mode: Activate and test
```

---

## 🛠️ Troubleshooting Configuration

### Config File Not Found

**Symptom:** "Config file not found" warning

**Solution:**
```bash
# Delete any partial config
rm config/settings/config.ini
rm config/settings/aimode_config.ini

# Restart - will auto-create defaults
python repeater.py
```

### Invalid Config Values

**Symptom:** Errors on startup like "invalid literal for int()"

**Solution:**
1. Check data types match (integers, floats, strings)
2. No quotes around values in INI files
3. Boolean values must be exactly `true` or `false`

**Example of correct format:**
```ini
threshold = 500          # Integer, no quotes
temperature = 0.2        # Float, decimal point
callsign = N0CALL        # String, no quotes
enabled = true           # Boolean, lowercase
```

### Changes Not Taking Effect

**Symptom:** Changed config but behavior hasn't changed

**Solution:**
1. **Did you restart?** Changes need restart
2. **Right config file?** Check you edited the correct one
3. **Cached data?** Delete cache files and restart
4. **Overridden by command-line?** Check startup arguments

### API Keys Not Working

**Symptom:** Weather/callsign features fail

**Solution:**
1. Verify API key is correct (no extra spaces)
2. Check API key is active on provider's website
3. Test API key manually:
   ```bash
   curl "https://api.openweathermap.org/data/2.5/weather?q=London&appid=YOUR_KEY"
   ```

---

## 📝 Configuration Templates

### Minimal Config (Testing)

```ini
[Audio]
threshold = 500
audio_boost = 5.0

[CW]
callsign = YOUR_CALL
wpm = 20
id_interval = 60  # 1 minute for testing

[Location]
latitude = YOUR_LAT
longitude = YOUR_LON
timezone = YOUR_TIMEZONE
```

### Production Config (Full Features)

All sections populated with your:
- Callsign and location
- API keys (weather, etc.)
- Custom satellites
- Tuned audio settings
- Optimized model sizes

### Contest/Field Day Config

```ini
[AI]
whisper_model_size = tiny      # Fastest
ollama_model = gemma2:2b       # Fast responses
temperature = 0.1              # Very focused

[Timing]
default_timeout = 30           # Quick exchanges
silence_limit_seconds = 1      # Fast cutoff

[Context]
max_context_messages = 10      # Less memory
context_timeout_minutes = 15   # Short sessions
```

---

## 🎓 Next Steps

Now that you understand configuration:

- **[DTMF Commands](DTMF-Commands)** - Use all the features
- **[AI Mode Guide](AI-Mode)** - Deep dive into AI settings
- **[Adding Features](Adding-Features)** - Customize ChatRF

---

**Pro tip:** Keep a backup of your working config file! Copy it to `config.ini.backup` before making major changes.

*Questions about configuration? Ask in [GitHub Discussions](https://github.com/zisispolychronidis/ChatRF/discussions)*