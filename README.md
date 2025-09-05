# 🎵 Audio Mastering Suite

A professional, browser-based audio mastering application built with vanilla JavaScript and the Web Audio API. Master your tracks with industry-standard tools and genre-specific presets - no plugins or software installation required.

## 🚀 Live Demo

**[Try it now: coming soon](https://audio-mastering-suite.vercel.app)**

## ✨ Features

### 🎛️ **Professional Audio Processing**
- **8-Band Parametric EQ** with interactive rotary knobs
- **Compressor** with real-time gain reduction visualization
- **Lookahead Limiter** for peak control
- **Stereo Widener** (0-200% range)
- **Master Bypass** for instant A/B comparison

### 📊 **Real-time Visualization**
- **Interactive Waveform Display** with click-to-seek navigation
- **Frequency Spectrum Analyzer** showing real-time frequency content
- **Professional Dark Theme** optimized for audio work

### 🎼 **Genre Presets** *(Research-Based)*
- **Rock** - Energy and cohesion with enhanced midrange
- **Pop** - Radio-ready brightness and polish
- **Hip-Hop** - Deep sub-bass with crisp percussion
- **Electronic** - Maximum impact with controlled dynamics
- **Jazz** - Natural warmth with preserved dynamics
- **Blues** - Warm midrange with guitar emphasis
- **Classical** - Subtle enhancement preserving natural sound
- **Acoustic/Folk** - Intimate warmth with string detail
- **Metal** - Aggressive power with tight low-end
- **R&B** - Smooth vocals with punchy rhythm
- **Indie** - Alternative character with tape-like qualities
- **Custom Presets** - Save and load your own settings

### 💾 **File Handling**
- **Upload**: WAV, MP3, AIFF formats supported
- **Export**: 16-bit WAV with all processing applied
- **Transport Controls**: Play, pause, seek functionality

## 🛠️ Technical Specifications

### **Core Technologies**
- **Vanilla JavaScript** - No framework dependencies
- **Web Audio API** - Real-time audio processing
- **Tailwind CSS** - Professional UI styling
- **Single HTML File** - Completely self-contained

### **Audio Processing Chain**
```
Input → EQ (8-band) → Compressor → Limiter → Stereo Processing → Master Output
                                    ↓
                              Spectrum Analyzer
```

### **Browser Compatibility**
- Chrome/Chromium (recommended)
- Firefox
- Safari
- Edge

*Note: Requires modern browser with Web Audio API support*

## 🎯 How to Use

### **Quick Start**
1. **Upload** your audio file (WAV, MP3, or AIFF)
2. **Select** a genre preset that matches your music style
3. **Fine-tune** individual parameters using rotary knobs and sliders
4. **Compare** processed vs. original using the Master Bypass
5. **Export** your mastered track as a WAV file

### **Manual Mastering Workflow**
1. **Start with a preset** closest to your genre
2. **Analyze** the frequency spectrum while playing
3. **Adjust EQ bands** to shape the tonal balance
4. **Set compressor** for dynamic control
5. **Configure limiter** for final loudness
6. **Fine-tune stereo width** for spatial enhancement
7. **A/B test** with bypass to compare changes

## 🎚️ Control Reference

### **8-Band Parametric EQ**
| Band | Frequency | Purpose |
|------|-----------|---------|
| 1 | 60Hz | Sub-bass foundation |
| 2 | 150Hz | Bass warmth/body |
| 3 | 400Hz | Lower midrange |
| 4 | 800Hz | Presence/clarity |
| 5 | 1.6kHz | Vocal/lead definition |
| 6 | 3.2kHz | Upper presence |
| 7 | 6.4kHz | Brightness/sparkle |
| 8 | 12.8kHz | Air/shimmer |

### **Compressor Parameters**
- **Threshold**: Input level where compression begins (-60dB to 0dB)
- **Ratio**: Amount of compression applied (1:1 to 20:1)
- **Attack**: How quickly compression engages (0.001s to 1s)
- **Release**: How quickly compression releases (0.01s to 1s)
- **Makeup**: Gain compensation (0dB to 20dB)

### **Limiter Parameters**
- **Ceiling**: Maximum output level (-12dB to 0dB)
- **Release**: Recovery time (0.001s to 0.1s)

## 🔧 Development

### **File Structure**
```
audio-mastering-suite/
├── index.html          # Complete application (HTML + CSS + JS)
└── README.md          # Documentation
```

### **Key Classes and Methods**

#### **AudioMasteringSuite**
Main application class handling all audio processing and UI interactions.

**Core Methods:**
- `init()` - Initialize audio context and UI
- `loadAudioFile(file)` - Load and decode audio files
- `createAudioNodes()` - Set up Web Audio API processing chain
- `loadPreset(presetName)` - Apply genre-specific settings
- `exportAudio()` - Render and download processed audio

**Audio Node Chain:**
- `masterGainNode` - Final output level control
- `eqNodes[]` - Array of 8 biquad filters for EQ
- `compressorNode` - Dynamic range compression
- `limiterNode` - Peak limiting
- `analyserNode` - Spectrum analysis
- `bypassGainNode` / `wetGainNode` - A/B comparison routing

### **Genre Preset System**

Each preset contains research-based parameters:

```javascript
'rock': {
    name: 'Rock',
    description: 'Energy and cohesion with enhanced midrange',
    eq: [
        { gain: 1.5, q: 0.7 },    // 60Hz boost
        { gain: -1.2, q: 1.5 },   // 400Hz cut for clarity
        { gain: 2.0, q: 1.2 },    // 800Hz guitar presence
        // ... 8 bands total
    ],
    compressor: { threshold: -18, ratio: 4, attack: 0.01, release: 0.2 },
    limiter: { ceiling: -0.5, release: 0.02 },
    stereoWidth: 130,
    masterGain: 1
}
```

### **Custom Preset Storage**
User presets are saved to `localStorage` for persistence across sessions.

## 📖 Audio Mastering Theory

### **Genre-Specific Characteristics**

**Rock/Metal**: Emphasize midrange for guitar clarity, control low-end muddiness, enhance presence frequencies (800Hz-1.6kHz) for energy.

**Pop**: Bright, polished sound with controlled dynamics. Boost high frequencies for radio-ready sparkle, tight compression for consistency.

**Hip-Hop**: Deep sub-bass emphasis (40-80Hz), crisp percussion in high frequencies, vocal prominence in upper mids.

**Electronic**: Maximum impact with surgical low-end control, bright highs for synthesis clarity, heavy limiting for loudness.

**Jazz/Classical**: Preserve natural dynamics, subtle enhancement only, maintain instrument timbre and spatial relationships.

**Blues/Acoustic**: Warm midrange emphasis, natural compression, preserve instrument character and playing dynamics.

### **Frequency Ranges**
- **Sub-bass (20-60Hz)**: Foundation, power
- **Bass (60-250Hz)**: Warmth, body, thickness
- **Low-mids (250-500Hz)**: Muddiness zone, careful cuts
- **Mids (500Hz-2kHz)**: Presence, clarity, vocal range
- **Upper-mids (2-5kHz)**: Definition, articulation
- **Highs (5-10kHz)**: Brightness, sparkle
- **Ultra-highs (10-20kHz)**: Air, shimmer, space

## 🎨 UI Design Philosophy

### **Professional Audio Aesthetic**
- **Dark theme** reduces eye strain during long sessions
- **High contrast** ensures readability in various lighting
- **Rotary knobs** provide familiar tactile metaphor
- **Real-time feedback** shows immediate parameter changes
- **Responsive design** works across desktop screen sizes

### **Color Scheme**
- **Primary**: Dark slate grays for main interface
- **Accent**: Blue (#3b82f6) for active elements and visualizations
- **Text**: Light gray (#f1f5f9) for optimal contrast
- **Success**: Green for export actions
- **Warning**: Red for bypass and critical controls

## 🔬 Research Sources

Genre presets based on analysis of professional mastering techniques from:
- Industry mastering engineers' documented approaches
- Frequency analysis of commercial releases
- Audio engineering textbooks and standards
- Professional mastering chain configurations

## 🤝 Contributing

This is a single-file application for maximum portability. To contribute:

1. **Fork** the repository
2. **Modify** the `index.html` file
3. **Test** thoroughly across different browsers
4. **Submit** a pull request with detailed description

### **Guidelines**
- Maintain single-file architecture
- Follow existing code style and commenting
- Test with various audio formats and genres
- Ensure cross-browser compatibility

## 📝 License

MIT License - Feel free to use, modify, and distribute.

## 🙏 Acknowledgments

- **Web Audio API** developers for powerful browser-based audio processing
- **Tailwind CSS** team for excellent utility-first styling
- **Professional mastering engineers** whose techniques inspired the presets
- **Audio research community** for frequency analysis and mastering standards

---

**Built with ❤️ for the audio community**

*Professional mastering tools should be accessible to everyone, everywhere.*
