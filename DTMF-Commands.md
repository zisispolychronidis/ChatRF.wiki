# DTMF Commands Reference

ChatRF uses DTMF (Dual-Tone Multi-Frequency) tones for remote control. Simply press buttons on your radio's keypad to activate various features and information services.

## 🎹 Quick Reference

| Key | Command | Description |
|-----|---------|-------------|
| `*` | AI Mode | Activate/Cancel conversational AI |
| `#` | Menu | Play DTMF command menu |
| `0` | Repeater Info | Station information and capabilities |
| `1` | Time & Date | Current time and date in Greek |
| `2` | Weather | Local weather conditions |
| `3` | Band Conditions | HF propagation and solar data |
| `4` | Fun Fact | Random ham radio trivia |
| `5` | Callsign Lookup | Look up operator information |
| `6` | Satellite Passes | Upcoming satellite predictions |
| `7` | Random Meme | Play random audio clip |

---

## 📞 Detailed Commands

### `*` - AI Mode

**Function:** Activate or cancel the conversational AI assistant

**Usage:**
- **First press:** Activates AI Mode
  - You'll hear: "Λειτουργία τεχνητής νοημοσύνης ενεργοποιήθηκε"
  - Loading loop plays while AI initializes
  - Wait for "ding" sound, then speak your question
  
- **Second press:** Cancels AI Mode
  - Immediately stops the AI session
  - Useful for quick exit without waiting for timeout

**Example:**
```
Press *
Wait for ding
"Τι είναι το APRS;"
[AI responds]
Press * to exit
```

**Notes:**
- AI Mode has a 60-second timeout by default
- Conversations are remembered across activations
- See [AI Mode Guide](AI-Mode) for detailed information

**Audio Files:**
- `audio/system/ai_mode.wav` - Activation announcement
- `audio/system/loading_loop.wav` - Loading sound
- `audio/system/ding.wav` - Ready notification
- `audio/system/timeout.wav` - Session end

---

### `#` - Menu

**Function:** Play the DTMF command menu

**What it does:**
- Announces all available DTMF commands
- Helpful for new users or visitors
- Customizable audio message

**Example menu message:**
```
"Καλώς ήρθατε στον αναμεταδότη SV2TMT. 
Πατήστε αστερίσκο για τεχνητή νοημοσύνη,
δίεση για μενού,
μηδέν για πληροφορίες σταθμού,
ένα για ώρα και ημερομηνία,
δύο για καιρό,
τρία για συνθήκες ζωνών,
τέσσερα για ενδιαφέρον γεγονός,
πέντε για αναζήτηση διακριτικού,
έξι για διελεύσεις δορυφόρων,
και επτά για τυχαίο ήχο."
```

**Customization:**
- Edit or re-record `audio/system/menu.wav`
- Use Piper TTS to generate in Greek or English
- Keep it under 60 seconds for best experience

**Audio File:**
- `audio/system/menu.wav`

---

### `0` - Repeater Info

**Function:** Play station information and capabilities

**Typical content:**
- Station callsign
- Location (city, grid square)
- Frequency and offset
- Available features (AI, weather, satellites, etc.)
- Contact information or website
- Special announcements

**Example message:**
```
"Αυτός είναι ο αναμεταδότης SV2TMT που βρίσκεται στις Σέρρες, 
Ελλάδα. Διαθέτει τεχνητή νοημοσύνη, πληροφορίες καιρού, 
δορυφορικές διελεύσεις, και πολλά άλλα. Για περισσότερες 
πληροφορίες, επισκεφθείτε το GitHub μας."
```

**Customization:**
- Record your own message with station details
- Include your locator (e.g., "KN01aa")
- Mention any special features or events
- Add operating hours if applicable

**Audio File:**
- `audio/system/repeater_info.wav`

---

### `1` - Time & Date

**Function:** Announce current time and date in Greek

**What it announces:**
- Current hour and minute
- Day, month, and year
- Automatically formatted in Greek

**Example output:**
```
"Η ώρα είναι δύο και δεκαπέντε. 
Σήμερα είναι 29 Οκτωβρίου του 2025."
```

**How it works:**
```python
# Time in 12-hour format
hour = now.hour % 12  # Converts to 12-hour
minute = now.minute

# Greek month names
GREEK_MONTHS = {
    "January": "Ιανουαρίου",
    "February": "Φεβρουαρίου",
    # ... etc
}
```

**Configuration:**
Make sure your timezone is set correctly in `config/settings/config.ini`:
```ini
[Location]
timezone = Europe/Athens  # Your timezone
```

**Voice Output:**
- Synthesized by Piper TTS
- No pre-recorded audio needed
- Updates in real-time

**Use Cases:**
- Time checks during contests
- Coordinating schedules
- Testing TTS functionality

---

### `2` - Weather

**Function:** Current weather conditions for your location

**What it announces:**
- Weather description (clear, cloudy, rain, etc.)
- Temperature in Celsius
- Humidity percentage
- Wind speed in Beaufort scale

**Example output:**
```
"Ο καιρός στην περιοχή Serres,GR είναι αίθριος, 
με θερμοκρασία 22 βαθμούς Κελσίου, 
υγρασία 65 τοις εκατό, 
και ανέμους 3 μποφόρ."
```

**Setup:**

1. Get free API key from [OpenWeatherMap](https://openweathermap.org/api)

2. Configure in `config/settings/config.ini`:
```ini
[Weather]
api_key = your_api_key_here
city = YourCity,CountryCode  # e.g., Serres,GR
cache_duration = 900  # 15 minutes
```

**How it works:**
- Fetches data from OpenWeather API
- Caches results for 15 minutes (configurable)
- Converts wind speed (m/s) to Beaufort scale
- Synthesizes Greek speech with Piper

**Beaufort Scale Conversion:**
```python
# Wind speed in m/s converted to Beaufort (0-12)
0-0.5 m/s   = 0 Beaufort (Calm)
0.5-1.5 m/s = 1 Beaufort (Light air)
...
32.6+ m/s   = 12 Beaufort (Hurricane)
```

**Troubleshooting:**
- No weather data? Check your API key is valid
- Wrong location? Verify city format in config
- Old data? Reduce cache_duration

**Cache File:**
- `data/cache/weather_cache.json`

---

### `3` - Band Conditions

**Function:** HF band conditions and solar data

**What it announces:**
- Solar Flux Index (SFI)
- K-Index (geomagnetic activity)
- Sunspot count
- X-ray solar flare level
- Signal noise level
- Conditions for 80m, 40m, 30m, 20m, 17m, 15m, 12m, 10m

**Example output:**
```
"Ο δείκτης ηλιακής ροής είναι 150, 
ο δείκτης Κ είναι 2, 
ο αριθμός των ηλιακών κηλίδων είναι 80, 
και η ακτινοβολία X-ray είναι B5. 
Θόρυβος σήματος: S3. 
Καταστάσεις HF κατά τη διάρκεια της ημέρας: 
80 και 40 μέτρα: καλές, 
30 και 20 μέτρα: καλές, 
17 και 15 μέτρα: μέτριες, 
12 και 10 μέτρα: κακές."
```

**Data Source:**
- HamQSL Solar XML feed
- Updates automatically every hour
- No API key required (public service)

**Understanding the Data:**

| Metric | Good | Fair | Poor |
|--------|------|------|------|
| **SFI** (Solar Flux) | >150 | 100-150 | <100 |
| **K-Index** | 0-2 | 3-4 | 5+ |
| **Sunspots** | >100 | 50-100 | <50 |

**Band Conditions:**
- **Good**: Excellent propagation expected
- **Fair**: Moderate propagation, may be noisy
- **Poor**: Difficult propagation, high absorption

**How it works:**
```python
# Fetches XML from HamQSL
response = requests.get("https://www.hamqsl.com/solarxml.php")

# Parses solar data
sfi = data.findtext("solarflux")
kindex = data.findtext("kindex")
sunspots = data.findtext("sunspots")

# Gets HF band conditions (day/night)
bands = data.find("calculatedconditions")
```

**Use Cases:**
- Planning DX operations
- Contest preparation
- Understanding propagation
- Educational demonstrations

**Voice Output:**
- Synthesized in Greek by Piper
- Real-time data (no cache)

---

### `4` - Fun Fact

**Function:** Random ham radio trivia or interesting fact

**What it does:**
- Randomly selects from a database of facts
- Speaks the fact using Piper TTS
- Educational and entertaining

**Example facts:**
```
"Η πρώτη ραδιοερασιτεχνική επικοινωνία πραγματοποιήθηκε το 1921."

"Το QRP σημαίνει χαμηλή ισχύ, συνήθως κάτω από 5 watt."

"Ο Διεθνής Διαστημικός Σταθμός έχει ραδιοερασιτεχνικό εξοπλισμό 
και μπορείτε να επικοινωνήσετε μαζί του!"
```

**Setup:**

Create/edit `data/databases/fun_facts.txt`:
```text
Το APRS σημαίνει Automatic Packet Reporting System.
Ο Marconi έλαβε το πρώτο διατλαντικό ασύρματο σήμα το 1901.
Το FT8 είναι ένα ψηφιακό mode που μπορεί να λειτουργήσει με -21 dB SNR.
Το CW (Continuous Wave) είναι η πιο αποδοτική μέθοδος επικοινωνίας.
# Add more facts, one per line
```

**File Format:**
- One fact per line
- UTF-8 encoding for Greek text
- Comments with `#` are ignored
- Keep facts under 200 characters for brevity

**Customization Ideas:**
- Club history and achievements
- Local repeater information
- Technical tips and tricks
- Antenna building advice
- License class study hints
- Famous ham radio operators
- Historical events

**Example Technical Facts:**
```text
Η ζώνη των 2 μέτρων είναι 144-148 MHz.
Ένα dipole έχει μήκος περίπου 468 / συχνότητα σε MHz.
Το VSWR κάτω από 1.5:1 θεωρείται άριστο.
Το gain μιας κεραίας μετριέται σε dBi ή dBd.
```

**How it works:**
```python
with open("data/databases/fun_facts.txt", "r") as f:
    facts = [line.strip() for line in f if line.strip()]

fact = random.choice(facts)
self.speak_with_piper(fact)
```

**Voice Output:**
- Synthesized by Piper TTS
- Automatically handles Greek and English text

---

### `5` - Callsign Lookup

**Function:** Look up operator information by callsign

**What it does:**
- Prompts you to speak a callsign
- Records and transcribes using Whisper
- Looks up in RadioID.net database
- Announces operator name, city, and country

**Example interaction:**
```
Press 5
[Prompt]: "Παρακαλώ πείτε το διακριτικό."

Speak: "Sierra Victor Two Tango Mike Tango"
  or: "Σιέρα Βίκτορ Δύο Τάνγκο Μάικ Τάνγκο"

[Response]: "Το διακριτικό S V 2 T M T ανήκει στον 
             Zisis Polychronidis από Serres, Greece."
```

**How it works:**

1. **Voice prompt** - Plays callsign_prompt.wav
2. **Recording** - Captures 8 seconds of audio
3. **Transcription** - Whisper converts speech to text
4. **Parsing** - Extracts callsign from phonetic alphabet:
   ```python
   # Supports both Greek and English phonetics
   "sierra" → "S"
   "σιέρα" → "S"
   "two" → "2"
   "δύο" → "2"
   ```
5. **Database lookup** - Searches RadioID SQLite database
6. **Response** - Speaks operator information

**Phonetic Alphabet Support:**

| NATO | Greek | Letter |
|------|-------|--------|
| Alpha | Άλφα | A |
| Bravo | Μπράβο | B |
| Charlie | Τσάρλι | C |
| Delta | Δέλτα | D |
| Echo | Έκο | E |
| Foxtrot | Φόξτροτ | F |
| Golf | Γκολφ | G |
| Hotel | Χοτέλ | H |
| India | Ίντια | I |
| Juliett | Τζούλιετ | J |
| Kilo | Κίλο | K |
| Lima | Λίμα | L |
| Mike | Μάικ | M |
| November | Νοβέμπερ | N |
| Oscar | Όσκαρ | O |
| Papa | Πάπα | P |
| Quebec | Κεμπέκ | Q |
| Romeo | Ρομέο | R |
| Sierra | Σιέρα | S |
| Tango | Τάνγκο | T |
| Uniform | Γιούνιφορμ | U |
| Victor | Βίκτορ | V |
| Whiskey | Ουίσκι | W |
| X-ray | Ξ-ρέι | X |
| Yankee | Γιάνκι | Y |
| Zulu | Ζουλού | Z |

**Number Recognition:**
- "zero/μηδέν" → 0
- "one/ένα/μία" → 1
- "two/δύο/δυο" → 2
- ... through nine/εννέα → 9

**Database:**
- Automatically downloads from RadioID.net
- Stored in SQLite format: `data/databases/callsigns.db`
- Updates on startup if older than 7 days
- Contains: Callsign, First Name, Last Name, City, Country

**Troubleshooting:**
- **"Δεν κατάλαβα το διακριτικό"** - Speak more clearly, use phonetic alphabet
- **"Δεν βρέθηκε το διακριτικό"** - Callsign not in RadioID database
- **Transcription errors** - Check microphone gain, reduce background noise

**Tips for best results:**
- Speak slowly and clearly
- Use standard phonetic alphabet
- Pause briefly between letters
- Avoid background noise

**Audio File:**
- `audio/system/callsign_prompt.wav`

---

### `6` - Satellite Passes

**Function:** Upcoming amateur satellite passes

**What it announces:**
- Next 3 satellite passes
- Satellite name
- AOS (Acquisition of Signal) time
- Times given in local timezone

**Example output:**
```
"Οι επόμενες διελεύσεις είναι: 
ISS (ZARYA): δύο και τριάντα ώρα Ελλάδος, 
NOAA 19: τέσσερις και δεκαπέντε ώρα Ελλάδος, 
SO-50: επτά και σαράντα πέντε ώρα Ελλάδος."
```

**Configuration:**

Set your location in `config/settings/config.ini`:
```ini
[Location]
latitude = 41.08      # Decimal degrees
longitude = 23.55     # Decimal degrees
elevation = 50        # Meters above sea level
timezone = Europe/Athens

[Satellite]
satellites = ISS (ZARYA), NOAA 15, NOAA 19, RADFXSAT (FOX-1B), SAUDISAT 1C (SO-50)
```

**Adding Custom Satellites:**
```ini
[Satellite]
satellites = ISS (ZARYA), NOAA 18, NOAA 19, FOX-1A, SO-50, AO-91, AO-92
```

**How it works:**

1. **Fetches TLEs** (Two-Line Elements) from Celestrak:
   ```python
   TLE_URLS = [
       "https://celestrak.org/NORAD/elements/gp.php?GROUP=stations",
       "https://celestrak.org/NORAD/elements/gp.php?GROUP=noaa",
       "https://celestrak.org/NORAD/elements/gp.php?GROUP=amateur"
   ]
   ```

2. **Calculates passes** using Skyfield library:
   - Only shows passes above 10° elevation
   - Looks 24 hours ahead
   - Finds AOS (rise) time for each satellite

3. **Formats in Greek** and speaks with Piper TTS

**TLE Cache:**
- Downloaded TLEs cached in `data/cache/tle_cache.txt`
- Reduces API calls and improves speed
- Updated when older than 1 day

**Popular Amateur Satellites:**

| Satellite | Description | Frequency |
|-----------|-------------|-----------|
| ISS | International Space Station | 145.800 MHz |
| SO-50 | FM satellite, easy for beginners | 145.850 MHz |
| AO-91 | Fox-1B, FM voice | 145.960 MHz |
| AO-92 | Fox-1D, FM voice | 145.880 MHz |
| NOAA 15/18/19 | Weather satellites (APT) | 137 MHz |

**Minimum Elevation:**
```python
# In repeater.py, adjust minimum elevation angle
times, events = sat.find_events(
    observer, now, t_end, 
    altitude_degrees=10.0  # Lower = more passes (but lower quality)
)
```

**Tips:**
- 10° minimum good for most locations
- Increase to 15-20° for better passes
- Decrease to 5° if you have clear horizon

**Dependencies:**
```bash
pip install skyfield pytz
```

**Troubleshooting:**
- **No passes found:** Check satellite names match TLE data exactly
- **Wrong times:** Verify timezone setting
- **No TLE data:** Check internet connection, TLE URLs

---

### `7` - Random Meme

**Function:** Play a random audio clip from your meme library

**What it does:**
- Randomly selects a WAV file from `audio/memes/`
- Plays it through the repeater
- Fun and entertaining for casual use

**Setup:**

1. Create the memes folder (auto-created on first run):
```bash
mkdir -p audio/memes
```

2. Add your audio clips:
```bash
# WAV format, mono, 44.1kHz recommended
audio/memes/
├── airhorn.wav
├── dramatic_chipmunk.wav
├── nyan_cat.wav
├── rick_roll.wav
├── sad_trombone.wav
└── windows_xp_startup.wav
```

**Audio Requirements:**
- **Format:** WAV (PCM)
- **Channels:** Mono preferred (stereo works)
- **Sample Rate:** 44.1kHz or 48kHz
- **Bit Depth:** 16-bit
- **Length:** Keep under 10 seconds for best experience

**Converting Audio Files:**
```bash
# Using ffmpeg to convert any audio to proper format
ffmpeg -i input.mp3 -ar 44100 -ac 1 -sample_fmt s16 output.wav

# Batch convert all files in a folder
for file in *.mp3; do
    ffmpeg -i "$file" -ar 44100 -ac 1 "${file%.mp3}.wav"
done
```

**Ideas for Memes:**
- Classic sound effects (airhorn, sad trombone, crickets)
- Famous radio clips ("Roger, Roger", "Copy that")
- Ham radio humor ("CQ CQ CQ this is...")
- Station IDs from famous movies/shows
- Holiday greetings (seasonal rotation)
- Contest exchange examples
- Inside jokes from your club

**Making it Seasonal:**
```bash
# Create seasonal folders
audio/memes/halloween/
audio/memes/christmas/
audio/memes/field_day/

# Modify repeater.py to use seasonal folder based on date
```

**How it works:**
```python
meme_folder = "audio/memes"
meme_files = [f for f in os.listdir(meme_folder) 
              if f.lower().endswith(".wav")]

if meme_files:
    random_file = random.choice(meme_files)
    self.play_audio(os.path.join(meme_folder, random_file))
```

**Etiquette:**
- Keep memes appropriate for all audiences
- Don't overuse (it gets annoying!)
- Consider your club's tone and culture
- Avoid copyrighted material in public use
- Be mindful of frequency coordination

**Pro tip:** Record your own custom clips with inside jokes from your ham radio club!

---

## 🛠️ Advanced DTMF Features

### Disabling DTMF Commands

Run repeater without DTMF:
```bash
python repeater.py --no-dtmf
```

### Adding Custom DTMF Commands

To add your own DTMF command:

1. **Edit `repeater.py`** in the `dtmf_listener()` method:

```python
elif detected == '8':  # New command
    if not self.play_custom_feature:
        self.play_custom_feature = True
        logger.info("Custom feature scheduled")
```

2. **Add the feature handler** in `run_repeater()`:

```python
# Custom feature playback
if self.play_custom_feature:
    try:
        # Your custom code here
        self.speak_with_piper("Η προσαρμοσμένη λειτουργία σας!")
    except Exception as e:
        logger.error(f"Error in custom feature: {e}")
    finally:
        self.play_custom_feature = False
```

3. **Initialize the flag** in `__init__`:

```python
self.play_custom_feature = False
```

**Example custom features:**
- `8` - Station statistics (uptime, QSO count)
- `9` - Emergency/ARES information
- `*#` - Two-key combinations for advanced features
- Long press detection (hold key for 2+ seconds)

### DTMF Sequences

For more complex commands, implement sequences:

```python
# Store last DTMF digit
self.last_dtmf = ""
self.dtmf_sequence = []

# In dtmf_listener
if detected:
    self.dtmf_sequence.append(detected)
    
    # Check for sequences
    if self.dtmf_sequence == ['*', '7', '3']:
        # Advanced feature triggered by *73
        self.advanced_feature = True
        self.dtmf_sequence = []
```

### DTMF Feedback Tones

Add confirmation beeps:

```python
elif detected == '2':
    self.play_tone(1000, 0.1)  # Quick confirmation beep
    self.play_weather = True
```

---

## 🎯 Best Practices

### For Users

✅ **Do:**
- Wait for roger beep before pressing DTMF
- Press keys firmly and briefly (not too fast)
- Listen for confirmation before repeating
- Use `#` menu if you forget commands

❌ **Don't:**
- Spam DTMF commands rapidly
- Hold keys too long (causes double-detection)
- Expect instant responses (some features take time)
- Use during someone else's transmission

### For Station Operators

✅ **Do:**
- Keep menu message updated and concise
- Test all DTMF commands regularly
- Monitor feature usage in logs
- Disable unused features to reduce complexity
- Document custom commands for users

❌ **Don't:**
- Make DTMF menu too long (>60 seconds)
- Add too many commands (confusing)
- Forget to update audio files after changes
- Enable features without testing first

---

## 📊 DTMF Command Statistics

Track command usage:

```python
# Add to repeater.py __init__
self.dtmf_stats = {
    'ai_mode': 0,
    'weather': 0,
    'time': 0,
    'satellites': 0,
    # ... etc
}

# In dtmf_listener
elif detected == '2':
    self.dtmf_stats['weather'] += 1
    self.play_weather = True
```

View stats with a custom command:
```python
elif detected == '9':
    stats_text = f"AI mode: {self.dtmf_stats['ai_mode']}, Weather: {self.dtmf_stats['weather']}"
    self.speak_with_piper(stats_text)
```

---

## 🔧 Extending DTMF Functionality

Want to add your own DTMF commands, sequences, or statistics tracking? 

Check out the **[Adding Custom Features](Adding-Features)** guide for:
- Creating new DTMF commands (step-by-step)
- Implementing DTMF sequences (*73, etc.)
- Adding confirmation beeps
- Tracking command usage statistics
- Advanced DTMF patterns

---

## 🔧 Troubleshooting DTMF

### DTMF Tones Not Detected

**Symptoms:** No response when pressing keys

**Solutions:**
1. **Check audio levels** - DTMF tones must be clear and loud enough
2. **Increase microphone gain** on the radio
3. **Reduce noise** - DTMF needs clean tones
4. **Test with different radios** - Some radios have weak DTMF
5. **Check DTMF duration** - Keys should be pressed for 0.1-0.3 seconds

### Multiple Commands Triggering

**Symptoms:** One key press triggers multiple commands

**Solutions:**
1. **Don't hold keys** - Brief press is enough
2. **Reduce audio gain** - Too loud can cause echo detection
3. **Add debouncing** in code:
```python
if detected and detected != self.last_dtmf:
    self.last_dtmf = detected
    time.sleep(0.3)  # Debounce delay
```

### Wrong Commands Triggering

**Symptoms:** Pressing `2` triggers `5`, etc.

**Solutions:**
1. **Check audio quality** - Distortion causes misdetection
2. **Verify DTMF tone frequencies** on radio
3. **Test with DTMF decoder** app to verify tones
4. **Adjust detection threshold** in dtmf.py

### DTMF Disabled Error

**Symptoms:** Nothing happens, no logs

**Solutions:**
1. **Check command-line flags:**
```bash
# Make sure you're NOT using:
python repeater.py --no-dtmf
```

2. **Verify DTMF thread is running:**
```python
# Check logs for:
"Starting ham repeater..."
# Should start DTMF listener thread
```

---

## 🎓 Learning Resources

**DTMF Basics:**
- [DTMF on Wikipedia](https://en.wikipedia.org/wiki/Dual-tone_multi-frequency_signaling)
- [DTMF Tone Generator](https://onlinetonegenerator.com/dtmf.html) - Test tones
- [DTMF Decoder Apps](https://play.google.com/store/search?q=dtmf%20decoder) - Verify your radio

**Related ChatRF Documentation:**
- [AI Mode Guide](AI-Mode) - Deep dive into command `*`
- [Configuration Guide](Configuration-Guide) - Customize DTMF behavior
- [Adding Features](Adding-Features) - Create custom commands

---

**Next Steps:**
- Explore **[AI Mode](AI-Mode)** in detail
- Configure **[Settings](Configuration-Guide)**
- Learn about **[Adding Features](Adding-Features)**

---

*Pro tip: Program longer DTMF commands into your radio's memory for quick access!*