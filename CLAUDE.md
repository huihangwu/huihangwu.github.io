# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-page personal portfolio website for WHH, a Finance Master's student at Shanghai University of Finance and Economics (SUFE) specializing in Quantitative Finance.

## Architecture

- **Single HTML file**: `index.html` contains all content and embedded CSS
- **No build process**: The file can be opened directly in a browser
- **No external dependencies** (except Google Fonts loaded via CDN)

## Design System

The site uses a dark theme with gold accents:

```css
--bg-primary: #0a0a0c      /* Main background */
--bg-secondary: #141418    /* Secondary background */
--bg-card: #1a1a1f         /* Card background */
--text-primary: #f5f5f5    /* Primary text */
--text-secondary: #9a9a9f  /* Secondary text */
--accent: #c9a962          /* Gold accent */
```

Typography uses:
- **Cormorant Garamond** (serif) - headings, numbers, logo
- **Jost** (sans-serif) - body text

## Content Structure

Sections (in order):
1. **Hero** - Name, title, CTA buttons
2. **About** (id="about") - Introduction + contact info card
3. **Education** (id="education") - SUFE degree details
4. **Experience** (id="experience") - Internship timeline
5. **Skills** (id="skills") - Three-column skill cards
6. **Contact** (id="contact") - Contact links

## Language

The site content is in **Simplified Chinese**. When editing content, maintain Chinese language.

## Editing Guidelines

- All styles are in the `<style>` block within `<head>`
- Changes can be previewed by opening `index.html` in a browser
- No build commands needed - save and refresh
