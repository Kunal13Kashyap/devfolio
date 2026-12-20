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


## Author

Kunal Kashyap  
GitHub: [Kunal13Kashyap](https://github.com/Kunal13Kashyap)  
LinkedIn: [Kunal Kashyap](https://www.linkedin.com/in/kunalkashyap-dev)
