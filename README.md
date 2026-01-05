# 🚦 Smart Traffic Control System (AI-Powered)

[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-blue.svg)](https://github.com/)
[![Platform: Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://github.com/)
[![Aesthetic: Premium](https://img.shields.io/badge/Aesthetic-Premium-gold.svg)](https://github.com/)

A modular, intelligent, and visually stunning 3D Traffic Simulation designed for national-level competitions. This system uses real-time density-based AI to optimize traffic flow, emergency priority handling, and intelligent pedestrian logic.

## 🌟 Key Innovations
- **Priority Density AI**: Calculates signal timing dynamically based on vehicle counts.
- **Absolute Emergency Override**: Immediate green-light response for ambulances.
- **Intelligent Pedestrians**: Stickman characters with clothing and signal-aware crossing AI.
- **Environmental Adaptive**: Features Night, Rain, Rush Hour, and Power Outage modes.
- **Ultra Performance**: Renders thousands of 3D objects at 60 FPS using Geometry Instancing.

## 📁 Repository Contents
- **`TrafficSystem3D.html`**: The main high-performance 3D engine (Three.js).
- **`DesktopLauncher.py`**: A professional PyQt5 wrapper for the Desktop EXE version.
- **`main.py`**: The entry point for the native Android APK version.
- **`buildozer.spec`**: Configuration for Android builds.
- **`COMPETITION_GUIDE.md`**: Presentation script and technical Q&A preparation.

## 🚀 Installation & Usage

### 💻 Desktop (Windows)
1. Install requirements: `pip install PyQt5 PyQtWebEngine pyinstaller`
2. Run the build script: `BUILD_AWARD_WINNING_EXE.bat`
3. Launch `TRAFFIC_CONTROL_SYSTEM_DESKTOP.exe` from the folder.

### 📱 Mobile (Android)
1. Follow the steps in [APK_BUILD_GUIDE.md](./APK_BUILD_GUIDE.md).
2. Install the generated APK on your Android device.

## 🛠️ Built With
- **Engine**: Three.js (WebGL)
- **GUI Framework**: HTML5/Vanilla CSS (Responsive)
- **Wrappers**: PyQt5 (PC) & Kivy/PyJnius (Android)

---
*Created for the Sigma Web Development Showcase. Built by Antigravity AI.*
