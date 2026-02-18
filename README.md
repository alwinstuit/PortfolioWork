# Portfolio Website

A clean, compact portfolio website showcasing design work.

## Files to Upload to GitHub

1. **index.html** - Main portfolio file (copy of compact.html)
2. **images/** - All image folders (infographics/, email/)
3. **README.md** - This file

## Quick GitHub Pages Setup

1. Create a new repository on GitHub
2. Upload all files (including images folder)
3. Go to Settings → Pages
4. Select "Deploy from a branch"
5. Choose "main" branch and "/root" folder
6. Click Save

Your site will be live at: `https://yourusername.github.io/repository-name`

## Portfolio Sections

- **Infographics** - 9 infographic designs
- **CRO UX/UI** - Figma designs and Google Drive files
- **Email Design** - Email template designs  
- **Style guides** - Branding style guides
- **Case study** - Design case study

## Features

- Responsive design
- Modern Inter font
- Hover effects on buttons
- FontAwesome icons
- Clean, compact layout
- No images, just buttons for sections
- **Lightbox functionality** for detailed image viewing
- **Customizable titles and descriptions**

## How to Add Your Work

### File Structure

```
portfolio/
├── images/
│   ├── project1.jpg          # General graphic design work
│   ├── project2.jpg
│   ├── cro/                  # CRO before/after images
│   │   ├── before-cta1.jpg
│   │   ├── after-cta1.jpg
│   │   ├── before-cta2.jpg
│   │   └── after-cta2.jpg
│   ├── infographics/         # Infographic designs
│   │   ├── info1.jpg
│   │   ├── info2.jpg
│   │   └── info3.jpg
│   └── email/                # Email designs
│       ├── newsletter1.jpg
│       ├── promotional1.jpg
│       └── transactional1.jpg
├── index.html
├── style.css
├── script.js
├── portfolio.json
└── README.md
```

### Method 1: Simple Image Upload (Easiest)

1. **Graphic Design**: Place images in `images/` folder as `project1.jpg`, `project2.jpg`, etc.
2. **CRO Work**: Place before/after pairs in `images/cro/` folder
3. **Infographics**: Place images in `images/infographics/` folder  
4. **Email Design**: Place images in `images/email/` folder

### Method 2: Custom Portfolio (Recommended)

Edit `portfolio.json` to customize titles, descriptions, and file paths:

```json
{
    "graphic_design": [
        {
            "filename": "project1.jpg",
            "title": "Your Custom Title",
            "description": "Your project description here"
        }
    ],
    "cro_work": [
        {
            "title": "E-commerce CTA Optimization",
            "description": "Improved conversion rates",
            "before_image": "cro/before-cta1.jpg",
            "after_image": "cro/after-cta1.jpg",
            "improvement": "+45% conversion rate",
            "details": "Changed button color and copy"
        }
    ],
    "infographics": [
        {
            "filename": "infographics/info1.jpg",
            "title": "Annual Report",
            "description": "Data visualization for annual report"
        }
    ],
    "email_design": [
        {
            "filename": "email/newsletter1.jpg",
            "title": "Monthly Newsletter",
            "description": "Responsive email template"
        }
    ]
}
```

## Portfolio Sections

### 1. Graphic Design
General graphic design work including logos, branding, posters, packaging, etc.

### 2. CRO Work
Before/after comparisons of conversion rate optimization projects. Shows:
- Side-by-side image comparison
- Improvement metrics
- Project details and results

### 3. Infographics
Data visualization and informational graphics.

### 4. Email Design
Email marketing templates and campaigns.

## Customization

### Change Your Name and Title

Edit `index.html` and update these lines:

```html
<h1 class="name">Your Name</h1>
<p class="title">Graphic Designer</p>
```

### Add More Projects

Simply add more entries to the relevant arrays in `portfolio.json` or place more images in the appropriate folders.

### Image Recommendations

- **Size**: 1200-1600px width for best quality
- **Format**: JPG for photos, PNG for graphics with transparency
- **File size**: Keep under 500KB for fast loading
- **CRO images**: Maintain consistent dimensions for before/after comparison

## Deployment

This is a static website that can be deployed anywhere:

- **GitHub Pages** (free)
- **Netlify** (free)
- **Vercel** (free)
- Any web hosting service

## Browser Support

- Chrome/Chromium 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## License

Feel free to use and modify this portfolio template for your own projects.
