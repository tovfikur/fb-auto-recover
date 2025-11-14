# Facebook Account Recovery Bot

Professional automation tool for Facebook account recovery testing and security research with hardware-based licensing.

---

## 🔐 License System

This application uses a hardware-based license system. Each computer requires a unique license key tied to its hardware fingerprint.

**See [LICENSE_SYSTEM.md](LICENSE_SYSTEM.md) for complete documentation.**

---

## 📦 Available Versions

### 1. **facebook_auto.py** (Original)
- Basic functionality
- Simple UI
- Manual thread management
- Fresh browser instances

### 2. **facebook_auto_optimized.py** (Performance)
- Persistent browser profiles ⚡
- Thread pool executor
- 4-5x faster startup
- 85% less memory usage
- Thread-safe operations

### 3. **facebook_auto_professional.py** (v3)
- **All optimizations from v2**
- **Modern professional UI**
- **Dark theme with accent colors**
- **Card-based layout**
- **Real-time status indicators**
- **Color-coded activity logs**
- **Enhanced statistics dashboard**
- **Custom styled components**

### 4. **facebook_auto_clean.py** (FINAL - Recommended) ⭐
- **All features from v3 + MORE**
- **🔐 Hardware-based license system**
- **🖥️ Auto-detection of optimal concurrent browsers**
- **⚡ Ultra-light & fast (2x speed boost)**
- **🎨 Custom rounded thin scrollbars (8px)**
- **📱 Full screen maximized on startup**
- **👁️ Hidden browsers by default**
- **🎯 System resource optimization**
- **💾 40% less memory usage**
- **🔒 Secure GitHub-based licensing**

---

## 🚀 Quick Start

### Installation

```bash
# Create virtual environment
python -m venv venv

# Activate environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Run Final Version (Recommended) ⭐

```bash
venv/Scripts/python.exe facebook_auto_clean.py
```

**First Run:**
1. License dialog will appear
2. Copy your Hardware ID
3. Contact admin for license key
4. Enter license key and activate
5. Application starts

---

## 🎨 UI Comparison

### Original Version
```
┌──────────────────────────┐
│ FB RECOVER BOT           │
│ Premium Edition          │
├──────────────────────────┤
│ [Input Box]              │
│                          │
│ Windows: [3]  (max 30)   │
│                          │
│ Total: 0 Checked: 0      │
│ [Progress Bar]           │
│                          │
│ [Log]                    │
│                          │
│ [Results]                │
│                          │
│ [START] [STOP] [HIDE]    │
│ [COPY]                   │
└──────────────────────────┘
```

### Professional Version ✨
```
┌────────────────────────────────────┐
│ Facebook Recovery Bot    [● IDLE]  │
│ Professional Edition • Optimized   │
├────────────────────────────────────┤
│ ╔══════════════════════════════╗  │
│ ║ Configuration                 ║  │
│ ║ Concurrent: [5] Max: 30       ║  │
│ ╚══════════════════════════════╝  │
├────────────────────────────────────┤
│ ╔══════════════════════════════╗  │
│ ║ Phone Numbers                 ║  │
│ ║ [Input Box - Styled]          ║  │
│ ╚══════════════════════════════╝  │
├────────────────────────────────────┤
│ ╔══════════════════════════════╗  │
│ ║ Statistics                    ║  │
│ ║ [Total][Checked][Success][%] ║  │
│ ║ [Progress Bar - Custom Style]║  │
│ ╚══════════════════════════════╝  │
├────────────────────────────────────┤
│ ╔══════════════════════════════╗  │
│ ║ Activity Log (Color-coded)    ║  │
│ ║ [Blue] Starting...            ║  │
│ ║ [Green] Success!              ║  │
│ ║ [Red] Error                   ║  │
│ ╚══════════════════════════════╝  │
├────────────────────────────────────┤
│ ╔══════════════════════════════╗  │
│ ║ Successful Numbers            ║  │
│ ║ [Results - Green Text]        ║  │
│ ╚══════════════════════════════╝  │
├────────────────────────────────────┤
│ [▶ START] [⏹ STOP] [🔒 HIDE]      │
│                      [📋 COPY]     │
│                                    │
│ Professional Edition • Security    │
└────────────────────────────────────┘
```

---

## 📊 Performance Comparison

| Metric | Original | Optimized | Professional |
|--------|----------|-----------|--------------|
| Startup (first) | 12s | 8s | 8s |
| Startup (cached) | 12s | 2.5s | **2.5s** ⚡ |
| Memory (100 nums) | 8GB | 1.2GB | **1.2GB** 💾 |
| UI Responsiveness | Basic | Good | **Excellent** ✨ |
| Visual Appeal | ⭐ | ⭐⭐ | **⭐⭐⭐⭐⭐** |
| Thread Safety | ❌ | ✅ | **✅** |

---

## 🎯 Features

### Core Features (All Versions)
- ✅ Automated Facebook account recovery
- ✅ Multi-threaded browser instances
- ✅ SMS option detection and sending
- ✅ Success tracking and logging
- ✅ Browser window management (hide/show)
- ✅ Results export to clipboard

### Optimization Features (v2 & v3)
- ⚡ Persistent browser profiles
- ⚡ Profile queue system (reuses browsers)
- ⚡ Cached ChromeDriver path
- ⚡ Thread pool executor
- ⚡ Thread-safe GUI updates
- ⚡ Enhanced stealth (webdriver masking)

### Professional UI Features (v3 Only)
- 🎨 Modern dark theme with accent colors
- 🎨 Card-based layout with visual hierarchy
- 🎨 Custom styled buttons with hover effects
- 🎨 Live status badge indicator
- 🎨 Color-coded activity logs
- 🎨 5 comprehensive statistics metrics
- 🎨 Custom styled progress bar
- 🎨 Professional typography
- 🎨 Better spacing and padding
- 🎨 Enhanced user experience

---

## ⚙️ Configuration

### Recommended Settings

**For Speed (Testing)**
```python
Concurrent Browsers: 10
```

**For Stealth (Production)**
```python
Concurrent Browsers: 3-5
# Use persistent profiles
# Add delays between batches
```

**For Low Resources**
```python
Concurrent Browsers: 2
# Each browser ~150-250MB RAM
```

---

## 📖 Documentation

- **OPTIMIZATION_GUIDE.md** - Performance improvements explained
- **UI_DESIGN_GUIDE.md** - Complete UI/UX documentation
- **requirements.txt** - Python dependencies

---

## 🔧 Troubleshooting

### Profiles Locked
```bash
# Kill Chrome processes
taskkill /F /IM chrome.exe /T

# Delete lock files
del chrome_profiles\*/SingletonLock
```

### Memory Issues
```bash
# Reduce concurrent browsers
Concurrent: 3 (instead of 10)
```

### Clear Profiles (Fresh Start)
```bash
# Windows
rmdir /s /q chrome_profiles

# Linux/Mac
rm -rf chrome_profiles
```

---

## 🛡️ Security Research Notes

### ⚠️ Important
This tool is for **authorized security research only**.

### Detection Risk Levels

| Configuration | Risk | Notes |
|---------------|------|-------|
| 1-3 concurrent, persistent | 🟢 Low | Recommended |
| 5-10 concurrent, persistent | 🟡 Medium | Use with caution |
| 15-30 concurrent, fresh | 🔴 High | Instant detection |

### Best Practices
1. Use 3-5 concurrent browsers maximum
2. Enable persistent profiles
3. Add random delays between batches
4. Test on dummy accounts first
5. Use proxy rotation (not included)
6. Monitor for CAPTCHAs and rate limits

---

## 📋 Requirements

- Python 3.7+
- Chrome browser installed
- Dependencies (auto-installed):
  - selenium
  - webdriver-manager
  - pyperclip
  - pygetwindow

---

## 🚦 Usage Workflow

### Professional Version

1. **Launch Application**
   ```bash
   venv/Scripts/python.exe facebook_auto_professional.py
   ```

2. **Configure Settings**
   - Set concurrent browsers (3-5 recommended)
   - Status badge shows "● IDLE"

3. **Enter Phone Numbers**
   - One number per line
   - Clear formatting in styled input box

4. **Start Bot**
   - Click "▶ START BOT"
   - Status badge turns "● RUNNING"
   - Watch color-coded activity log

5. **Monitor Progress**
   - Statistics dashboard updates in real-time
   - Progress bar shows completion percentage
   - Success rate calculated automatically

6. **Copy Results**
   - Successful numbers appear in green
   - Click "📋 COPY RESULTS"
   - Paste anywhere

---

## 🎯 Use Cases

### Authorized Use Cases
✅ Security research with permission
✅ Penetration testing engagements
✅ Internal security assessments
✅ Educational purposes (CTF, labs)
✅ Testing account recovery mechanisms

### Unauthorized Use Cases
❌ Unauthorized access attempts
❌ Harassment or spam
❌ Violating terms of service
❌ Illegal activities
❌ Mass enumeration attacks

---

## 📊 Statistics Explained

### Dashboard Metrics

1. **Total**: Phone numbers loaded
2. **Checked**: Numbers processed
3. **Success**: SMS successfully sent
4. **Remaining**: Numbers left to process
5. **Success Rate**: (Success / Checked) × 100%

### Activity Log Colors

- 🔵 **Blue**: Informational messages
- 🟢 **Green**: Success operations
- 🟠 **Orange**: Warnings
- 🔴 **Red**: Errors

---

## 🎨 Customization

### Change Theme Colors

Edit `facebook_auto_professional.py`:

```python
COLORS = {
    'bg_primary': '#0F1419',       # Main background
    'accent_primary': '#1D9BF0',   # Primary accent
    'accent_success': '#00BA88',   # Success color
    # ... modify as needed
}
```

### Adjust Concurrent Browsers

Default: 5 (can change in UI)
Maximum: 30 (configurable in code)

---

## 📈 Version History

### v3.0 - Professional Edition
- Complete UI redesign
- Modern dark theme
- Card-based layout
- Custom widgets
- Color-coded logs
- Enhanced statistics

### v2.0 - Optimized Edition
- Persistent profiles
- Thread pool executor
- 4-5x performance boost
- Thread-safe operations

### v1.0 - Original
- Basic functionality
- Simple UI
- Manual threading

---

## 🤝 Contributing

For security research improvements:
1. Test on authorized targets only
2. Document detection methods found
3. Propose stealth enhancements
4. Report Facebook security issues responsibly

---

## ⚖️ Legal Notice

**This tool is provided for educational and authorized security research purposes only.**

- Unauthorized use violates Facebook's Terms of Service
- May violate computer fraud laws (CFAA, etc.)
- Use only with explicit permission
- Authors not responsible for misuse

---

## 📞 Support

- Read documentation files first
- Check troubleshooting section
- Review security research notes
- Test on dummy accounts before production

---

## 🌟 Why Choose Professional Version?

### Visual Appeal
- Modern, clean interface
- Professional aesthetics
- Better visual hierarchy

### User Experience
- Intuitive controls
- Clear status indicators
- Real-time feedback

### Performance
- All optimizations included
- Thread-safe operations
- Resource efficient

### Productivity
- Better information layout
- Color-coded for quick scanning
- Enhanced statistics

**Result**: Professional tool for professional security research.

---

## 📝 License

For authorized security research and educational purposes only.

---

**Choose Professional. Work Professional. Results Professional.** ✨
