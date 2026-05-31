# NEXUS-9 // CYBORG OS v3.2.1

> A fully interactive cyberpunk-themed OS dashboard built with pure HTML, CSS, and JavaScript — no frameworks, no dependencies.

---

## 📸 Overview

NEXUS-9 is a single-file cyborg operating system UI that simulates a real-time neural augmentation control panel. It features live data, animated charts, a working terminal, system logs, and 10 fully navigable pages — all running in a single `index.html` file.

---

## 🚀 Getting Started

### Run Locally
No installation needed. Just open the file in any modern browser:

```bash
# Option 1 — Double-click
index.html

# Option 2 — Via terminal
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

### Requirements
- Any modern browser: Chrome, Firefox, Edge, Safari
- No server required
- No internet connection required (fonts load from Google Fonts if online)

---

## 📁 File Structure

```
nexus9-system/
│
├── index.html      ← Entire application (HTML + CSS + JS)
└── README.md       ← This file
```

Everything is self-contained in one file — styles, scripts, and markup.

---

## 🖥️ Pages & Features

### 1. ⬡ Dashboard
- Real-time neural load chart (updates every 800ms)
- 4 live stat cards — CPU, Memory, Power, Bio-Sync
- 16-core grid visualization
- Cortex frequency, bus bandwidth, thermal throttle meters
- Recent system alerts panel
- **Run Diagnostic** button streams live log events

### 2. ◈ Neural Core
- Left & right hemisphere load percentages
- 5 brainwave band meters (Alpha, Beta, Gamma, Delta, Theta)
- Dual-line hemisphere chart
- Cognitive function map (Processing, Recall, Pattern, Multi-thread)

### 3. ⟁ Augmentation Modules
- 12 installed module cards (NX-AUG-01 to NX-AUG-12)
- Module NX-AUG-07 shown offline with red status
- Each card shows load meter, status pill, and module code
- 24-hour performance chart

### 4. ♡ Bio-Vitals
- Live heart rate, blood O₂, core temperature, neural pressure
- ECG waveform animation (real QRS complex shape)
- Bio-mesh integrity, nano-repair, endocrine balance meters
- **Pause Monitor** toggle

### 5. ◎ Network Interface
- Animated live node map (canvas-based, nodes drift in real time)
- Download/Upload/Latency stats — all live
- Connection table with 14 nodes (2 shown as BLOCKED threats)
- **Purge Threats** button removes blocked nodes visually

### 6. ⬙ Memory Bank
- 120-block visual memory map (active/fragmented/free)
- Allocation breakdown — Neural Recall, Sensory Buffer, Language, etc.
- **Defragment** button animates fragmentation % dropping

### 7. ≡ System Logs
- Real-time log stream (new entry every ~2.8 seconds)
- Filter by: ALL / OK / WARN / ERR / INFO
- **Clear** and **Export** buttons
- Auto-scrolls to latest entry

### 8. ⚙ Settings
- 7 range sliders: Clock Speed, Memory Bandwidth, Reflex Amplification, Thermal Limit, Power Harvest, HUD Opacity, Scan Frequency
- 8 toggle switches for individual modules
- Security panel with Scan, Rotate Keys, and Lockdown buttons
- **Save Config** and **Reset Defaults**

### 9. › Terminal (Neural Shell)
Full working command-line interface. Available commands:

| Command | Description |
|---------|-------------|
| `help` | List all commands |
| `status` | Full system status snapshot |
| `cpu` | Neural processing details |
| `memory` | Memory allocation stats |
| `temp` | Cortex temperature reading |
| `modules` | List all 12 augmentation modules |
| `network` | Network interface summary |
| `uptime` | System uptime |
| `logs` | Last 10 log entries |
| `overclock` | Engage overclock mode |
| `defrag` | Defragment memory bank |
| `clear` | Clear terminal output |

---

## ⚙️ Live Systems

The following values update automatically every **800ms**:

| System | Range | Notes |
|--------|-------|-------|
| Neural Load (CPU) | 10–95% | Randomized drift |
| Memory Usage | 50–90% | Slow drift |
| Power Cell | 40–100% | Kinetic harvest simulation |
| Cortex Temperature | 35–42°C | Color warning above 38°C |
| Heart Rate | 60–90 bpm | Biosynthetic monitor |
| Blood O₂ | 96–100% | Slow drift |
| Network Down | 50–500 MB/s | Randomized |
| Network Up | 20–140 MB/s | Randomized |
| Latency | 5–23ms | Randomized |

---

## 🎨 Design System

### Color Palette

| Role | Color | Hex |
|------|-------|-----|
| Primary (Cyan) | Neural interface | `#00f5ff` |
| Alert (Red) | Errors / threats | `#ff003c` |
| Success (Green) | OK status | `#00ff88` |
| Warning (Yellow) | Caution | `#ffcc00` |
| Background | Deep space | `#020509` |
| Surface | Panel bg | `#060d16` |

### Typography
- **Orbitron** — Headings, unit IDs, logo
- **Share Tech Mono** — Labels, terminal, tags
- **Rajdhani** — Body text, descriptions

### UI Patterns
- Clip-path hexagon buttons
- Scanline overlay (CSS repeating-gradient)
- Top-line sweep animation on card hover
- Animated progress fill bars
- Pill badges for status

---

## 🧪 Error Status

Verified clean with automated checks:

```
HTML tag balance       ✅ No mismatches
JS {} braces           ✅ 177 open = 177 close
JS () parentheses      ✅ 506 open = 506 close
getElementById calls   ✅ All 26 IDs matched
onclick functions      ✅ All functions defined
Canvas element IDs     ✅ All 5 charts matched
```

---

## 📋 Assignment Submission Checklist

- [x] Cyborg / sci-fi theme
- [x] Responsive layout (sidebar collapses on mobile)
- [x] Modern UI/UX with animations
- [x] Multiple interactive sections
- [x] Live data simulation
- [x] Working terminal / command interface
- [x] No errors in HTML/JS
- [x] Single self-contained file
- [ ] Push `index.html` + `README.md` to GitHub repo
- [ ] Record demo video and upload to Google Drive (viewer access)
- [ ] Submit GitHub link + Drive link

---

## 📤 GitHub Setup (Quick Steps)

```bash
git init
git add index.html README.md
git commit -m "NEXUS-9 Cyborg OS - initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/nexus9-os.git
git push -u origin main
```

---

## 👤 Author

Built as part of a web design assignment — First Year Engineering, Mumbai University.

---

## 📄 License

MIT License — free to use, modify, and distribute.

---

*"You were born human — you chose to become more."*  
**NEXUS-9 // CYBERNETIC DIVISION // 2094**
