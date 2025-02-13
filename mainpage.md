# 📚 Welcome to the Social Media Downloader Wiki! 🚀

This is your **one-stop documentation hub** for using and contributing to the **Social Media Downloader** project. Whether you're a **user** or a **developer**, you'll find everything you need right here. 🔥

---

## 📌 Table of Contents

### 💡 [Introduction](#-introduction)
- What is this tool?
- Why use it?
- Features at a glance

### 🔧 [Installation Guide](#-installation-guide)
- Installing via Python (pip)
- Windows EXE & Linux setup
- Dependencies

### 🚀 [Usage](#-usage)
- Quick start guide
- Batch downloads
- Advanced options
- Downloading specific formats

### ⚙️ [Configuration](#-configuration)
- Default settings & customization
- Changing download directory
- Format selection
- Enabling logging & debug mode

### 💻 [Developer Guide](#-developer-guide)
- Cloning & setting up the project
- Contributing to the repo
- Building your own executable
- Running tests & debugging

### ❓ [FAQ & Troubleshooting](#-faq--troubleshooting)
- Common issues & fixes
- Feature requests
- Where to get help
- Updating & maintaining the tool

### ⚖️ [Legal & Ethics](#-legal--ethics)
- What’s allowed & what’s not
- Compliance with platform rules
- Responsible use

---
![](https://github.com/nayandas69/Social-Media-Downloader/blob/main/assets/Demo.png?raw=true)
## 💡 Introduction

**Social Media Downloader** is an open-source CLI tool for downloading videos from **YouTube, TikTok, Instagram, and Facebook**. It's designed to be **fast, user-friendly, and multi-platform**. 🔥

### 🌟 Why Use It?
✅ Simple & lightweight – just run a command and get your video 🎥  
✅ Supports multiple platforms – YouTube, TikTok, Instagram, Facebook 🔄  
✅ Choose your format – MP4, MP3, HD, and more! 🎵  
✅ Free, open-source & constantly improving! 🛠️  
✅ Batch download support – Download multiple videos at once 🎞️
✅ Regular updates & active community support! 🌍

---

## 🔧 Installation Guide

### 🐍 **For Python Users**
```sh
pip install social-media-downloader
```
💡 Run `social-media-downloader` from the terminal to start using it!

### 🖥️ **Windows EXE (No Python Needed)**
- Download the latest EXE from [GitHub Releases](https://github.com/nayandas69/Social-Media-Downloader/releases)
- **Double-click & run!** No setup needed.

### 🐧 **Linux Setup**
```sh
sudo chmod +x social-media-downloader
./social-media-downloader
```

📢 **Note:** Ensure **FFmpeg** is installed for full functionality!

---

## 🚀 Usage

### ✨ Quick Start
```sh
social-media-downloader <video_url>
```
💡 Just paste a link & follow on-screen prompts!

### 📂 Batch Download
```sh
social-media-downloader --batch urls.txt
```
_Add multiple links in a text file and download all at once!_

### 🎯 Advanced Options
```sh
social-media-downloader --format best
```
💡 Select a **specific format**, enable **debugging**, or apply **custom configurations**.

### 🔍 Downloading Specific Formats
To download only **audio**:
```sh
social-media-downloader --format mp3 <video_url>
```
To download **HD videos**:
```sh
social-media-downloader --format bestvideo <video_url>
```

---

## ⚙️ Configuration

You can customize settings in `config.json`. Default options include:
- **Download directory** (`media/` by default)
- **MP3 Quality** (`192kbps` default)
- **History tracking** (enabled by default)
- **Enable logging** (`True` for debugging issues)

_Edit `config.json` to tweak these settings._

---

## 💻 Developer Guide

### 🔗 Clone & Run Locally
```sh
git clone https://github.com/nayandas69/Social-Media-Downloader.git
cd Social-Media-Downloader
pip install -r requirements.txt
python downloader.py
```

### 🔧 Build EXE/Linux Binary
```sh
pyinstaller --onefile downloader.py  # Windows or `python -m PyInstaller --onefile --icon=assets/logo.ico downloader.py`
chmod +x downloader && ./downloader  # Linux
```

### 🛠 Running Tests & Debugging
```sh
pytest  # Run unit tests
python downloader.py --debug  # Enable debug mode
```

_Ready to contribute? Open a PR! 🤝_

---

## ❓ FAQ & Troubleshooting

### ❔ **Why is my download failing?**
- Ensure your URL is **public** and not restricted.
- Check your **internet connection**.
- Install **FFmpeg** for full functionality.
- Run with `--debug` mode to get detailed error logs.

### ❔ **Can I download private videos?**
🚫 No. This tool **only supports public content**.

### ❔ **How do I update the tool?**
```sh
pip install --upgrade social-media-downloader
```

### ❔ **Where can I request a new feature?**
Drop a request on the [GitHub Issues Page](https://github.com/nayandas69/Social-Media-Downloader/issues)!

---

## ⚖️ Legal & Ethics

🚨 **This tool is for personal use only.** Do NOT:
- Download **copyrighted or private content**.
- Repost videos **without credit**.
- Violate **YouTube, Instagram, Facebook, or TikTok’s** policies.

💀 **Use responsibly! Not our fault if you break rules.**

---

## 🎉 Thank You for Using Social Media Downloader!
💙 **Made with love by Nayan Das & the open-source community.**
📢 Need help? Join our [Discord](https://discord.gg/skHyssu)! 🚀

