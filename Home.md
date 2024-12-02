# Social Media Downloader Wiki  

Welcome to the **Social Media Downloader** Wiki! This guide will help you understand how to install, configure, and use the tool effectively. It also includes developer and contributor guidelines to enhance and expand the project.  

---

## Introduction  

**Social Media Downloader** is a robust tool that allows you to download videos and posts from popular platforms like YouTube, TikTok, Instagram, and Facebook. The tool provides a command-line interface for both Windows and Linux, making it versatile and efficient.  

⚠️ **Disclaimer**: This tool is for **personal use only**. Downloading content without permission may violate copyright laws. Use responsibly.  

---

## For Users  

### Installation  

#### 1. Install via PyPI (Recommended)  
Make sure Python 3.7+ is installed. Run:  
```bash
pip install social-media-downloader
```  

#### 2. Download Windows Executable  
1. Visit the [Latest Releases](https://github.com/nayandas69/Social-Media-Downloader/releases/latest).  
2. Download the `.exe` file.  
3. Run the file directly via Command Prompt or double-click to launch.  

#### 3. Download Linux Binary  
1. Visit the [Latest Releases](https://github.com/nayandas69/Social-Media-Downloader/releases/latest).  
2. Extract the downloaded file:  
   ```bash
   unzip SocialMediaDownloader_latest_Linux.zip
   ```  
   or  
   ```bash
   tar -xzvf SocialMediaDownloader_latest_Linux.tar.gz
   ```  
3. Run the binary:  
   ```bash
   ./SocialMediaDownloader_latest
   ```  

#### FFmpeg Installation  
**FFmpeg** is required for audio and video processing.  

- **Linux**:  
  ```bash
  sudo apt install ffmpeg
  ```  

- **Windows**: Download from [FFmpeg.org](https://ffmpeg.org/) and add it to your PATH.  

---

### Usage  

Run the tool from your terminal or command prompt:  
```bash
social-media-downloader
```  

Or, on Windows:  
```bash
SocialMediaDownloader_latest.exe
```  

Follow the prompts to:  
1. Download videos/posts by entering their URLs.  
2. Select the desired format (e.g., video, audio).  
3. Save files to your configured directory.  

#### Batch Downloads  
Prepare a `.txt` file with URLs (one per line). Run the tool, choose **Batch Download**, and provide the file path.  

#### Logs and History  
- Download logs: Stored in `downloader.log`.  
- Download history: Stored in `download_history.csv`.  

---

### Configuration  

#### config.json  

The `config.json` file controls the default behavior of the downloader. It is created automatically during the first run.  

##### Example config.json:  
```json
{
    "default_format": "show_all",
    "download_directory": "media",
    "history_file": "download_history.csv"
}
```  

- **`default_format`**:  
  - `"show_all"`: Lets you select the format each time.  
  - `"mp3"`: Downloads the best audio format and converts it to MP3.  
  - `"best_video"`: Downloads the best video and audio formats automatically.  

- **`download_directory`**:  
  Path where downloads are saved. Default is the `media` folder.  

- **`history_file`**:  
  File where download history is stored.  

#### How to Edit config.json  
1. Locate the `config.json` file in the tool's directory.  
2. Open it in a text editor.  
3. Modify the values as needed:  
   - Change the download directory:  
     ```json
     "download_directory": "C:/Downloads"
     ```  
   - Set a default format, e.g., MP3:  
     ```json
     "default_format": "mp3"
     ```  
4. Save changes and restart the tool.  

---

## For Developers  

### Prerequisites  
- Python 3.7+  
- Virtual environment (recommended)  
- FFmpeg installed  

### Setup  

Clone the repository:  
```bash
git clone https://github.com/nayandas69/Social-Media-Downloader.git
cd Social-Media-Downloader
```  

Install dependencies:  
```bash
pip install -r requirements.txt
```  

Run the tool locally:  
```bash
python downloader.py
```    

---

### Adding Features  

1. Fork the repository.  
2. Create a new branch for your feature:  
   ```bash
   git checkout -b feature-name
   ```  
3. Add your changes and test thoroughly.  
4. Submit a pull request to the `main` branch.  

---

## For Contributors  

### Contribution Guidelines  

1. Adhere to the existing coding style and structure.  
2. Ensure the tool remains user-friendly.  
3. Update documentation for any new features.  

### Feature Suggestions  

Have ideas to improve the tool?  
- Open an issue on [GitHub Issues](https://github.com/nayandas69/Social-Media-Downloader/issues).  
- Tag your issue as **enhancement** or **feature request**.  

---

### Support  

Need help? Contact us!  

- **Author**: Nayan Das  
- **Email**: [nayanchandradas@hotmail.com](mailto:nayanchandradas@hotmail.com)  
- **Website**: [Social Portal](https://socialportal.nayanchandradas.com)
- **GitHub Issues**: [Report Issues](https://github.com/nayandas69/Social-Media-Downloader/issues)

---

**Enjoy using Social Media Downloader!** 🚀