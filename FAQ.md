# Frequently Asked Questions (FAQ)

Common questions about ChatRF, answered.

## 📻 General Questions

### What is ChatRF?

ChatRF is an AI-enhanced ham radio repeater system that runs on your computer or Raspberry Pi. It provides traditional repeater functionality (audio repeat, roger beep, CW ID) plus modern features like conversational AI, weather reports, satellite tracking, and more.

### Do I need a ham radio license to use ChatRF?

**Yes**, you need a valid amateur radio license to transmit. ChatRF is designed for licensed amateur radio operators. However, you can:
- Use it for learning and experimentation without transmitting
- Run it without a radio connected for development

### Is ChatRF legal to use on amateur radio frequencies?

Yes, if you comply with your local amateur radio regulations:
- ✅ **CW ID is built-in** (automatic callsign identification)
- ✅ You must use **your own callsign** in the config
- ✅ You're responsible for all transmitted content (including AI responses)
- ✅ Ensure proper frequency coordination
- ✅ Follow power and bandwidth restrictions

**Always check your local regulations** (FCC Part 97 in USA, etc.)

### What languages does ChatRF support?

**Currently:**
- **Greek** (primary, for TTS and AI responses)
- **English** (Whisper transcription supports both)

**You can add other languages by:**
- Downloading different Piper TTS voices
- Changing Whisper language setting
- Translating audio prompts

See [AI Mode Guide - Multi-language Support](AI-Mode#multi-language-support)

---

## 💻 Installation & Setup

### What hardware do I need?

**Minimum:**
- Computer or Raspberry Pi (RPi 4 with 8GB+ recommended)
- USB sound card or audio interface
- Amateur radio transceiver
- Microphone and speaker/headphone connection

**Recommended:**
- Raspberry Pi 5 (8GB or 16GB)
- USB audio interface (usually better quality than built-in)
- PTT interface (for automatic transmit control on RPi)

### Can I run ChatRF on Windows?

Yes! ChatRF works on Windows with some limitations:
- ✅ All AI and DTMF features work
- ✅ Audio repeat, roger beep, CW ID work
- ❌ No GPIO/PTT control (use `--no-ptt` flag)
- ❌ Not recommended for 24/7 operation

See [Getting Started - Installation](Getting-Started#installation)

### Can I run ChatRF on a Raspberry Pi Zero?

**Not recommended.** The Raspberry Pi Zero doesn't have enough CPU/RAM for:
- Whisper speech recognition
- Ollama language models
- Real-time audio processing

**Minimum:** Raspberry Pi 4 with 8GB RAM

### How much disk space do I need?

**Approximate requirements:**
- ChatRF code: ~50MB
- Whisper models: 75MB - 3GB (depending on size)
- Ollama models: 2GB - 8GB (depending on model)
- System audio files: ~5-10MB
- Cache/databases: ~50-100MB

**Total: 3-12GB** depending on model choices

### Do I need an internet connection?

**For setup:** Yes (downloading models, dependencies)

**For operation:**
- ✅ AI Mode works **offline** (local models)
- ✅ Time, date, fun facts work offline
- ❌ Weather requires internet (OpenWeather API)
- ❌ Band conditions require internet (HamQSL)
- ⚠️ Satellite passes need initial TLE download (cached for 24h)
- ⚠️ Callsign lookup needs initial database download (cached)

**Great for emergency/field operations** once models are downloaded!

---

## 🤖 AI Mode Questions

### How does AI Mode work?

1. You press `*` to activate
2. Speak your question
3. Whisper transcribes your speech to text
4. Ollama (local LLM) generates a response
5. Piper converts response to speech
6. Audio is transmitted

**Everything runs locally** - no cloud services!

### Why is AI Mode so slow?

AI processing takes time, especially on limited hardware:
- **Whisper transcription:** 2-10 seconds
- **Ollama inference:** 3-20 seconds
- **Piper TTS:** 1-3 seconds

**Speed it up:**
- Use smaller models (gemma2:2b, whisper tiny/base)
- Upgrade hardware (RPi 5 16GB, desktop PC with good GPU)
- Reduce context length
- Keep questions short

See [AI Mode Guide - Optimizing for Speed](AI-Mode#optimizing-for-speed)

### Does AI Mode use ChatGPT or cloud services?

**No!** ChatRF uses:
- **Ollama** - Local language models (Gemma, Llama, Mistral)
- **Whisper** - Local speech recognition
- **Piper** - Local text-to-speech

**Everything runs on your device.** No data is sent to OpenAI, Google, or any cloud service.

### Can the AI give wrong information?

**Yes.** Local language models can:
- Make mistakes
- Hallucinate facts
- Misunderstand questions
- Give outdated information

**Always verify critical information**, especially:
- Regulations and laws
- Technical specifications
- Safety procedures
- Emergency information

**Tip:** Lower temperature (0.1-0.2) for more factual responses.

### How do I make the AI smarter/faster/better?

**Smarter:**
- Use larger models
- Increase context length
- Improve system prompt

**Faster:**
- Use smaller models
- Reduce Whisper model size
- Decrease context length
- Upgrade hardware

**Better Quality:**
- Lower temperature (0.1-0.3)
- Use medium/large Whisper model
- Keep questions clear and specific

See [Configuration Guide - AI Section](Configuration-Guide#ai-section)

### Can I change the AI's personality?

Yes! Edit `config/prompts/system_prompt.txt`:

```text
You are a friendly ham radio Elmer helping newcomers...
```

See [AI Mode Guide - Customizing Personality](AI-Mode#customizing-ai-personality) for examples.

---

## 🎛️ DTMF & Features

### Why doesn't DTMF detection work?

**Common causes:**
1. **Audio level too low** - Increase mic gain
2. **Audio level too high** - Causes distortion
3. **Background noise** - Masks DTMF tones
4. **Key pressed too quickly** - Press for 0.2-0.3 seconds
5. **Radio DTMF output too weak** - Check radio settings

**Test:** Use a DTMF decoder app to verify tones.

### Can I add my own DTMF commands?

Yes! See [Adding Custom Features](Adding-Features#adding-a-simple-dtmf-command) for step-by-step instructions.

### How do I disable certain features?

**Command-line flags:**
```bash
python repeater.py --no-dtmf      # Disable all DTMF
python repeater.py --no-roger     # Disable roger beep
python repeater.py --no-cw-id     # Disable CW identification
python repeater.py --no-audio-repeat  # Monitor only
```

**Or comment out in code** - Remove feature handling sections.

### Why do weather/satellite commands fail?

**Weather:**
- Check API key is valid
- Verify internet connection
- Check city format: `CityName,CountryCode`

**Satellites:**
- Ensure internet for TLE download
- Verify satellite names match TLE data exactly
- Check location coordinates are correct

### Can I use ChatRF for nets or group communications?

Yes! ChatRF works great for:
- Club nets (AI can answer questions)
- Field day operations
- Emergency communications (works offline)
- Casual QSOs with DTMF features

**Tips:**
- Announce ChatRF capabilities at net start
- Teach users DTMF commands
- Consider disabling AI Mode during busy nets
- Keep responses concise

**Note:** Do not use ChatRF on a net that is not yours without permission.

---

## 🔧 Technical Questions

### What's the audio latency?

**Typical latency:**
- Audio repeat: 50-200ms (adjustable with chunk size)
- DTMF detection: 100-300ms
- AI Mode response: 5-30 seconds (model dependent)

**Reduce latency:**
- Decrease chunk size (higher CPU usage)
- Use faster models
- Optimize audio buffer settings

### Can I connect ChatRF to a physical repeater?

Yes! ChatRF can be:
1. **Standalone repeater** - Direct radio connection
2. **Remote base** - Connected via internet (AllStar, EchoLink)
3. **Repeater controller** - Integrated with existing repeater (use `--no-audio-repeat`)

**Integration options:**
- Audio interface to repeater controller
- VOX or PTT interface
- Network audio (RTP, etc.)

### How do I connect multiple radios?

**Cross-band repeat**
- Input on one radio (e.g., VHF)
- Output on another (e.g., UHF)
- Standard repeater setup

### Can I run ChatRF as a Windows service?

Yes, using:
- **NSSM** (Non-Sucking Service Manager)
- **Task Scheduler** (run at startup)
- **Python win32serviceutil**

See [Getting Started - Running as a Service](Getting-Started#running-as-a-service)

---

## 🐛 Troubleshooting

### ChatRF won't start - ModuleNotFoundError

**Solution:**
```bash
# Make sure you're in the virtual environment
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

Also, make sure that you **always** use `--no-ptt` when running on Windows.

### Audio is distorted or clipping

**Solutions:**
1. Lower `audio_boost` in config (try 2.0 or 3.0)
2. Reduce input gain on radio/sound card
3. Check audio format matches (sample rate, channels)

### No audio output at all

**Check:**
1. Audio device is correct (list with PyAudio test)
2. Volume levels aren't muted
3. Audio files exist in `audio/system/`
4. Check logs for errors

### AI Mode gets stuck on "loading"

**Solutions:**
1. Check Ollama is running: `ollama list`
2. Restart Ollama: `ollama serve`
3. Verify model downloaded: `ollama pull gemma3`
4. Check RAM usage (might be out of memory)
5. Check logs: `sudo journalctl -u chatrf -f`

### CW ID plays too fast/slow

**Adjust WPM in config:**
```ini
[CW]
wpm = 15  # Slower (default is 20)
```

### Memory usage keeps growing

**Possible causes:**
- Context too long (reduce `max_context_messages`)
- Audio buffers not released
- Ollama model staying loaded (normal)

**Monitor with:**
```bash
htop
# or
watch -n 1 free -h
```

### Feature X stopped working after update

1. Check config file for new required settings
2. Review changelog for breaking changes
3. Reset config to defaults (backup first!)
4. Check GitHub issues for known problems

---

## 🔒 Security & Privacy

### Is my conversation history private?

**AI Mode conversations are stored locally** in `data/context/conversation_context.json`

- Only accessible on your device
- Not sent to any server
- Survives restarts (until timeout/cleared)
- Can be deleted manually

**For privacy:**
- Use `clear context` voice command regularly
- Set shorter `context_timeout_minutes`
- Delete `conversation_context.json` manually

### Can others access my API keys?

**API keys are stored in plaintext** in config files.

**Protect them:**
```bash
chmod 600 config/settings/config.ini  # Linux
```

- Don't commit config files to public repos
- Use `.gitignore` for config files
- Don't share your config publicly

### What data does ChatRF collect?

**ChatRF collects NO data.** Everything is local:
- AI models run on your device
- Conversations stored locally
- No telemetry or analytics
- No "phone home" features

**External data fetched:**
- Weather from OpenWeather API (only when requested)
- TLEs from Celestrak (cached)
- Callsign data from RadioID.net (cached)

---

## 💰 Cost Questions

### Is ChatRF free?

**Yes!** ChatRF is open source and free to use.

**Costs you might incur:**
- Hardware (Raspberry Pi, radio, audio interface)
- Internet data (minimal, mostly one-time downloads)
- OpenWeather API (free tier sufficient)
- Electricity (Raspberry Pi uses ~5-15W)

**No subscription, no cloud fees!**

### Do I need to pay for API keys?

**Most APIs have free tiers:**
- **OpenWeather:** 1000 calls/day free (plenty!)
- **RadioID.net:** Free database download
- **Celestrak TLEs:** Free
- **HamQSL:** Free

**Optional paid services:**
- QRZ.com XML API (requires subscription)

### How much does it cost to run 24/7?

**Raspberry Pi 5 power consumption:**
- Idle: ~3-5W
- Active (AI processing): ~8-15W
- Average: ~5-8W

**Electricity cost (example):**
- 8W × 24h × 30 days = 5.76 kWh/month
- At $0.12/kWh = **$0.69/month**

**Very affordable!**

---

## 🎓 Learning & Community

### I'm new to ham radio - can I use ChatRF?

**Yes!** ChatRF is great for learning, but:
- Get your license first (or study for it)
- Start with receive-only mode
- Learn about proper station operation
- Ask questions in the community

**ChatRF can help you learn** with features like band conditions, propagation data, and the AI assistant!

### I'm new to Python - can I customize ChatRF?

**Yes!** ChatRF is beginner-friendly:
- Well-commented code
- Clear structure
- Step-by-step guides

**Start with:**
- Simple config changes
- Adding audio files
- Basic DTMF commands

See [Adding Custom Features](Adding-Features) for tutorials.

### Where can I get help?

**Resources:**
1. **This Wiki** - Comprehensive documentation
2. **GitHub Issues** - Bug reports and feature requests
3. **GitHub Discussions** - Questions and community help
4. **README.md** - Quick start guide

**When asking for help, include:**
- Your hardware (RPi 5, Windows PC, etc.)
- Error messages from logs
- What you've already tried
- Your config (remove API keys!)

### Can I contribute to ChatRF?

**Absolutely!** We welcome:
- Code contributions (features, fixes)
- Documentation improvements
- Bug reports
- Feature suggestions
- Community support

---

## 🚀 Future & Development

### What features are planned?

Check the **GitHub Issues** page for:
- Feature requests
- Roadmap items
- Community suggestions

**Want a feature?** Open an issue or contribute!

### Will ChatRF support other languages?

**Planned improvements:**
- Better multi-language support
- More TTS voice options
- Automatic language detection

**You can already:**
- Use English voices
- Download other Piper voices
- Change Whisper language

### Can ChatRF integrate with [X]?

**Possibly!** ChatRF is designed to be extensible.

**Already possible:**
- APRS integration (via API)
- Weather services
- Satellite tracking
- External sensors/GPIO

**Share your ideas** in GitHub Discussions!

### Is there a ChatRF mobile app?

**No.** ChatRF currently runs on:
- Raspberry Pi
- Linux PCs
- Windows PCs

**Future possibilities:**
- Web interface for remote control
- Mobile monitoring

---

## 📞 Emergency Use

### Can I use ChatRF for emergency communications?

**Yes!** ChatRF is well-suited for emergency use:
- ✅ Works offline (once models downloaded)
- ✅ Low power consumption (Raspberry Pi)
- ✅ Portable (RPi + battery)
- ✅ Provides useful information (weather, time)
- ✅ AI assistant for technical questions

**ARES/RACES considerations:**
- Ensure AI responses are appropriate
- Have manual override capability
- Test thoroughly before deployment
- Consider disabling non-essential features

### What if internet goes down?

**ChatRF mostly works offline:**
- ✅ AI Mode (fully offline)
- ✅ Audio repeater
- ✅ CW ID
- ✅ Roger beep
- ✅ Time/date
- ✅ Fun facts
- ❌ Weather (needs API)
- ❌ Band conditions (needs API)
- ⚠️ Satellites (needs initial TLE download, then cached 24h)
- ⚠️ Callsign lookup (needs initial DB download, then cached)

**Pre-download** everything before going off-grid!

---

## 🎯 Best Practices

### How often should I update ChatRF?

**Check for updates:**
- Monthly for feature updates
- Immediately for security fixes
- Before important operations (contests, field day)

**How to update:**
```bash
git pull origin main
pip install -r requirements.txt --upgrade
```

**Always backup your config first!**

### Should I run ChatRF 24/7?

**Pros:**
- Always available
- Provides service to community
- Tests reliability

**Cons:**
- Wears hardware (minimal with RPi)
- Uses bandwidth (small)
- Requires monitoring

**Recommendations:**
- Use systemd with auto-restart
- Monitor logs regularly
- Have remote access for troubleshooting
- Test thoroughly before deploying

### What are the most common mistakes?

1. ❌ **Forgetting to change callsign** - Use YOUR callsign!
2. ❌ **Ignoring audio levels** - Causes distortion or weak signal
3. ❌ **Using models too large for hardware** - Causes crashes
4. ❌ **Not testing before transmitting** - Use `--no-audio-repeat`
5. ❌ **Skipping documentation** - Read the guides!
6. ❌ **No error handling** - Features fail silently
7. ❌ **Forgetting to restart after config changes**

---

## 🆘 Still Have Questions?

**Can't find your answer?**

1. **Search the Wiki** - Use the search feature
2. **Check GitHub Issues** - Your question might be answered
3. **Ask in Discussions** - Community is friendly and helpful
4. **Open an Issue** - For bugs or feature requests

**When asking:**
- Be specific
- Include error messages
- Share your setup details
- Mention what you've tried

---

**Happy repeating! 73!**

*This FAQ is community-maintained. Suggest improvements via pull request!*