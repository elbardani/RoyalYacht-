# VESSURA - Premium Boat Manufacturer Website

A complete multi-page website for VESSURA boat manufacturer, built as a single-file SPA (Single Page Application) with hash-based routing.

## How to Open in VS Code

1. **Open VS Code**
2. Go to **File → Open Folder...** (or press `Ctrl+K Ctrl+O`)
3. Select the `vessura-website` folder
4. Click on `index.html` to view and edit the code

## How to Preview

### Option 1: Live Server Extension (Recommended)
- Install the **Live Server** extension in VS Code (by Ritwick Dey)
- Right-click `index.html` → **Open with Live Server**
- The site will open in your browser with auto-reload on save

### Option 2: Direct Open
- Simply double-click `index.html` to open it in your browser
- Works fully offline (only images load from picsum.photos CDN)

## Pages Included (11 pages total)

| Page | Hash Route | Description |
|------|-----------|-------------|
| Home | `#home` | Landing page with hero, features, models preview, stats |
| About Us | `#about` | Company story, values, why choose us |
| Models | `#models` | All boat models overview with large cards |
| 30ft Boat | `#model-30ft` | Flagship model detail page with specs, design gallery, features |
| 25ft Boat | `#model-25ft` | Mid-size model detail page |
| 22ft Boat | `#model-22ft` | Compact model detail page |
| Custom Built | `#model-custom` | Bespoke custom build service page |
| Gallery | `#gallery` | Photo grid with masonry layout |
| Customization | `#customization` | Build process & customization options |
| News | `#news` | Blog/news articles grid |
| Contact Us | `#contact` | Contact form, info, and WhatsApp button |

## Tech Stack

- **HTML5** - Semantic markup
- **Tailwind CSS** (CDN) - Utility-first styling
- **Font Awesome 6.4** - Icons
- **Vanilla JavaScript** - Hash-based SPA routing
- **picsum.photos** - Placeholder images (replace with real photos)

## Customization Guide

### Change Colors
Edit the `tailwind.config` section in the `<head>`:
```js
colors: {
    navy: { 900: '#061a30', 800: '#0a2540', ... },
    gold: { 500: '#c9a962', ... },
    whatsapp: '#25D366',
}
```

### Change WhatsApp Number
Find and replace `8615507918243` throughout the file (appears in: contact page, footer, WhatsApp CTA).

### Replace Images
Replace `https://picsum.photos/seed/XXX/...` URLs with your actual boat photo URLs.

### Add/Edit Pages
1. Add a new `<section id="page-NAME" class="page-section">` in the `<main>` area
2. Add the page name to the `pages` array in the JavaScript router
3. Add a nav link in the header with `data-page="NAME"` and `href="#NAME"`

## File Structure

```
vessura-website/
├── index.html      # Main file (entire website)
└── README.md       # This file
```

Everything is contained in a single `index.html` file for simplicity. All CSS (Tailwind via CDN), JavaScript routing, and page content are in this one file.
