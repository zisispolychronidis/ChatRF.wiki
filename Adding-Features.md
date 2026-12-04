# 🛠️ Adding Features

This guide will help you create custom modules for ChatRF. Modules allow you to add new features without modifying the core repeater code.

## 📚 Table of Contents

- [Getting Started](#-getting-started)
- [Module Types](#-module-types)
- [Creating a DTMF Module](#creating-a-dtmf-module)
- [DTMF Context Takeover](#-dtmf-context-takeover)
- [Creating a Periodic Module](#-creating-a-periodic-module)
- [Creating a Background Service Module](#%EF%B8%8F-creating-a-background-service-module)
- [Creating an Event Module](#-creating-an-event-module)
- [Best Practices](#-best-practices)
- [Example Modules](#example-modules)

---

## 🎯 Getting Started

### File Structure

All modules should be placed in the `modules/` directory:

```
modules/
├── __init__.py
├── base.py                  # Base classes (don't modify)
├── dtmf_weather.py          # Example DTMF module
├── dtmf_your_module.py      # Your custom module
└── periodic_announcement.py # Example periodic module
```

### 📃 Basic Template

Every module inherits from one of the base classes in `modules/base.py`:

```python
from modules.base import DTMFModule

class MyCustomModule(DTMFModule):
    # Module metadata
    name = "My Feature"
    version = "1.0.0"
    description = "What this module does"
    enabled = True
    
    # Module-specific configuration
    dtmf_command = '8'  # For DTMF modules
    
    def initialize(self):
        """Called when module loads"""
        pass
    
    def cleanup(self):
        """Called on shutdown"""
        pass
```

---

## Module Types

ChatRF supports four types of modules:

| Type | Use Case | Example |
|------|----------|---------|
| **DTMF Module** | Triggered by DTMF tones | Weather report, time announcement |
| **Periodic Module** | Runs on a schedule | Station ID, hourly announcement |
| **Background Service** | Runs continuously | Custom DTMF decoder, monitoring |
| **Event Module** | Responds to events | Log transmissions, statistics |

---

## Creating a DTMF Module

DTMF modules are triggered when specific DTMF tones are received (0-9, *, #).

### Template

```python
from modules.base import DTMFModule

class WeatherModule(DTMFModule):
    # Metadata
    name = "Weather Report"
    version = "1.0.0"
    description = "Current weather conditions"
    
    # DTMF Configuration
    dtmf_command = '2'           # DTMF key that triggers this
    requires_rate_limit = True   # Apply rate limiting
    
    def initialize(self):
        """
        Called once when the module is loaded.
        Use this for setup, validation, loading files, etc.
        """
        self.logger.info(f"Weather module initialized")
    
    def handle_command(self):
        """
        Called when DTMF command is received.
        Should be NON-BLOCKING - just set a flag here.
        """
        # Set flag to schedule execution
        flag_name = self.repeater.module_manager._create_flag_name(self.name)
        self.repeater.module_manager.set_flag(flag_name)
    
    def execute(self):
        """
        Called by main loop when flag is set.
        This is where you do the actual work (can block).
        """
        # Get weather data
        weather = self.get_weather()
        
        # Speak it
        self.repeater.speak_with_piper(f"The weather is {weather}")
    
    def get_weather(self):
        """Your custom helper methods"""
        return "sunny"
    
    def can_execute(self):
        """
        Optional: Add conditions for execution.
        Return False to block execution.
        """
        # Example: Don't run during AI mode
        if self.repeater.ai_mode_running:
            return False
        return True
    
    def cleanup(self):
        """Called on shutdown"""
        self.logger.info("Weather module shutting down")
```

### Key Points

- **`dtmf_command`**: Must be unique (0-9, *, #)
- **`handle_command()`**: Sets a flag, returns immediately
- **`execute()`**: Does the actual work after transmission ends
- **`can_execute()`**: Optional conditions to prevent execution

---

## 🎛️ DTMF Context Takeover

A DTMF module can temporarily **take exclusive ownership of DTMF input**, routing all subsequent tones directly to itself instead of the global command table. This enables multi-step interactions like digit-by-digit input, sub-menus, or confirmation prompts.

### How It Works

While a module holds context, **all tones**, including system commands like `*` and `#`, bypass normal routing and are delivered to the owner's `on_dtmf_context_input()` method. Normal routing resumes when the module calls `release_dtmf_context()`.

### API

```python
self.acquire_dtmf_context()   # Take exclusive ownership; returns True if successful
self.release_dtmf_context()   # Return to normal command routing
self.has_dtmf_context()       # True if this module currently owns DTMF input
```

Override `on_dtmf_context_input(digit)` to receive tones while context is held.

### Example: Digit-by-Digit Frequency Input

```python
from modules.base import DTMFModule

class FrequencyInputModule(DTMFModule):
    """
    Collects a frequency digit-by-digit when DTMF 9 is pressed.
    Press # to confirm, * to cancel.
    """
    name = "Frequency Input"
    version = "1.0.0"
    description = "Enter a repeater frequency"
    dtmf_command = '9'

    def handle_command(self):
        flag_name = self.repeater.module_manager._create_flag_name(self.name)
        self.repeater.module_manager.set_flag(flag_name)

    def execute(self):
        self._digits = []
        self.repeater.speak_with_piper("Enter frequency digits, then press pound")
        if not self.acquire_dtmf_context():
            self.repeater.speak_with_piper("System busy, try again")

    def on_dtmf_context_input(self, digit):
        if digit == '#':
            # Confirm - process and release
            freq = ''.join(self._digits)
            self.release_dtmf_context()
            self.repeater.speak_with_piper(f"Frequency set to {freq}")
        elif digit == '*':
            # Cancel
            self.release_dtmf_context()
            self.repeater.speak_with_piper("Cancelled")
        else:
            self._digits.append(digit)
            self.repeater.play_tone(800, 0.1)  # Acknowledge each digit
```

### ⚠️ Important Rules

- **Use wisely** - if your module doesn't require DTMF takeover, don't use it.
- **Always release context** - if your module raises an exception mid-interaction, context remains held. Use `try/finally` around risky code.
- **Only one owner at a time** - `acquire_dtmf_context()` returns `False` if another module already holds it. Handle this gracefully (e.g. speak an error).
- **`*` and `#` are captured too** - while you hold context, the user cannot open the menu or trigger AI mode. Keep interactions short and always provide a cancel path (conventionally `*`).
- **No rate limiting applies** - digits received during context are not counted against the command quota.
- **Wait for the user to stop talking** - try not to transmit on top of the user's transmission, otherwise the user won't hear it. See next tip for this:
- **`self.repeater.talking` is reliable in `on_dtmf_context_input()` but not in `execute()`**, so never spin-wait on `self.repeater.talking` inside `execute()`, it will hang. If you need to speak in `execute()`, just call `speak_with_piper()` directly or use the `on_transmission_end()` event; by the time `execute()` runs, silence is already guaranteed by the main loop.

---

## 🕒 Creating a Periodic Module

Periodic modules run automatically on a schedule (e.g., every 10 minutes).

### Template

```python
from modules.base import PeriodicModule

class HourlyAnnouncementModule(PeriodicModule):
    # Metadata
    name = "Hourly Announcement"
    version = "1.0.0"
    description = "Announces time every hour"
    
    # Periodic Configuration
    interval_seconds = 3600      # Run every hour
    run_immediately = False      # Don't run on startup
    wait_for_silence = True      # Wait for radio silence
    
    def execute(self):
        """
        This runs automatically every interval_seconds.
        """
        from datetime import datetime
        
        hour = datetime.now().hour
        self.repeater.speak_with_piper(f"The time is {hour} o'clock")
```

### Key Points

- **`interval_seconds`**: How often to run (in seconds)
- **`run_immediately`**: Run once on startup?
- **`wait_for_silence`**: Wait for no transmission before running?
- Runs in its own thread automatically

---

## 🛠️ Creating a Background Service Module

Background services run continuously in their own thread.

### Template

```python
from modules.base import BackgroundServiceModule
import time

class MonitoringModule(BackgroundServiceModule):
    # Metadata
    name = "Signal Monitor"
    version = "1.0.0"
    description = "Monitors signal strength"
    
    def run(self):
        """
        Main loop - runs continuously.
        Must check self._stop_event regularly to allow shutdown.
        """
        while not self._stop_event.is_set():
            # Do work
            signal_strength = self.measure_signal()
            self.logger.debug(f"Signal: {signal_strength}")
            
            # Sleep but check stop event
            self._stop_event.wait(1.0)  # Check every second
    
    def measure_signal(self):
        """Your custom logic"""
        return 100
```

### Key Points

- **`run()`**: Main loop, runs continuously
- Must check **`self._stop_event`** to allow clean shutdown
- Use **`self._stop_event.wait(seconds)`** instead of `time.sleep()`

---

## ✨ Creating an Event Module

Event modules respond to specific repeater events.

### Template

```python
from modules.base import EventModule

class TransmissionLoggerModule(EventModule):
    # Metadata
    name = "Transmission Logger"
    version = "1.0.0"
    description = "Logs all transmissions"
    
    def on_transmission_start(self):
        """Called when someone starts talking"""
        self.logger.info("Transmission started")
    
    def on_transmission_end(self):
        """Called when transmission ends"""
        self.logger.info("Transmission ended")
    
```

### Available Events

- `on_transmission_start()` - When someone starts talking
- `on_transmission_end()` - When transmission ends (before roger beep)
- `on_silence()` - When the repeater becomes completely silent

---

### Accessing Repeater Functions

Inside your module, you have access to:

```python
# Audio playback
self.repeater.play_audio("path/to/file.wav", max_duration=10)
self.repeater.play_tone(frequency=800, duration=0.2)

# Flags
self.repeater.talking
self.repeater.ai_mode_running

# Text-to-speech
self.repeater.speak_with_piper("Hello world")

# Speech-to-text
self.repeater.transcribe_audio_whisper("path/to/file.wav")

# Morse code
self.repeater.play_text_morse("SV2TMT")

# Configuration
self.config.CALLSIGN
self.config.RATE
self.config.WEATHER_API_KEY  # Any config value

# Logging
self.logger.info("Message")
self.logger.error("Error message")

# Audio Devices (rarely required)
from repeater import resolve_device_index

p = pyaudio.PyAudio()
device_index = resolve_device_index(p, "USB Audio", kind="input") # Accepts either name or index

# Lists of installed modules
self.repeater.module_manager.dtmf_modules
self.repeater.module_manager.periodic_modules
self.repeater.module_manager.service_modules
self.repeater.module_manager.event_modules

```

And many other functions and variables from `repeater.py`.

---

## 🌍Localization (Spoken Text)

ChatRF speaks the language set in `config/settings/config.ini`:

```ini
[General]
language = en        # el (default if missing), en, or any language added in locales/
```

For more information about localization, check out the [Languages Guide](https://github.com/zisispolychronidis/ChatRF/wiki/Languages).

### Making a module translatable

1. Put the module's strings under a key named after the module (snake_case). For a drop-in module that should not edit the core files, use **extra files**: `locales/en.mymodule.json` and `locales/el.mymodule.json`. Files named `<lang>.<name>.json` are merged on top of `<lang>.json` automatically. (Editing `en.json`/`el.json` directly also works.)

```json
{
  "mymodule": {
    "greeting": "Hello {name}",
    "wait": { "one": "Wait {count} minute.", "other": "Wait {count} minutes." },
    "error": "Sorry, something went wrong."
  }
}
```

2. Speak it with `self.t(key, **vars)`:

```python
self.repeater.speak_with_piper(self.t("mymodule.greeting", name="Zisis"))
self.repeater.speak_with_piper(self.t("mymodule.wait", count=minutes))   # plural: "one" when count == 1, else "other"
```

3. Always ship the English text. A key missing from the active language falls back to English per key; a key missing from English too returns the optional `default=` argument, or the key itself (which would be spoken on air, so don't rely on it). `self.t()` never raises.

### Rules for good locale text

- **Whole sentences per key.** Don't build sentences from fragments in Python; word order differs between languages. Put `{placeholders}` in the sentence and let translators move them.
- **Write what Piper should say**: "degrees Celsius", not "°C"; spell out symbols and abbreviations.
- **Lookup tables go in the file too** (band names, status words). Read them with `i18n.table("mymodule.names")` (returns a dict, merged with English) and use `.get(raw_value, raw_value)` so unknown values pass through.
- **Content from an external API is not translatable by you.** Pass the language to the API instead, e.g. `i18n.get_translator().openweather_language()`, and localize the sentence around it.
- **Cached spoken text must record its language** (see the built-in weather module), otherwise a language change replays stale text.
- **Language-specific data files**: `i18n.get_translator().localized_path("data/databases/facts.txt")` returns `facts.<lang>.txt` next to it if it exists, otherwise the original path.

### Helpers in `i18n.py`

```python
import i18n
tr = i18n.get_translator()

i18n.t("mymodule.greeting", name="X")      # same as self.t(), usable outside module classes
tr.spoken_clock(hour24, minute)            # "three fifteen" / "τρεις και 15"
tr.spoken_date(year, month, day)
tr.spoken_time_and_date(datetime.now())    # full "The time is ... Today is ..." announcement
tr.phoneticize("SV2TMT")                   # callsign spelled with the language's phonetic alphabet
tr.table("mymodule.names")                 # dict lookup tables
tr.language                                # active language code, e.g. "en"
tr.whisper_language()                      # language code for Whisper
```

---

## 🤖 AI Tools

AI Mode's LLM can call out to **AI Tools**, small, drag-and-drop Python files that let the model look up live information or trigger an action instead of only answering from what it already knows. They live in `modules/ai_tools/` and are auto-discovered on startup, the same way regular modules are auto-discovered from `modules/`.

**Important:** `aimode.py` runs as its own process and does **not** share `self.repeater` or `module_manager` with the main repeater process. An `AITool` only gets a reference to the `HamRadioAI` instance (`self.ai`), not the repeater. If a tool needs repeater-side data it needs to read shared state written to a file or over an internal API. Tools that only need local data don't need any of this and can just work. AI tools have access to `config/settings/aimode_config.ini`.

### Basic AI Tool

```python
from modules.ai_tools.base import AITool

class MyTool(AITool):
    name = "my_tool"                       # snake_case, sent to the LLM as the function name
    description = (
        "Clear, specific description of what this does and when to use it. "
        "This is the only thing the LLM sees to decide whether to call it, "
        "vague descriptions can cause a small model to call the wrong tool."
    )
    parameters = {
        "type": "object",
        "properties": {
            "example_arg": {
                "type": "string",
                "description": "What this argument means"
            }
        },
        "required": []                     # [] if example_arg is optional
    }
    enabled = True
    mutates_state = False                  # True if this tool acts/transmits/spends quota
    timeout_seconds = 8.0                  # hard cap, a hung tool must not hang AI mode

    def initialize(self):
        """Called once on load. Check dependencies here."""
        try:
            import requests
        except ImportError:
            self.logger.warning("requests not installed - disabling tool")
            self.enabled = False

    def execute(self, example_arg: str = "", **kwargs):
        """
        Called when the LLM decides to use this tool.
        Return a short, spoken-friendly string. This
        is fed straight back to the LLM and often gets
        read aloud over RF.
        """
        return f"Result for {example_arg}"

    def cleanup(self):
        """Called on shutdown."""
        pass
```

Save the file as `modules/ai_tools/yourname.py` and restart AI mode - the loader picks it up automatically and adds it to the schema list sent to Ollama.

### Reading Data from Another Module

Since AI tools run in a separate process from the repeater, a tool that needs another custom module's live state should read it from a small JSON file that module writes periodically, rather than calling into it directly:

```python
# In the source module, write state periodically:
import json

def _write_shared_state(self):
    with open("shared_state/satellite.json", "w") as f:
        json.dump({
            "name": self.current_satellite,
            "status": "overhead" if self.is_overhead else "upcoming",
            "elevation_deg": self.elevation,
            "next_aos_minutes": self.minutes_to_aos,
        }, f)
```

```python
# In the AI tool, read it back:
from modules.ai_tools.base import AITool
import json

class SatelliteLookupTool(AITool):
    name = "satellite_lookup"
    description = "Look up which satellite is currently overhead or its next pass."
    parameters = {"type": "object", "properties": {}}
    timeout_seconds = 5.0

    def execute(self, **kwargs):
        try:
            with open("shared_state/satellite.json") as f:
                data = json.load(f)
        except (FileNotFoundError, json.JSONDecodeError):
            return "No satellite data is available right now."

        if data["status"] == "overhead":
            return f"{data['name']} is overhead at {data['elevation_deg']} degrees elevation."
        return f"{data['name']}'s next pass begins in about {data['next_aos_minutes']} minutes."
```

Keep the write interval short enough that the data doesn't feel stale, and always handle a missing/partial file gracefully.

---

## 😃 Best Practices

### 1. **Non-Blocking Operations**

For DTMF modules, `handle_command()` must return quickly:

✅ **Good:**
```python
def handle_command(self):
    flag_name = self.repeater.module_manager._create_flag_name(self.name)
    self.repeater.module_manager.set_flag(flag_name)
```

❌ **Bad:**
```python
def handle_command(self):
    # This blocks the DTMF listener!
    time.sleep(10)
    self.repeater.speak_with_piper("Hello")
```

### 2. **Error Handling**

Always wrap your code in try/except:

```python
def execute(self):
    try:
        # Your code
        result = self.do_something()
        self.repeater.speak_with_piper(result)
    except Exception as e:
        self.logger.error(f"Error in module: {e}")
        # Optionally notify user
        self.repeater.speak_with_piper("An error occurred")
```

### 3. **Configuration**

Add custom config to `config.ini`:

```ini
[YourModule]
api_key = your_key_here
timeout = 30
```

Access in your module:

```python
def initialize(self):
    self.api_key = self.config.config.get('YourModule', 'api_key', fallback='')
    if not self.api_key:
        self.logger.warning("No API key configured!")
```

### 4. **Resource Cleanup**

Always clean up resources:

```python
def initialize(self):
    self.file_handle = open("data.txt", "w")

def cleanup(self):
    if self.file_handle:
        self.file_handle.close()
```

### For AI Tools:

1. **Terse, specific descriptions** - the LLM only sees `name`, `description`, and `parameters`, a vague description gets the wrong tool called (or none at all).
2. **Keep the toolset small** - the more tools you expose, the more chances a small local model has to guess wrong. Only load what's actually useful.
3. **Read-only by default** - set `mutates_state = True` only for tools that actually act (transmit, change config, spend an API quota), so it's obvious from the logs which tools can do more than inform.
4. **Never trust execute() to return fast** - `timeout_seconds` is enforced by the loader, but keep it tight anyway, a slow tool is dead air on a live channel.
5. **Fail gracefully** - return a short spoken sentence on error ("I can't reach the satellite tracker right now") rather than raising; a raised exception still gets caught, but a clean string result gives the LLM something better to build a sentence around.
6. **Return spoken-friendly text** - no markdown, numbers spelled out where natural, short.

---

## Example Modules

### Simple DTMF Command

```python
from modules.base import DTMFModule

class PingModule(DTMFModule):
    name = "Ping"
    version = "1.0.0"
    description = "Responds with pong"
    dtmf_command = '9'
    
    def handle_command(self):
        flag_name = self.repeater.module_manager._create_flag_name(self.name)
        self.repeater.module_manager.set_flag(flag_name)
    
    def execute(self):
        self.repeater.speak_with_piper("Pong!")
```

### DTMF with API Call

```python
from modules.base import DTMFModule
import requests

class JokeModule(DTMFModule):
    name = "Random Joke"
    version = "1.0.0"
    description = "Tells a random joke"
    dtmf_command = '8'
    
    def handle_command(self):
        flag_name = self.repeater.module_manager._create_flag_name(self.name)
        self.repeater.module_manager.set_flag(flag_name)
    
    def execute(self):
        try:
            response = requests.get("https://official-joke-api.appspot.com/random_joke", timeout=5)
            joke = response.json()
            text = f"{joke['setup']} ... {joke['punchline']}"
            self.repeater.speak_with_piper(text)
        except Exception as e:
            self.logger.error(f"Failed to get joke: {e}")
            self.repeater.speak_with_piper("Sorry, couldn't get a joke right now")
```

### Periodic Announcement

```python
from modules.base import PeriodicModule
from datetime import datetime

class NewsModule(PeriodicModule):
    name = "News Update"
    version = "1.0.0"
    description = "Hourly news headlines"
    interval_seconds = 3600  # Every hour
    wait_for_silence = True
    
    def execute(self):
        hour = datetime.now().hour
        
        # Only announce during certain hours
        if 8 <= hour <= 22:  # 8 AM to 10 PM
            headlines = self.fetch_news()
            self.repeater.speak_with_piper(f"News headlines: {headlines}")
    
    def fetch_news(self):
        # Your news fetching logic
        return "All quiet on the western front"
```

---

## 🆘 Troubleshooting

### Module Not Loading

Check the log file for errors:
```bash
tail -f logs/repeater.log | grep "Module"
```

Common issues:
- **Syntax errors** in your module file
- **Missing imports** (install required packages)
- **`dtmf_command` conflict** with another module
- **Module disabled** in config via `DISABLED_DTMF_COMMANDS`

### Module Loaded But Not Working

- Check if `handle_command()` and `execute()` are both implemented
- Verify `dtmf_command` is set correctly
- Check `can_execute()` - might be blocking execution
- Look for errors in `logs/repeater_errors.log`

### DTMF Command Not Recognized

- Make sure command isn't in `DISABLED_DTMF_COMMANDS` in config
- Check for conflicts with hardcoded commands (0-3, 7, *, #)
- Verify DTMF detection is working (check logs)

---

## Advanced Topics

### Adding Custom Config Section

1. Edit `config/settings/config.ini`:
```ini
[MyModule]
api_key = abc123
endpoint = https://api.example.com
cache_duration = 300
```

2. Access in your module:
```python
def initialize(self):
    self.api_key = self.config.config.get('MyModule', 'api_key')
    self.endpoint = self.config.config.get('MyModule', 'endpoint')
    self.cache_duration = self.config.config.getint('MyModule', 'cache_duration')
```

### Using External Dependencies

If your module needs extra packages:

1. Document them in your module:
```python
"""
Weather Module

Dependencies:
    pip install requests pyowm
"""
```

2. Check if installed:
```python
def initialize(self):
    try:
        import pyowm
        self.owm = pyowm.OWM(self.api_key)
    except ImportError:
        self.logger.error("pyowm not installed! Run: pip install pyowm")
        self.enabled = False
```

### Sharing Data Between Modules

Modules can access data shared by other modules or even the core repeater script. Use the repeater instance:

```python
# Module A - stores data
def execute(self):
    self.repeater.shared_data = {"value": 123}

# Module B - reads data
def execute(self):
    if hasattr(self.repeater, 'shared_data'):
        value = self.repeater.shared_data.get("value")
```

A built-in attribute is `last_dtmf`, which contains the last received DTMF command, and `audio_buffer` which shares raw PCM audio chunks while the user is talking.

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

## 🤝 Contributing

Want to share your module with the community?

1. Test thoroughly
2. Add clear documentation
3. Include a README with dependencies
4. Upload to GitHub
5. Feel free to share it in ChatRF Discussions!

---

**Ready to extend ChatRF?** Start with a simple feature and work your way up. The community is excited to see what you build!

*Questions? Ask in [GitHub Discussions](../../discussions) - we're here to help!*

Happy coding! 73 🎙️📡