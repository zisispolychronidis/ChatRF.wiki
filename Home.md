# ChatRF: AI-Enhanced Ham Radio Repeater

Welcome to ChatRF, an intelligent ham radio repeater system that combines traditional repeater functionality with modern AI capabilities, weather information, satellite tracking, and much more!

## 🎯 What is ChatRF?

ChatRF transforms your computer or Raspberry Pi into a feature-rich ham radio repeater with voice AI integration. It listens to incoming audio, repeats transmissions, responds to DTMF commands, and can even have conversations with operators using local AI models.

## ✨ Key Features

### Core Repeater Functionality
- **Audio Repeating** - Real-time audio relay with configurable boost
- **Roger Beep** - Automatic end-of-transmission tone
- **CW Identification** - Periodic Morse code callsign ID (FCC compliant)
- **DTMF Command System** - Full remote control via touch-tone

### AI Capabilities
- **Conversational AI** - Natural language Q&A using Ollama (local LLM)
- **Speech Recognition** - Whisper-based transcription (Greek/English)
- **Text-to-Speech** - Natural Greek voice using Piper TTS
- **Context Memory** - Remembers conversation history across sessions

### Information Services
- **Weather Reports** - Real-time conditions with OpenWeather API
- **Satellite Passes** - ISS and amateur satellite predictions
- **Band Conditions** - HF propagation and solar data
- **Callsign Lookup** - RadioID database integration
- **Time Announcements** - Current time and date in Greek

### Entertainment
- **Fun Facts** - Random ham radio trivia
- **Meme Playback** - Custom audio clip library

## 🎮 Quick Demo

```
User: *presses DTMF '*'*
Repeater: [AI Mode activated]
User: "Τι σημαίνει QTH;" (What does QTH mean?)
AI: "Η συντομογραφία QTH σημαίνει..."
User: *presses DTMF '*'*
Repeater: [AI Mode cancelled]

User: *presses DTMF 2*
Repeater: "Ο καιρός στην περιοχή Serres είναι..."
```

## 📋 System Requirements

### Minimum Requirements
- **OS**: Windows 10/11, Linux (Raspberry Pi OS recommended)
- **CPU**: Dual-core processor (quad-core recommended for AI)
- **RAM**: 4GB minimum, 12GB+ recommended
- **Storage**: 2GB for models and dependencies
- **Audio**: USB sound card or 3.5mm jack with mic input

### Recommended Hardware
- **Raspberry Pi 5** (8GB or 16GB model)
- **USB Audio Interface** (better quality than built-in audio)
- **PTT Interface** (for GPIO control on Raspberry Pi)
- **Baofeng or similar handheld** (for initial testing)

## 🚀 Quick Start

### 1. Choose Your Platform
- **Install on Windows** - Great for development and testing
- **Install on Raspberry Pi** - Recommended for 24/7 operation

### 2. Configure the System
- Edit `config/settings/config.ini` for repeater settings
- Edit `config/settings/aimode_config.ini` for AI configuration
- Add your API keys (OpenWeather API)

### 3. Run the Repeater
```bash
python repeater.py
```

See the **[Getting Started Guide](Getting-Started)** for detailed instructions.

## 📚 Documentation Structure

- **[Getting Started](Getting-Started)** - Installation and first-time setup
- **[Configuration Guide](Configuration-Guide)** - Detailed settings explanation
- **[DTMF Commands](DTMF-Commands)** - Complete command reference
- **[AI Mode](AI-Mode)** - Understanding the conversational AI
- **[Adding Features](Adding-Features)** - Extend ChatRF with custom modules
- **[FAQ](FAQ)** - Frequently Asked Questions

## 🎯 Use Cases

- **Portable Repeater** - Emergency communications or field day operations
- **Learning Platform** - Experiment with digital modes and AI
- **Home Station Assistant** - Voice-activated information services
- **Remote Base** - Internet-linked repeater with AI capabilities
- **Educational Tool** - Teach programming and radio integration

## 🤝 Community & Support

- **Issues**: Report bugs on the [GitHub Issues](https://github.com/zisispolychronidis/ChatRF/issues) page
- **Discussions**: Join conversations in [GitHub Discussions](https://github.com/zisispolychronidis/ChatRF/discussions)

## ⚖️ Legal Notice

ChatRF is designed for licensed amateur radio operators. Users are responsible for:
- Complying with local amateur radio regulations
- Proper station identification (CW ID is built-in)
- Frequency coordination and interference prevention
- Content transmitted through AI mode

## 🔧 Technology Stack

- **Python 3.8+** - Core language
- **PyAudio** - Audio I/O
- **Faster-Whisper** - Speech recognition
- **Ollama** - Local LLM inference
- **Piper TTS** - Neural text-to-speech
- **Skyfield** - Satellite tracking
- **OpenWeather API** - Weather data

---

**Ready to get started?** Head over to the **[Getting Started Guide](Getting-Started)** and build your own AI-enhanced repeater!

**Have questions?** Check the [FAQ](FAQ) or open a discussion on GitHub.

---

*Last updated: 19/11/2025*
*ChatRF Version: v1.1*