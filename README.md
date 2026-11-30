# Muhammad Sharique — Portfolio Website

A personal portfolio website showcasing my background in software engineering, AI, machine learning, data science, and development through selected projects, experience, skills, certifications, and contact information.

## Live Website

- **Portfolio:** Add your Vercel deployment URL here after deploying
- **Repository:** https://github.com/MuhammadShariquee/Portfolio-Website

## Overview

This portfolio is designed as a personal digital space to present my work, technical interests, experience, and ongoing development journey. The website uses a dark visual direction with a minimal color palette, custom branding, interactive elements, and a 3D hero experience.

## Features

- Responsive layout for desktop, tablet, and mobile screens
- Custom hero section with 3D visual artwork
- Intro/loading experience and navigation
- About and professional background
- Experience and technical skills
- Certifications
- Project showcases with locally stored project screenshots
- Expandable project case-study details
- Full-resolution project screenshot inspection through a lightbox
- CV selection modal with separate AI/ML and Data Science CVs
- CV viewing and download options
- Contact section and social links
- Custom logo, favicon, and web app manifest
- Responsive mobile navigation
- Motion and interactive visual details

## Featured Projects

### ParhLo — AI Study Assistant

An AI-powered study assistant designed around PDF-based learning. It supports document-based question answering and study workflows, with features such as notes, exam-oriented content, and multilingual interaction.

### SHAX — AI Spam Detector

An AI-powered spam detection project focused on classifying suspicious messages. The project uses a fine-tuned DistilBERT model and presents the detection result through a web interface.

### KhataFlow AI — Intelligent Digital Ledger

A digital bookkeeping concept for small retailers in Pakistan. It explores natural-language transaction entry for shop records, including Roman Urdu, Urdu, and mixed-language inputs.

### AgentWeather — Weather Prediction

A weather and environmental prediction project focused on forecast information and related environmental indicators. The portfolio showcase presents the project interface without claiming unverified model performance results.

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Three.js for the 3D hero experience
- Google Fonts
- Responsive CSS layouts and media queries
- Native HTML dialog elements for modal/lightbox interactions

The portfolio is a static website and does not require a frontend framework or build step.

## Project Structure

```text
Portfolio-Website/
├── index.html
├── logo.png
├── cv/
│   ├── AI/ML CV
│   └── Data Science CV
├── Project-SS/
│   ├── AgentWeather.png
│   ├── KhataFLowAI.png
│   ├── Parhlo.png
│   └── Shax.png
├── favicon.ico
├── favicon-16.png
├── favicon-32.png
├── favicon-48.png
├── apple-touch-icon.png
├── icon-192.png
├── icon-512.png
└── site.webmanifest
```

## Run Locally

No installation or build process is required.

Clone the repository:

```bash
git clone https://github.com/MuhammadShariquee/Portfolio-Website.git
cd Portfolio-Website
```

Start a local server using Python:

```bash
python -m http.server 8765
```

Then open:

```text
http://localhost:8765
```

You can also open `index.html` directly in a browser, though using a local server is recommended for testing.

## Deployment on Vercel

This project can be deployed as a static website through Vercel.

1. Sign in to [Vercel](https://vercel.com/).
2. Select **Add New → Project**.
3. Import `MuhammadShariquee/Portfolio-Website` from GitHub.
4. Configure the project as a static site:
   - **Framework Preset:** Other
   - **Build Command:** Leave empty
   - **Output Directory:** Leave empty or use the project root (`.`), if prompted
   - **Install Command:** Leave empty
5. Deploy the project.
6. Once deployment completes, open the generated URL and test the website.
7. Add the final deployed URL to the Live Website section above.

Because this is a static HTML website, no framework build or package installation is needed. Vercel can serve the files directly from the repository root.

## Visual QA

The project was tested locally using a browser-based visual QA pass at the following viewport sizes:

- Desktop: 1440 × 900
- Tablet: 768 × 1024
- Mobile: 390 × 844

The QA pass checked image loading, browser console/request errors, responsive overflow, and key interactions including the project screenshot lightbox, expandable case studies, CV modal, and mobile navigation.

## Contact

- GitHub: [MuhammadShariquee](https://github.com/MuhammadShariquee)


Currently its not a perfect one in progress

For other contact and social links, visit the portfolio website.

---

Built and maintained by Muhammad Sharique.
