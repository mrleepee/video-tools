# 🎥 Auto-Compress Video with Smart VFR Detection

A professional-grade video compression tool that intelligently analyzes motion to optimize encoding settings. Automatically enables **Variable Frame Rate (VFR)** for low-motion content, resulting in significantly smaller file sizes without quality loss.

---

## ✨ Features

- 🧠 **Intelligent Motion Analysis** - Analyzes video content to determine optimal encoding strategy
- 📉 **Automatic VFR Detection** - Enables Variable Frame Rate for low-motion content to reduce file size
- 🎯 **Smart Frame Rate Preservation** - Maintains original frame rate for high-motion content
- 🔧 **Highly Configurable** - Adjustable CRF, presets, motion thresholds, and audio settings
- 📊 **Detailed Progress Reporting** - Real-time progress bars and comprehensive logging
- 🛡️ **Robust Error Handling** - Validates inputs, dependencies, and provides clear error messages
- 🎧 **Optimized Audio Encoding** - Configurable AAC audio encoding with bitrate control
- ⚡ **Performance Optimized** - Efficient frame sampling and processing for faster analysis
- 🔍 **Dry Run Mode** - Analyze videos without compression to preview results
- 📝 **Comprehensive Logging** - Detailed logs saved to file for debugging and analysis

---

## 🚀 Quick Start

### Installation

1. **Install Python dependencies:**
   ```bash
   # Using uv (recommended)
   uv venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   uv pip install -r requirements.txt
   
   # Or using pip
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Install FFmpeg:**
   - **macOS:** `brew install ffmpeg`
   - **Ubuntu/Debian:** `sudo apt install ffmpeg`
   - **Windows:** Download from [FFmpeg.org](https://ffmpeg.org/download.html)

### Basic Usage

```bash
# Simple compression with default settings
python auto_compress.py input.mp4 output.mp4

# High quality compression
python auto_compress.py input.mp4 output.mp4 --crf 18 --preset slower

# Fast compression with custom motion threshold
python auto_compress.py input.mp4 output.mp4 --preset fast --threshold 5.0

# Analyze without compressing (dry run)
python auto_compress.py input.mp4 output.mp4 --dry-run

# Verbose output with custom audio bitrate
python auto_compress.py input.mp4 output.mp4 --verbose --audio-bitrate 192k

# Background processing with low CPU impact
python auto_compress.py input.mp4 --priority low --threads 2

# Fast processing with high priority
python auto_compress.py input.mp4 --priority high --threads 8 --preset fast

# Download a YouTube video as MP3 audio
python video_downloader.py --audio "https://www.youtube.com/watch?v=..."

# Extract another supported audio format
python video_downloader.py --audio --audio-format m4a "https://www.youtube.com/watch?v=..."
```

---

## 📚 Detailed Usage

### Command Line Options

```
usage: auto_compress.py [-h] [--crf CRF] [--preset PRESET] [--threshold THRESHOLD]
                        [--audio-bitrate AUDIO_BITRATE] [--dry-run] [--verbose]
                        [--max-samples MAX_SAMPLES]
                        input output

positional arguments:
  input                 Input video file path
  output                Output compressed video file path

optional arguments:
  --crf CRF             Constant Rate Factor (18-28 recommended, lower = higher quality)
  --preset PRESET       x265 encoding preset (slower = better compression)
                        [ultrafast, superfast, veryfast, faster, fast, medium, slow, slower, veryslow]
  --threshold THRESHOLD Motion threshold for enabling VFR (lower = more likely to use VFR)
  --audio-bitrate       Audio bitrate (e.g., 128k, 192k, 256k)
  --dry-run             Analyze motion only, don't compress
  --verbose, -v         Enable verbose logging
  --max-samples         Maximum number of frames to sample for motion analysis
```

### Parameter Guidelines

**CRF (Constant Rate Factor):**
- `18-20`: Very high quality, larger files
- `21-23`: High quality (default: 23)
- `24-26`: Good quality, smaller files
- `27-28`: Lower quality, very small files

**Preset:**
- `veryslow`, `slower`: Best compression, longest time
- `slow`: Good compression (default)
- `medium`, `fast`: Balanced
- `veryfast`, `ultrafast`: Fast encoding, larger files

**Motion Threshold:**
- `1.0-2.0`: Very sensitive, VFR for most content
- `3.0`: Default, balanced detection
- `5.0-10.0`: Less sensitive, VFR only for very static content

**Process Priority:**
- `low`: Minimal CPU impact, good for background processing
- `normal`: Standard priority (default)
- `high`: Faster processing, higher CPU usage
- `realtime`: Maximum speed (use with caution)

**Thread Control:**
- `0`: Auto-detect (uses all available cores)
- `1-2`: Light background processing
- `4-8`: Balanced performance
- `12+`: Maximum speed (for high-end systems)

---

## 🔬 How It Works

### Motion Analysis Algorithm

1. **Frame Sampling**: Intelligently samples frames from the video (every 10th frame by default)
2. **Resolution Optimization**: Resizes frames to 640px width for faster processing
3. **Difference Calculation**: Uses OpenCV to compute frame-to-frame differences
4. **Motion Scoring**: Calculates average pixel difference to determine motion level
5. **VFR Decision**: Compares motion score against threshold to enable/disable VFR

### Compression Process

1. **Dependency Verification**: Checks for FFmpeg and required Python packages
2. **Input Validation**: Validates file paths and video format
3. **Video Analysis**: Extracts metadata (resolution, frame rate, duration, size)
4. **Motion Detection**: Runs intelligent motion analysis with progress tracking
5. **Encoding Configuration**: Optimizes FFmpeg parameters based on analysis
6. **Compression**: Executes H.265 encoding with appropriate settings
7. **Results Reporting**: Provides detailed compression statistics

---

## 🎯 Output Examples

### Successful Compression
```
2024-01-15 10:30:15 - INFO - Input: video.mp4 (1920x1080, 29.97 fps, 150.5 MB)
Motion analysis: 100%|████████████| 85/85 [00:03<00:00, 28.33it/s]
2024-01-15 10:30:19 - INFO - Motion analysis complete. Average motion: 2.1
2024-01-15 10:30:19 - INFO - Motion score: 2.10 (threshold: 3.0)
2024-01-15 10:30:19 - INFO - VFR mode: ENABLED
2024-01-15 10:30:19 - INFO - Starting compression...
2024-01-15 10:32:45 - INFO - Compression complete!
2024-01-15 10:32:45 - INFO - Output: video_compressed.mp4 (45.2 MB)
2024-01-15 10:32:45 - INFO - Size reduction: 70.0%

✅ Compression Complete!
Motion Score: 2.10
VFR Used: Yes
Original: 150.5 MB
Compressed: 45.2 MB
Size Reduction: 70.0%
Output: /path/to/video_compressed.mp4
```

### Dry Run Analysis
```
🔍 Analysis Results:
Motion Score: 4.25
VFR Recommended: No
Original Size: 150.5 MB
```

---

## 🛠️ Technical Requirements

### System Requirements
- **Python:** 3.7 or higher
- **FFmpeg:** Latest version recommended
- **Memory:** 2GB+ RAM recommended for 4K videos
- **Storage:** Temporary space equal to input file size

### Dependencies
- `opencv-python>=4.5.0` - Computer vision and video processing
- `ffmpeg-python>=0.2.0` - FFmpeg Python bindings
- `tqdm>=4.60.0` - Progress bars and visual feedback
- `psutil>=5.8.0` - Process and system monitoring

---

## 🚨 Troubleshooting

### Common Issues

**"FFmpeg not found" error:**
```bash
# Verify FFmpeg installation
ffmpeg -version

# Install FFmpeg if missing
# macOS: brew install ffmpeg
# Ubuntu: sudo apt install ffmpeg
```

**"OpenCV could not open video" error:**
- Check file path and permissions
- Verify video file is not corrupted
- Ensure video format is supported

**Poor compression results:**
- Try lower CRF values (18-20) for higher quality
- Use slower presets (`slower`, `veryslow`)
- Adjust motion threshold for your content type

### Performance Tips

- Use `--max-samples 50` for faster analysis on very long videos
- Use `medium` or `fast` presets for quicker encoding
- Enable `--verbose` to monitor encoding progress and identify bottlenecks

### CPU Management

**For Background Processing:**
```bash
# Low CPU impact - good for running while working
python auto_compress.py input.mp4 --priority low --threads 2 --preset slow

# Very low impact - minimal system interference
python auto_compress.py input.mp4 --priority low --threads 1 --preset veryslow
```

**For Fast Processing:**
```bash
# High priority - use when system is idle
python auto_compress.py input.mp4 --priority high --threads 8 --preset fast

# Maximum speed - use with caution
python auto_compress.py input.mp4 --priority realtime --threads 16 --preset ultrafast
```

### Queued Summaries (`video_downloader.py -s`)

```bash
# Download and queue a transcript for summarising
python video_downloader.py -s "https://www.youtube.com/watch?v=..."
```

`-s` / `--summarise` keeps text only. It writes a transcript to `$VIDEO_SUMMARY_DIR/_inbox/`
(default `~/Dev/video/summaries/_inbox/`) and doesn't keep the video. It uses the platform's
captions when they exist, and then nothing is downloaded at all. Otherwise it fetches the audio
to a temporary folder, transcribes it with faster-whisper (model from `$VIDEO_WHISPER_MODEL`,
default `turbo`) and deletes it. The original URL is kept in the transcript and the summary.
A scheduled Claude task follows `summarise_prompt.md`: it writes
`~/Dev/video/summaries/<name>.md` and moves each transcript to `_transcripts/`.

`python video_downloader.py -r` undoes the most recent download. It moves the media,
any subtitles, the queued transcript and its summary to the Trash, using the
names they had after any Instagram rename. Run it again to step further back.

### Video Integrity Checker

```bash
# Recursively scan a directory and fully decode .mp4/.mkv files
python validate_videos.py /Volumes/MumTV

# Faster container-only validation
python validate_videos.py /Volumes/MumTV --mode probe

# Include additional extensions
python validate_videos.py /Volumes/MumTV --extensions .mp4,.mkv,.avi,.mov

# Include hidden folders like .Trashes if you really want them scanned
python validate_videos.py /Volumes/MumTV --include-hidden

# Several folders (or files) in one run, e.g. the ones added today
python validate_videos.py "/Volumes/MumTV/Taboo" "/Volumes/MumTV/The Lord of the Rings"

# Check 3 files at a time; re-check files that already passed
python validate_videos.py /Volumes/MumTV -j 3 --recheck
```

`validate_videos.py` walks the target directory, runs `ffprobe` against each matching file,
and can optionally do a full `ffmpeg` decode pass to catch truncated or corrupt files that
only fail partway through playback. Hidden files and directories are skipped by default.

Files that pass are remembered in `~/.cache/validate_videos/passed.jsonl` (by path, size and
modification time), so re-runs and interrupted runs skip unchanged files. Use `--recheck` to
validate them again or `--no-cache` to neither read nor write the cache. `-j/--jobs` (default 3)
sets how many files are checked in parallel.

On macOS, HEVC is decoded with VideoToolbox (hardware). It is faster, leaves the CPU free so
parallel jobs scale, and reports damaged frames that the software HEVC decoder silently hides.
Other codecs (including H.264, which VideoToolbox decodes much more slowly) use software decode; `--decoder software` forces it for everything. Any
error-level output from `ffmpeg` about the input counts as a failure, not just a non-zero exit
code.

**Monitoring CPU Usage:**
- Use Activity Monitor (macOS) or Task Manager (Windows) to monitor CPU usage
- The process will show as `ffmpeg` and `python` in system monitors
- Lower priority settings will show reduced CPU usage

---

## 📄 License

This project is open source. Feel free to modify and distribute according to your needs.

---

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Advanced motion detection algorithms
- Support for additional video codecs
- Batch processing capabilities
- GUI interface
- Cloud processing integration

---

*Happy compressing! 🎬*
