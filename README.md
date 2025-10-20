# ChatGPT Text-to-Speech MVP

Automate ChatGPT's "Read Aloud" feature to record high-quality AI-generated speech from any ChatGPT response.

## Features
- **Automated Recording**: Automatically trigger ChatGPT's Read Aloud and record the audio
- **Smart Silence Detection**: Stops recording when speech ends
- **Coordinate System**: Save UI element positions for reliable automation
- **Browser Integration**: Opens ChatGPT in Brave or default browser
- **High Quality**: Records system audio at 44.1kHz stereo

## Prerequisites

### Required Software
1. **Python 3.7+**
2. **FFmpeg** - Must be installed and in PATH
   - Download from: https://ffmpeg.org/download.html
   - Windows: Extract to `C:\ffmpeg\bin` or add to PATH
3. **Audio Device**: "Stereo Mix" or similar system audio recording device enabled

### Python Dependencies
```bash
pip install -r requirements.txt
```

## Setup

### 1. Enable Stereo Mix (Windows)
1. Right-click the speaker icon in taskbar → **Sounds**
2. Go to **Recording** tab
3. Right-click empty space → **Show Disabled Devices**
4. Right-click **Stereo Mix** → **Enable**
5. Set as default recording device

### 2. Record Coordinates
The script needs to know where to click on your screen:

```bash
python tts_mvp.py --record
```

You'll need to record two coordinates:
- **more_options**: The "..." button on ChatGPT responses
- **read_aloud**: The "Read Aloud" option in the dropdown menu

**How to record:**
1. Open ChatGPT and generate a response
2. Run the script with `--record` flag
3. Hover over the "..." button, press Enter
4. Name it `more_options`
5. Click the "..." to open the menu
6. Hover over "Read Aloud", press Enter
7. Name it `read_aloud`

## Usage

### Basic Workflow

1. **Open ChatGPT** (optional):
   ```bash
   python tts_mvp.py --open
   ```

2. **Generate a response** in ChatGPT (manually type your prompt)

3. **Record the audio**:
   ```bash
   python tts_mvp.py
   ```

The script will:
- Scroll to the bottom of the page
- Click the "..." button
- Click "Read Aloud"
- Record the audio until silence is detected
- Save as `output.wav`

### Custom Output File
```bash
python tts_mvp.py --output my_audio.wav
```

### Command-Line Options
```bash
python tts_mvp.py --help
```

Options:
- `--record`: Open coordinate recording menu
- `--open`: Open ChatGPT in browser
- `--output FILE`: Specify output audio file (default: output.wav)

## How It Works

1. **Automation**: Uses `pyautogui` to control mouse and keyboard
2. **Audio Recording**: FFmpeg captures system audio via Stereo Mix
3. **Silence Detection**: `sounddevice` monitors audio levels in real-time
4. **Smart Stop**: Automatically stops recording after 5 seconds of silence

## Troubleshooting

### "Stereo Mix not found"
- Enable Stereo Mix in Windows Sound settings
- Or change `device_name` in the code to match your audio device

### "Could not find Read Aloud coordinate"
- Run `python tts_mvp.py --record` to set up coordinates
- Make sure ChatGPT UI hasn't changed

### FFmpeg errors
- Verify FFmpeg is installed: `ffmpeg -version`
- Check PATH includes FFmpeg bin directory
- Windows: Script automatically adds `C:\ffmpeg\bin` to PATH

### Recording is silent
- Check Stereo Mix is enabled and set as default recording device
- Test with: `ffmpeg -f dshow -list_devices true -i dummy`
- Adjust volume levels in Windows Sound settings

## Use Cases

- **Content Creation**: Generate voiceovers for videos
- **Accessibility**: Create audio versions of text content
- **Language Learning**: Generate pronunciation examples
- **Podcasting**: Create AI-narrated segments
- **Prototyping**: Quick voice demos without recording yourself

## Limitations

- Requires ChatGPT Plus (Read Aloud feature)
- Windows-specific (uses DirectShow for audio capture)
- Needs manual prompt entry in ChatGPT
- UI coordinates may need updating if ChatGPT interface changes

## Future Enhancements

- [ ] Full automation including prompt submission
- [ ] Multiple audio device support
- [ ] Cross-platform compatibility (macOS, Linux)
- [ ] Batch processing multiple prompts
- [ ] Audio quality settings
- [ ] Alternative TTS engines

## License
MIT
