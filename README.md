# WABACK - Wayback URLs Finder

A Chrome browser extension that helps you discover archived URLs from the Internet Archive's Wayback Machine with multiple search modes for reconnaissance and historical website analysis.

## Features

- **Main Domain URLs**: Search all archived pages from a specific domain (`domain.com/*`)
- **Wildcard Domain URLs**: Search across all subdomains and paths (`*.domain.com/*`)
- **Specific Path URLs**: Find archived versions of a specific URL
- **Sensitive Extensions**: Discover archived files with potentially sensitive file extensions (.sql, .env, .bak, .log, .config, and more)

### Key Highlights

- Automatically extracts the current tab's URL
- Smart URL validation with automatic protocol addition
- Modern dark-themed UI with animated background
- Loading states and toast notifications
- One-click search with results in a new tab
- Manifest V3 compliant

## Installation

### From Chrome Web Store

*Coming soon...*

### Manual Installation (Developer Mode)

1. Clone or download this repository:
   ```bash
   git clone https://github.com/bl4048881111/wabackurl.git
   ```

2. Open Chrome and navigate to `chrome://extensions/`

3. Enable "Developer mode" (toggle in the top right)

4. Click "Load unpacked"

5. Select the `WABACK` folder

6. The extension icon should now appear in your toolbar

## Usage

1. Click the extension icon in your Chrome toolbar
2. The current tab's URL will be automatically populated in the input field
3. Choose one of the four search modes:
   - **Main Domain URLs**: Searches `domain.com/*`
   - **Wildcard Domain URLs**: Searches `*.domain.com/*`
   - **Specific Path URLs**: Searches the exact URL
   - **Sensitive Extensions**: Searches for specific file types
4. Results open in a new tab with the Wayback Machine CDX API response

## Technologies Used

- **HTML5/CSS3**: Modern, responsive UI
- **Vanilla JavaScript**: Core functionality
- **Chrome Extension APIs**: Manifest V3
- **Wayback Machine CDX API**: Internet Archive data source
- **Google Fonts**: Space Grotesk font
- **FontAwesome**: Icons

## Project Structure

```
WABACK/
├── manifest.json       # Extension configuration
├── popup.html          # User interface
├── popup.js            # Core functionality
├── icon.png            # Extension icon
├── LICENSE             # MIT License
└── README.md           # This file
```

## Development

This extension requires no build process or dependencies. To modify:

1. Edit the source files directly
2. Reload the extension in `chrome://extensions/`
3. Test changes by clicking the extension icon

### Key Files

- **manifest.json**: Extension metadata and permissions
- **popup.html**: UI structure and embedded styles
- **popup.js**: Event handlers and Wayback Machine API integration

## Use Cases

- **Security Research**: Find archived versions of websites that may contain sensitive information
- **OSINT**: Open-source intelligence gathering
- **Web Development**: Historical website analysis
- **Digital Archaeology**: Explore how websites evolved over time

## Permissions

This extension requires minimal permissions:
- `activeTab`: To read the current tab's URL (only when you click the extension icon)

## API Reference

The extension uses the [Internet Archive CDX API](https://archive.org/help/wayback_api.php) to query archived URLs:

```
https://web.archive.org/cdx/search/cdx?url={url}&matchType={type}&output=json&fl=original&collapse=urlkey
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author

**BL404** - [BL404](https://bl404.com)

## Acknowledgments

- [Internet Archive](https://archive.org/) for providing the Wayback Machine API
- Built for security researchers, developers, and digital archivists

## Disclaimer

This tool is intended for legitimate security research, educational purposes, and archival analysis. Users are responsible for ensuring their use complies with applicable laws and the Internet Archive's terms of service.

---

Made with by BL404 | 2025
