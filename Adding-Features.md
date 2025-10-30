# Adding Custom Features

ChatRF is designed to be extensible. This guide shows you how to add your own DTMF commands, create custom modules, integrate external services, and customize the repeater to fit your unique needs.

## 🎯 What You Can Customize

- ✅ Add new DTMF commands (`8`, `9`, or multi-key sequences)
- ✅ Create custom information services
- ✅ Integrate with external hardware (GPIO, sensors, etc.)
- ✅ Add new audio features and effects
- ✅ Build custom AI commands
- ✅ Track statistics and logging
- ✅ Interface with other ham radio software

## 📋 Prerequisites

Before customizing ChatRF:
- Basic Python knowledge
- Understanding of ChatRF architecture
- Familiarity with the existing codebase
- Text editor or IDE
- Git for version control (recommended)

---

## 🏗️ Understanding ChatRF Architecture

### How Features Work

ChatRF uses a **flag-based system** where:

1. **DTMF listener thread** detects commands and sets flags
2. **Main repeater loop** checks flags after silence
3. **Feature executes** (plays audio, fetches data, etc.)
4. **Flag is reset** to prevent repeat execution

```
DTMF Pressed → Set Flag → Wait for Silence → Execute Feature → Reset Flag
```

### Key Components

```
repeater.py          # Main repeater logic, DTMF handler, features
aimode.py           # AI Mode subprocess
dtmf.py             # DTMF tone detection
ptt_audio_monitor.py # PTT control (Raspberry Pi)
config/settings/    # Configuration files
audio/system/       # System audio files
```

---

## 🔧 Adding a Simple DTMF Command

Let's add a **station uptime** feature on DTMF `8`.

### Step 1: Add the Flag

In `repeater.py`, find the `__init__` method and add your flag:

```python
def __init__(self, args=None):
    # ... existing code ...
    self.play_meme = False
    self.play_fact = False
    self.play_uptime = False  # ← Add this
```

### Step 2: Detect DTMF Command

In the `dtmf_listener()` method, add your command handler:

```python
def dtmf_listener(self):
    while True:
        try:
            detected = detect_dtmf()
            if detected:
                # ... existing commands ...
                
                elif detected == '8':
                    if not self.play_uptime:
                        self.play_uptime = True
                        logger.info("Uptime playback scheduled")
```

### Step 3: Implement the Feature

In the `run_repeater()` method, find where other features are handled (after silence detection) and add:

```python
# After the "if silent_time >= self.config.SILENCE_TIME:" block
# and inside the feature execution section:

# Station uptime
if self.play_uptime:
    try:
        import time
        uptime_seconds = time.time() - self.start_time
        hours = int(uptime_seconds // 3600)
        minutes = int((uptime_seconds % 3600) // 60)
        
        uptime_text = f"Ο σταθμός λειτουργεί για {hours} ώρες και {minutes} λεπτά."
        logger.info(f"Speaking uptime: {uptime_text}")
        self.speak_with_piper(uptime_text)
    except Exception as e:
        logger.error(f"Error during uptime playback: {e}")
    finally:
        self.play_uptime = False
```

### Step 4: Track Start Time

In `__init__`, add:

```python
def __init__(self, args=None):
    # ... at the end of __init__ ...
    import time
    self.start_time = time.time()
```

### Step 5: Update Menu

Record a new menu message that includes:
```
"...πατήστε οκτώ για χρόνο λειτουργίας..."
```

### Done!

Now pressing `8` will announce station uptime in Greek!

---

## 🎨 Adding Custom Audio Responses

### Example: Custom Greeting

Let's add a "hello" command on DTMF `9`.

**Step 1:** Record your greeting:
```bash
# Record or generate with Piper
audio/system/hello.wav
```

**Step 2:** Add to config.ini:
```ini
[Paths]
hello_file = audio/system/hello.wav
```

**Step 3:** Load in RepeaterConfig class:
```python
# In config.ini [Paths] section handler
self.HELLO_FILE = self.config.get('Paths', 'hello_file', 
                                   fallback='audio/system/hello.wav')
```

**Step 4:** Add flag and DTMF handler (same as above)

**Step 5:** Play the audio:
```python
if self.play_hello:
    try:
        self.play_audio(self.config.HELLO_FILE)
    except Exception as e:
        logger.error(f"Error playing hello: {e}")
    finally:
        self.play_hello = False
```

---

## 🔊 Adding Confirmation Beeps

Add audio feedback when commands are received.

### In `dtmf_listener()`:

```python
elif detected == '2':
    # Play quick confirmation beep
    threading.Thread(
        target=self.play_tone, 
        args=(1000, 0.1, 0.5),  # 1000Hz, 0.1s, 50% volume
        daemon=True
    ).start()
    
    if not self.play_weather:
        self.play_weather = True
        logger.info("Weather playback scheduled")
```

**Note:** Use threading to prevent blocking DTMF detection.

---

## 🌐 Integrating External APIs

### Example: Random Quote

Let's fetch a random quote from an API.

```python
# Add to feature execution section
if self.play_quote:
    try:
        import requests
        
        # Example API (use any quote API)
        response = requests.get(
            "https://api.quotable.io/random",
            timeout=5
        )
        
        if response.status_code == 200:
            data = response.json()
            quote = data['content']
            author = data['author']
            
            # Translate to Greek or use English
            quote_text = f"Quote: {quote}. By {author}."
            self.speak_with_piper(quote_text)
        else:
            logger.warning("Quote API returned error")
            self.speak_with_piper("Δεν μπόρεσα να φέρω απόσπασμα.")
            
    except Exception as e:
        logger.error(f"Error fetching quote: {e}")
    finally:
        self.play_quote = False
```

### Best Practices for APIs

✅ **Do:**
- Use timeouts (5-10 seconds)
- Handle errors gracefully
- Cache results when possible
- Respect rate limits
- Use free/public APIs

❌ **Don't:**
- Block for too long (ties up repeater)
- Make API calls in DTMF listener thread
- Ignore error handling
- Exceed API quotas

---

## 🔌 Hardware Integration

### Example: Temperature Sensor (Raspberry Pi)

Read a DS18B20 temperature sensor.

```python
# Feature execution
if self.read_temperature:
    try:
        # Read from sensor
        temp_file = '/sys/bus/w1/devices/28-xxxxxxxxxxxx/w1_slave'
        
        with open(temp_file, 'r') as f:
            lines = f.readlines()
            
        # Parse temperature
        if 'YES' in lines[0]:
            temp_str = lines[1].split('t=')[1]
            temp_c = float(temp_str) / 1000.0
            
            temp_text = f"Η θερμοκρασία είναι {temp_c:.1f} βαθμούς Κελσίου."
            self.speak_with_piper(temp_text)
        else:
            self.speak_with_piper("Σφάλμα ανάγνωσης αισθητήρα.")
            
    except Exception as e:
        logger.error(f"Temperature sensor error: {e}")
    finally:
        self.read_temperature = False
```

### GPIO Control Example

Control external devices (lights, relays, etc.):

```python
# Raspberry Pi only
if self.toggle_light:
    try:
        import RPi.GPIO as GPIO
        
        LIGHT_PIN = 17
        GPIO.setmode(GPIO.BCM)
        GPIO.setup(LIGHT_PIN, GPIO.OUT)
        
        # Toggle
        current = GPIO.input(LIGHT_PIN)
        GPIO.output(LIGHT_PIN, not current)
        
        status = "ανοιχτό" if not current else "κλειστό"
        self.speak_with_piper(f"Φως {status}.")
        
    except Exception as e:
        logger.error(f"GPIO error: {e}")
    finally:
        self.toggle_light = False
```

**Safety:** Always add proper error handling for hardware interactions!

---

## 🤖 Custom AI Commands

Add special commands that the AI recognizes.

### In `aimode.py`, `handle_special_commands()`:

```python
def handle_special_commands(self, text):
    text_lower = text.lower().strip()
    
    # Existing commands (clear context, etc.)
    # ...
    
    # System status command
    if "κατάσταση συστήματος" in text_lower or "system status" in text_lower:
        import psutil
        
        cpu = psutil.cpu_percent(interval=1)
        ram = psutil.virtual_memory().percent
        disk = psutil.disk_usage('/').percent
        
        return (f"Χρήση επεξεργαστή: {cpu}%, "
                f"μνήμη: {ram}%, "
                f"δίσκος: {disk}%.")
    
    return None  # No special command matched
```

---

## 📝 Creating Custom Modules

For complex features, create separate modules.

### Example: `modules/aprs.py`

```python
"""
APRS Integration Module
Fetches APRS data for a callsign
"""

import requests
import logging

logger = logging.getLogger(__name__)

def get_aprs_position(callsign):
    """
    Fetch last known position for a callsign
    Returns: (lat, lon, timestamp) or None
    """
    try:
        url = f"https://api.aprs.fi/api/get?name={callsign}&what=loc&apikey=YOUR_KEY&format=json"
        response = requests.get(url, timeout=5)
        
        if response.status_code == 200:
            data = response.json()
            if data.get('entries'):
                entry = data['entries'][0]
                return (entry['lat'], entry['lng'], entry['time'])
        return None
    except Exception as e:
        logger.error(f"APRS API error: {e}")
        return None
```

### Use in `repeater.py`:

```python
# At top of file
from modules.aprs import get_aprs_position

# In feature execution
if self.track_aprs:
    try:
        callsign = "N0CALL"  # Get from user input or config
        position = get_aprs_position(callsign)
        
        if position:
            lat, lon, timestamp = position
            text = f"Το διακριτικό {callsign} βρέθηκε στις συντεταγμένες {lat}, {lon}."
        else:
            text = f"Δεν βρέθηκε θέση για το {callsign}."
            
        self.speak_with_piper(text)
    except Exception as e:
        logger.error(f"APRS tracking error: {e}")
    finally:
        self.track_aprs = False
```

---

## 🧪 Testing Your Features

### Step 1: Run in Test Mode

```bash
# Run without audio repeat for safe testing
python repeater.py --no-audio-repeat --no-ptt
```

### Step 2: Add Debug Logging

```python
# In your feature code
logger.debug(f"Feature flag set: {self.play_custom}")
logger.debug(f"Executing custom feature...")
logger.debug(f"Feature completed successfully")
```

### Step 3: Test Error Handling

```python
# Deliberately cause errors to test exception handling
if self.test_feature:
    try:
        # Your feature code
        logger.info("Feature executed")
    except Exception as e:
        logger.error(f"Feature error: {e}", exc_info=True)
        # Play error message to user
        self.speak_with_piper("Σφάλμα στη λειτουργία.")
    finally:
        self.test_feature = False
```

### Step 4: Monitor Logs

```bash
# Watch logs in real-time
tail -f /path/to/logfile

# Or if running as systemd service
sudo journalctl -u chatrf -f
```

---

## 📚 Feature Ideas (Community Challenge!)

Here are some ideas to inspire you:

### Information Services
- 📻 DX Cluster integration
- 🛰️ Real-time ISS position
- 📡 Local repeater directory
- 🌍 Maidenhead grid calculator
- 📊 Contest calendar

### Station Utilities  
- 🔋 Battery voltage monitor
- 🌡️ Temperature/humidity sensors
- 📶 Signal strength meter
- ⚡ Power consumption tracker
- 🔧 Equipment status checks

### Social Features
- 📝 Leave voice messages for operators
- 📻 QSO log announcements
- 🎂 Birthday announcements for club members
- 📅 Net schedule reminders

### Fun Additions
- 🎲 Random callsign generator
- 🧮 Radio calculations (dipole length, etc.)
- 🎯 Radio trivia game
- 🏆 Most active user leaderboard

---

## ✅ Feature Checklist

Before deploying a new feature:

- [ ] Feature flag initialized in `__init__`
- [ ] DTMF command added to `dtmf_listener()`
- [ ] Feature handler in `run_repeater()` after silence detection
- [ ] Error handling with try/except/finally
- [ ] Flag reset in finally block
- [ ] Logging added (info and error levels)
- [ ] Tested in isolation
- [ ] Menu audio updated (if needed)
- [ ] Configuration added to config.ini (if needed)

---

## 🎯 Best Practices

### Code Organization

✅ **Do:**
- Keep features self-contained
- Use descriptive flag names (`play_uptime` not `flag8`)
- Add comments explaining complex logic
- Follow existing code patterns
- Create modules for complex features

❌ **Don't:**
- Modify core repeater logic unnecessarily
- Add features directly to DTMF listener thread
- Forget error handling
- Leave debug print statements

### Performance

✅ **Do:**
- Keep feature execution fast (<5 seconds)
- Use threading for long operations
- Cache API responses
- Profile CPU/RAM usage

❌ **Don't:**
- Block repeater for extended periods
- Make synchronous API calls without timeouts
- Load large files repeatedly
- Ignore memory leaks

### User Experience

✅ **Do:**
- Provide audio feedback
- Handle errors gracefully
- Keep responses concise
- Test with real radios
- Document new DTMF commands

❌ **Don't:**
- Play excessively long audio
- Leave users guessing (silence = error?)
- Assume features always work
- Forget to update the menu

---

## 🆘 Troubleshooting Custom Features

### Feature Doesn't Execute

**Check:**
1. Is flag initialized in `__init__`?
2. Is DTMF command setting the flag?
3. Is feature code in the right place (after silence)?
4. Are there any Python syntax errors?
5. Check logs for exceptions

### Feature Executes Multiple Times

**Solution:**
```python
# Ensure flag is reset in finally block
if self.my_feature:
    try:
        # Feature code
        pass
    except Exception as e:
        logger.error(f"Error: {e}")
    finally:
        self.my_feature = False  # ← Must be here!
```

### Feature Breaks Repeater

**Debug steps:**
1. Comment out feature code
2. Restart repeater
3. Add logging to feature
4. Test in isolation
5. Check for blocking operations

---

## 🎓 Learning Resources

### Python Libraries
- **Requests** - API calls: [docs.python-requests.org](https://docs.python-requests.org/)
- **PyAudio** - Audio I/O: [people.csail.mit.edu/hubert/pyaudio/](https://people.csail.mit.edu/hubert/pyaudio/)
- **NumPy** - Audio processing: [numpy.org](https://numpy.org/)

### Ham Radio APIs
- **APRS.fi** - APRS tracking
- **QRZ.com** - Callsign lookups (requires subscription)
- **HamQSL** - Solar/propagation data (free)
- **Celestrak** - Satellite TLEs (free)

### Related Documentation
- **[Configuration Guide](Configuration-Guide)** - Understand settings
- **[DTMF Commands](DTMF-Commands)** - Existing features
- **[AI Mode](AI-Mode)** - Extend AI functionality

---

## 🤝 Contributing Your Features

Created something awesome? Share it!

1. **Fork the repository**
2. **Create a feature branch:** `git checkout -b feature/my-awesome-feature`
3. **Commit your changes:** `git commit -am 'Add awesome feature'`
4. **Push to branch:** `git push origin feature/my-awesome-feature`
5. **Open a Pull Request** with:
   - Description of the feature
   - DTMF command(s) used
   - Dependencies added (if any)
   - Testing notes

---

**Ready to extend ChatRF?** Start with a simple feature and work your way up. The community is excited to see what you build!

*Questions? Ask in [GitHub Discussions](https://github.com/zisispolychronidis/ChatRF/discussions) - I'm here to help!*