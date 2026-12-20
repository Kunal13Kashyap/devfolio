# Developer Dossier

A responsive personal profile page presenting Kunal Kashyap’s identity, backend engineering focus, skills and social profiles in an editorial-inspired layout.

## Overview

Developer Dossier is a standalone profile-card webpage built around a small portrait, expressive serif typography, restrained grid details and a sage/olive colour palette. It supports light and dark themes and adapts its composition for smaller screens.

## Features

- Responsive editorial layout for desktop, tablet and mobile.
- Light and dark themes with a keyboard-operable toggle.
- Theme preference saved in `localStorage`; system preference is used when no saved preference exists.
- Profile photo and personal details for Kunal Kashyap.
- Professional role, New Delhi location and three core technologies.
- GitHub and LinkedIn links that open in a new tab with safe `rel` attributes.
- CSS entrance, portrait hover and status-indicator animations, with reduced-motion support.
- Subtle grid and grain background treatments.

## Tech stack

- HTML5
- CSS (embedded in `index.html`)
- Vanilla JavaScript (embedded in `index.html`)
- Browser `localStorage` for the theme preference

No framework, package manager, external library or build step is used.

## Project structure

```text
DevFolio/
├── assets/
│   └── kunalformal.jpeg    # Profile photograph
├── index.html              # Complete page: HTML, CSS and JavaScript
└── README.md
```

## Getting started

Clone the repository:

```bash
git clone https://github.com/Kunal13Kashyap/devfolio.git
cd devfolio
```

Open `index.html` directly in a browser. No install or build command is needed. Keep the `assets` folder alongside `index.html` so the relative photo path resolves.

## Personalisation

The current page displays Kunal Kashyap’s details by default. Personal values are currently written directly in the HTML markup; there is no central configuration object. To reuse the design, edit these values in `index.html`:

- **Name:** the text inside the `h1` element (`Kunal` and `Kashyap`). Update the page `<title>`, meta description and profile image `alt` text to match.
- **Professional roles:** the text in `.role-primary` and `.role-secondary`.
- **Location:** the `.folio` and `.location` text.
- **Skills:** the three `.skill` elements in the “Core Technologies” section.
- **Profile photo:** replace `assets/kunalformal.jpeg` with your image, or update the `src` on `.portrait` to a relative path in `assets`. Keep the existing image styles to preserve its crop and frame.
- **GitHub and LinkedIn:** update the respective social links’ `href` attributes. Keep `target="_blank"` and `rel="noopener noreferrer"` in place.

Edit only these content values to retain the existing layout and visual styling.

## Screenshots

- **Desktop:** _Add a desktop screenshot here._
- **Mobile:** _Add a mobile screenshot here._

## Author

Kunal Kashyap  
GitHub: [Kunal13Kashyap](https://github.com/Kunal13Kashyap)  
LinkedIn: [kunalkashyap-dev](https://www.linkedin.com/in/kunalkashyap-dev)
