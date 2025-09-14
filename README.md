# Mapsscraper - Google Maps Scraper

A Chrome extension for scraping data from Google Maps efficiently and easily.

## 📋 Description

Mapsscraper is a powerful Chrome extension that helps you extract data from Google Maps. Get the data you need faster and easier with our Google Maps scraper.

## 🚀 Features

- Extract business information from Google Maps
- Support for multiple Google Maps domains worldwide
- Easy-to-use interface
- Background processing
- Data export capabilities

## 📦 Installation

### From Source

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/mapsscraper.git
   cd mapsscraper
   ```

2. Load the extension in Chrome:
   - Open Chrome and go to `chrome://extensions/`
   - Enable "Developer mode" in the top right
   - Click "Load unpacked" and select the project folder

## 🛠️ Development

### Project Structure

```
├── manifest.json          # Extension manifest
├── background.js          # Service worker
├── content2.js           # Content script
├── popup.html            # Extension popup
├── offscreen.html        # Offscreen document
├── css/                  # Stylesheets
│   ├── global.css
│   └── index.css
└── images/               # Extension icons
    ├── n-16.png
    ├── n-32.png
    ├── n-48.png
    └── n-128.png
```

### Key Files

- `manifest.json`: Extension configuration and permissions
- `background.js`: Background service worker for extension logic
- `content2.js`: Content script injected into Google Maps pages
- `popup.html`: User interface for the extension

## 🔧 Configuration

The extension requires the following permissions:
- `storage`: For saving user data
- `background`: For background processing
- `identity`: For user authentication
- `unlimitedStorage`: For large data storage
- `webRequest`: For network requests
- `offscreen`: For offscreen processing

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For support, email support@mapsscraper.com or visit [mapsscraper.com](https://mapsscraper.com/)

## ⚠️ Disclaimer

This tool is for educational and research purposes only. Please respect Google's Terms of Service and use responsibly.

## 🔄 Version History

- **v3.3**: Current version with improved scraping capabilities
- Previous versions: See git history for details

---

**Author**: Mapsscraper.com  
**Homepage**: [https://mapsscraper.com/](https://mapsscraper.com/)
