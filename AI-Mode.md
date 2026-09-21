# AI Mode Guide

AI Mode is ChatRF's conversational AI feature that allows operators to have natural language conversations with the repeater. It uses speech recognition, large language models, and text-to-speech to create an interactive experience.

## 🎯 What is AI Mode?

AI Mode transforms your repeater into an intelligent assistant that can:
- Answer questions about ham radio, technology, and general topics
- Remember conversation context across multiple exchanges
- Respond naturally in Greek or English
- Provide information services on demand

Think of it as having a knowledgeable ham radio operator available 24/7 to answer questions and provide assistance.

---

## 🚀 How to Use AI Mode

### Activating AI Mode

1. **Press `*` on your DTMF keypad**
2. You'll hear: "AI Mode activated" (or your custom message)
3. A **loading loop** plays while the AI initializes
4. When you hear a **"ding" sound**, the AI is ready and listening

### Having a Conversation

1. **Speak clearly** into your microphone
2. The AI will transcribe your speech using Whisper
3. A **thinking melody** plays while processing (optional)
4. The AI responds using Piper TTS in Greek
5. After the response, the AI continues listening for your next input

### Ending AI Mode

- **Press `*` again** to cancel and exit AI Mode
- **Or wait for timeout** (default: 60 seconds of no input)
- You'll hear a timeout notification

### Example Conversation

```
User: *presses DTMF *

Repeater: "Λειτουργία τεχνητής νοημοσύνης ενεργοποιήθηκε"
          [Loading loop...]
          [Ding!]

User: "Τι είναι το QRP;"
      (What is QRP?)

Repeater: [Thinking melody...]
          "Το QRP είναι η πρακτική χρήσης χαμηλής ισχύος στις 
           ραδιοερασιτεχνικές επικοινωνίες, συνήθως κάτω από 
           5 watt..."

User: "Πώς μπορώ να βελτιώσω την κεραία μου;"
      (How can I improve my antenna?)

Repeater: [Thinking melody...]
          "Υπάρχουν διάφοροι τρόποι να βελτιώσετε την κεραία σας..."

User: *presses DTMF *

Repeater: [Timeout sound]
          "Λειτουργία AI απενεργοποιημένη."
```

---

## 🧠 How AI Mode Works

### Architecture Overview

```
User Speech → Whisper (STT) → Ollama (LLM) → Piper (TTS) → Audio Output
                                    ↓
                          Conversation Context
                        (Stored between sessions)
```

### Components

1. **Speech Recognition (Whisper)**
   - Converts your voice to text
   - Supports Greek and English
   - Runs locally on your system
   - Model size affects accuracy vs. speed

2. **Language Model (Ollama)**
   - Processes your question
   - Generates intelligent responses
   - Runs completely locally (no internet required for inference)
   - Supports various models (Gemma, Llama, Mistral, etc.)

3. **Text-to-Speech (Piper)**
   - Converts AI responses to natural speech
   - Neural voice synthesis
   - Greek voice by default (el_GR-joy-medium)
   - Other languages available

4. **Conversation Context**
   - Remembers previous exchanges
   - Stored in `data/context/conversation_context.json`
   - Survives system restarts
   - Automatically expires after inactivity

---

## ⚙️ Configuration

### AI Mode Settings (`config/settings/aimode_config.ini`)

```ini
[Audio]
channels = 1
rate = 44100
chunk = 1024
threshold = 500               # Microphone sensitivity

[AI]
whisper_model_size = small    # tiny/base/small/medium/large
ollama_model = gemma3         # Which LLM to use
temperature = 0.2             # Response creativity (0.0-1.0)

[Timing]
default_timeout = 60              # Max recording time (seconds)
silence_limit_seconds = 2         # Silence before ending input

[Context]
max_context_messages = 20         # Conversation history length
context_timeout_minutes = 30      # Clear context after inactivity

[ThinkingSound]
enabled = true                    # Play melody while processing
volume = 0.6                      # Thinking sound volume (0.0-1.0)

[Piper]
model_path = models/el_GR-joy-medium.onnx
temp_audio = audio/temp/piper_ai_temp.wav
```

See (AI Mode Configuration)[https://github.com/zisispolychronidis/ChatRF/wiki/Configuration-Guide#-ai-mode-configuration-aimode_configini] for updated info.

### Whisper Model Selection

Choose based on your hardware capabilities:

| Model | Size | Speed | Accuracy | Best For |
|-------|------|-------|----------|----------|
| `tiny` | 75MB | ⚡⚡⚡ | ⭐⭐ | Testing, RPi Zero |
| `base` | 150MB | ⚡⚡ | ⭐⭐⭐ | Basic use |
| `small` | 500MB | ⚡ | ⭐⭐⭐⭐ | **Recommended** |
| `medium` | 1.5GB | 🐌 | ⭐⭐⭐⭐⭐ | High accuracy |
| `large` | 3GB | 🐌🐌 | ⭐⭐⭐⭐⭐ | Best quality |

### Ollama Model Selection

Choose a model based on your RAM. You can find a list of all available models [here](https://ollama.com/search).

**Install models:**
```bash
ollama pull gemma3
```

💡 Ollama now has **cloud models** you can use that run on their servers, giving you access to high-quality models with almost no RAM!

**To use cloud models, run:**
```bash
ollama login
```

And then use a cloud model in `aimode_config.ini`, like `gpt-oss:120b-cloud`.

### Temperature Setting

Controls response randomness and creativity:

```ini
temperature = 0.2    # Very focused, factual (recommended for technical info)
temperature = 0.5    # Balanced
temperature = 0.7    # More creative and varied
temperature = 1.0    # Very creative, less predictable
```

**For ham radio use, keep it low (0.2-0.4)** for more accurate technical information.

---

## 🎨 Customizing AI Personality

### System Prompt

The system prompt defines the AI's personality and role. Edit `config/prompts/system_prompt.txt`:

**Default (Greek ham radio assistant):**
```text
Είσαι ένας AI βοηθός ενσωματωμένος σε έναν ραδιοερασιτεχνικό σταθμό (ham radio) 
που βρίσκεται στις Σέρρες, Ελλάδα. Ο κύριος ρόλος σου είναι να βοηθάς τους 
ραδιοερασιτέχνες απαντώντας σε ερωτήσεις σχετικά με το ραδιοερασιτεχνισμό, 
την τεχνολογία, και γενικά θέματα. Κράτα τις απαντήσεις σου σύντομες και φιλικές.
```

**Examples of custom prompts:**

**Educational Assistant:**
```text
You are an educational AI assistant for a ham radio club. Your goal is to teach 
newcomers about amateur radio. Explain concepts clearly, use analogies, and 
encourage learning. Always relate topics back to practical ham radio applications.
```

**Elmer (Mentor) Personality:**
```text
You are a friendly and experienced ham radio operator (an "Elmer") helping newer 
operators. Share practical tips, personal experiences, and encourage experimentation. 
Use ham radio jargon but explain it when asked. Be encouraging and patient.
```

**Technical Expert:**
```text
You are a technical expert in RF engineering and amateur radio. Provide detailed, 
accurate technical information. Use precise terminology. When discussing regulations, 
remind users to verify with local authorities.
```

**Contest Mode:**
```text
You are a contest-focused ham radio assistant. Help operators with band conditions, 
propagation, contest rules, and logging tips. Keep responses brief and to-the-point 
since time is valuable during contests.
```

### Tips for Good Prompts

✅ **Do:**
- Define the AI's role clearly
- Specify response length preferences
- Include your station location/context
- Mention specific topics to focus on
- Set the tone (formal, casual, technical, etc.)

❌ **Don't:**
- Make prompts too long (keep under 500 words)
- Include contradictory instructions
- Expect perfect adherence to every detail
- Forget that responses cost processing time

---

## 💬 Conversation Context

### How Context Works

AI Mode maintains conversation history to provide coherent multi-turn conversations:

```python
Context Structure:
{
  "messages": [
    {"role": "user", "content": "Τι είναι το APRS;", "timestamp": "..."},
    {"role": "assistant", "content": "Το APRS είναι...", "timestamp": "..."},
    {"role": "user", "content": "Πώς λειτουργεί;", "timestamp": "..."},
    {"role": "assistant", "content": "Λειτουργεί με...", "timestamp": "..."}
  ],
  "last_activity": "2025-10-29T14:30:00"
}
```

### Context Features

- **Persistent Storage** - Survives repeater restarts
- **Automatic Trimming** - Keeps only recent messages (default: 20)
- **Timeout Expiration** - Clears after inactivity (default: 30 minutes)
- **Manual Control** - Clear with voice commands

### Managing Context

#### Check Context Status

Say: *"πόσα μηνύματα"* or *"τι θυμάσαι"* (What do you remember?)

The AI will respond with conversation statistics:
```
"Έχουμε ανταλλάξει 5 μηνύματα από εσένα και 5 απαντήσεις από εμένα 
σε αυτή τη συζήτηση."
```

#### Clear Context

Say: *"σβήσε το ιστορικό"* or *"clear context"* or *"ξεκίνα από την αρχή"*

The AI will confirm:
```
"Το ιστορικό της συζήτησης έχει σβηστεί. Μπορούμε να ξεκινήσουμε 
μία νέα συζήτηση."
```

**When to clear context:**
- Starting a completely new topic
- AI seems confused by old context
- Privacy concerns (removes stored conversation)
- Testing different personalities

### Context Configuration

```ini
[Context]
max_context_messages = 20         # How many exchanges to remember
context_timeout_minutes = 30      # Auto-clear after inactivity
```

**Tuning recommendations:**
- **More context (40+ messages):** Better continuity, slower responses, more RAM
- **Less context (10-15 messages):** Faster, lower RAM, may lose thread
- **Longer timeout (60+ minutes):** Good for slow-paced conversations
- **Shorter timeout (15 minutes):** Ensures fresh starts, better privacy

---

## 🎵 Thinking Sound

The thinking melody provides feedback that the AI is processing your request.

### Configuration

```ini
[ThinkingSound]
enabled = true        # Set to false to disable
volume = 0.6         # 0.0 (silent) to 1.0 (full volume)
```

### How It Works

- Plays a gentle arpeggio pattern in A minor
- Loops continuously during transcription and AI inference
- Automatically stops when TTS begins
- Based on the "thinking" sound design pattern

### Customizing the Melody

The thinking sound is generated in `aimode.py` → `TypingSound` class:

```python
def _generate_melody(self, sample_rate=44100):
    # Customize these notes (frequencies in Hz)
    melody_notes = [
        440.00,  # A4
        523.25,  # C5
        659.25,  # E5
        523.25,  # C5
        440.00,  # A4
        329.63,  # E4
        440.00,  # A4
        523.25,  # C5
    ]
    # Adjust note_duration for faster/slower melody
    note_duration = 0.18
```

**Ideas for custom melodies:**
- Ascending/descending scales
- Rhythmic patterns
- Silent (all zeros) if you prefer no sound

---

## 🤖 AI Tools

AI Mode's LLM can call out to AI Tools, small, drag-and-drop Python files that let the model go beyond its own knowledge and pull in live information or trigger an action, instead of only answering from what it already knows.

### How they get called

1. On startup, `AIToolManager` scans `modules/ai_tools/` and loads every `AITool` it finds.
2. Each tool describes itself with a `name`, a `description`, and a `parameters` schema.
3. When AI Mode talks to Ollama, that list of tool descriptions is sent along with the conversation.
4. The LLM reads the descriptions and decides on its own whether answering the user requires calling a tool.
5. If it decides to call one, ChatRF runs that tool's `execute()` (with a timeout, so it doesn't hang) and feeds the result back to the LLM as text.
6. The LLM then uses that result to form its actual spoken reply.

The LLM never sees the tool's code, only what it's told the tool does and when to use it.

AI Tools only work with models that support tool use. By default, there are no custom tools installed, but feel free to [make your own](https://github.com/zisispolychronidis/ChatRF/wiki/Adding-Features#-ai-tools) or download ones made by the community! I would love to see your ideas!

## 🔧 Troubleshooting AI Mode

### AI Mode Never Becomes Ready

**Symptoms:** Loading loop plays forever, never hear "ding"

**Solutions:**
1. Check Ollama is running:
   ```bash
   ollama list
   # Should show your model
   ```

2. Test Ollama manually:
   ```bash
   ollama run gemma2:2b "Hello"
   ```

3. Check Python can import faster-whisper:
   ```bash
   python -c "from faster_whisper import WhisperModel; print('OK')"
   ```

4. Verify Piper voice model exists:
   ```bash
   ls -lh models/el_GR-rapunzelina-low.onnx
   ```

5. Check logs:
   ```bash
   # Run repeater in foreground
   python repeater.py --no-ptt
   # Watch for errors when activating AI mode
   ```

### Transcription is Inaccurate

**Symptoms:** AI mishears your words or returns gibberish

**Solutions:**
1. **Speak more clearly** - Enunciate, avoid background noise
2. **Increase microphone gain** - Adjust audio input level
3. **Use larger Whisper model:**
   ```ini
   [AI]
   whisper_model_size = medium  # or large
   ```
4. **Check language setting** in `aimode.py`:
   ```python
   segments, info = self.whisper_model.transcribe(
       audio_file, 
       language="el"  # Greek; change to "en" for English
   )
   ```
5. **Reduce audio interference** - Move away from fans, RF noise

### AI Responses Are Slow

**Symptoms:** Long wait times, timeout before response

**Solutions:**
1. **Use smaller/faster model:**
   ```bash
   ollama pull gemma2:2b  # Fastest
   ```

2. **Reduce Whisper model size:**
   ```ini
   [AI]
   whisper_model_size = base  # or tiny
   ```

3. **Increase timeout:**
   ```ini
   [Timing]
   default_timeout = 120  # 2 minutes
   ```

4. **Close other applications** to free up RAM/CPU

5. **Check system resources:**
   ```bash
   htop  # Monitor CPU and RAM usage
   ```

### AI Gives Wrong Information

**Symptoms:** Factually incorrect or inconsistent responses

**Solutions:**
1. **Lower temperature** for more focused responses:
   ```ini
   [AI]
   temperature = 0.1
   ```

2. **Update system prompt** to emphasize accuracy:
   ```text
   You are a technical expert. Always provide accurate, factual information.
   If you're not sure, say so. Never guess or make up facts.
   ```

3. **Use a larger/better model:**
   ```bash
   ollama pull qwen2.5
   ```

4. **Clear context** if old conversations are confusing the AI

5. **Remember:** Local LLMs aren't perfect - always verify critical information

### TTS Voice is Garbled or Silent

**Symptoms:** No audio output or distorted speech

**Solutions:**
1. **Verify Piper model exists:**
   ```bash
   ls -lh models/*.onnx
   ```

2. **Test Piper manually:**
   ```python
   from piper import PiperVoice
   import wave
   
   voice = PiperVoice.load("models/el_GR-rapunzelina-low.onnx")
   with wave.open("test.wav", "wb") as f:
       voice.synthesize_wav("Δοκιμή", f)
   # Play test.wav
   ```

3. **Check audio output device** - Ensure correct device is being used

4. **Try different voice model:**
   ```bash
   python -m piper.download_voices en_US-lessac-medium
   ```

### Context Not Working

**Symptoms:** AI forgets previous exchanges immediately

**Solutions:**
1. **Check context file exists:**
   ```bash
   ls -lh data/context/conversation_context.json
   ```

2. **Verify write permissions:**
   ```bash
   chmod 666 data/context/conversation_context.json
   ```

3. **Check context settings:**
   ```ini
   [Context]
   max_context_messages = 20    # Must be > 0
   ```

4. **Look for errors** in logs when saving context

5. **Manually clear and restart:**
   ```bash
   rm data/context/conversation_context.json
   ```

---

## 🎓 Advanced Tips

### Multi-Language Support

AI Mode can work with multiple languages:

1. **Change Whisper language:**
   ```python
   # In aimode.py, transcribe_audio method
   segments, info = self.whisper_model.transcribe(
       audio_file, 
       language="en"  # or "de", "fr", "es", etc.
   )
   ```

2. **Download appropriate Piper voice:**
   ```bash
   python -m piper.download_voices en_US-lessac-medium
   python -m piper.download_voices es_ES-carlfm-x_low
   ```

3. **Update system prompt** in target language

### Optimizing for Speed

**For real-time conversations:**

```ini
[AI]
whisper_model_size = tiny
ollama_model = gemma2:2b
temperature = 0.2

[Timing]
silence_limit_seconds = 1.5  # End recording faster
```

**Run Ollama with optimizations:**
```bash
# Keep model loaded in memory
ollama run gemma2:2b
# Leave running in background
```

### Custom Voice Commands

Add your own special commands in `aimode.py` → `handle_special_commands()`:

```python
def handle_special_commands(self, text):
    text_lower = text.lower().strip()
    
    # Your custom command
    if "station status" in text_lower:
        # Get system stats
        import psutil
        cpu = psutil.cpu_percent()
        ram = psutil.virtual_memory().percent
        return f"CPU usage is {cpu}%, RAM usage is {ram}%"
    
    # Existing commands...
```

### Integration with Other Systems

AI Mode can trigger external actions:

```python
# In generate_response() or handle_special_commands()
if "turn on lights" in prompt.lower():
    import subprocess
    subprocess.run(["gpio", "-g", "write", "17", "1"])
    return "Lights activated"
```

**Ideas:**
- Control station equipment
- Log QSOs automatically
- Interface with other software
- Trigger scripts or notifications

---

## 🎯 Best Practices

### For Operators

✅ **Do:**
- Speak clearly and at a normal pace
- Wait for the "ding" before speaking
- Keep questions concise
- Use the thinking sound as feedback
- Clear context periodically for privacy

❌ **Don't:**
- Shout into the microphone
- Speak during the loading phase
- Ask extremely long, multi-part questions
- Expect perfect understanding every time
- Share sensitive information (context is stored)

### For Station Operators

✅ **Do:**
- Choose models appropriate for your hardware
- Monitor system resources during operation
- Keep context timeout reasonable
- Test thoroughly before field deployment
- Update system prompt for your use case

❌ **Don't:**
- Use models too large for your RAM
- Set timeout too short (frustrating experience)
- Forget to update your callsign in configs
- Run without monitoring during initial testing
- Ignore temperature settings (affects quality)

---

## 🆘 Getting Help

**AI Mode not working?**
- Check the [Troubleshooting section](#-troubleshooting-ai-mode) above
- Review logs for error messages
- Test components individually (Whisper, Ollama, Piper)
- Ask in [GitHub Discussions](https://github.com/zisispolychronidis/ChatRF/discussions)

**Want to customize further?**
- See [Adding Features](Adding-Features) guide
- Review `aimode.py` source code
- Check [Configuration Guide](Configuration-Guide)

---

**Next Steps:**
- Learn all **[DTMF Commands](DTMF-Commands)**
- Explore **[Configuration Guide](Configuration-Guide)**
- Try **[Adding Custom Features](Adding-Features)**

---

*Pro tip: The AI Mode is completely local - no internet required for inference once models are downloaded. Perfect for emergency communications and field day operations!*