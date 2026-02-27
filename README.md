# Silver (Amos Mokua) - Interactive Portfolio

A high-end, interactive web portfolio for a beginner frontend developer and aspiring graphic designer.

## Features

✨ **Interactive Web Portfolio**
- Modern, minimalistic design with smooth animations
- Responsive layout that works on all devices
- Clickable links to projects, GitHub repos, and live demos
- QR code for easy portfolio sharing
- Smooth scroll navigation

📄 **PDF Export**
- Export to PDF directly from the browser
- Multi-page professional PDF version
- Print-optimized styling

## Files

- **index.html** - Main portfolio page (interactive web version)
- **portfolio.css** - Modern styling with animations and gradients
- **portfolio.js** - Interactive features and PDF export
- **Silver_Portfolio_Web.pdf** - Generated PDF version
- **generate_pdf_web.py** - Script to regenerate PDF from HTML

## Usage

### View Interactive Portfolio

Simply open `index.html` in your web browser:

```bash
# On Linux/Mac
xdg-open index.html
# or
open index.html

# Or double-click the file in your file manager
```

### Export to PDF

**Option 1: From Browser**
1. Open `index.html` in your browser
2. Click the "Export PDF" button in the bottom-right corner
3. The PDF will be downloaded automatically

**Option 2: Command Line**
```bash
python3 generate_pdf_web.py
```

This generates `Silver_Portfolio_Web.pdf` using Chrome headless.

## Portfolio Sections

### 1. Hero / Introduction
- Name and role
- Tagline: "Turning ideas into clean, functional designs."
- Personal logo/initials (SM)
- Mini bio
- Clickable email and LinkedIn links

### 2. Projects Section
5 featured projects, each with:
- Project title and type
- Tools used
- 2-3 gradient mockup placeholders
- Key takeaway
- Clickable links to GitHub and live demos

### 3. Skills & Tools
- Visual icons for all tools
- Clickable links to view projects
- Hover animations

### 4. Contact Section
- Email (clickable)
- Phone (clickable)
- LinkedIn (clickable)
- QR code for easy sharing

## Design Features

- **Color Scheme**: Neutral and blue gradients
- **Typography**: Inter font family for modern readability
- **Animations**: Smooth fade-in and hover effects
- **Layout**: Clean, balanced, professional
- **Interactive Elements**: Hover states, smooth scrolling, clickable links

## Customization

To customize the portfolio:

1. **Update Contact Info**: Edit the contact section in `index.html`
2. **Add Real Project Images**: Replace mockup placeholders with actual screenshots
3. **Update Project Links**: Change GitHub and demo URLs to your actual projects
4. **Modify Colors**: Update CSS variables in `portfolio.css`:
   ```css
   :root {
       --primary-blue: #667eea;
       --secondary-blue: #764ba2;
       /* ... */
   }
   ```

## Browser Compatibility

- Chrome/Edge (recommended)
- Firefox
- Safari
- Modern mobile browsers

## Notes

- The portfolio uses external CDN libraries (QRCode.js, html2pdf.js) - internet connection required for full functionality
- For offline use, download the libraries and update script tags
- PDF export works best in Chrome/Chromium browsers
# Amos-portfolio
