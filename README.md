# Aircare Projects — Website Redesign (`aircareprojects.com`)

Modern B2B UI/demo redesign for **Aircare Projects**, built with a strict modular **HTML5, CSS3, and Vanilla JavaScript (ES6+)** architecture.

## Architecture Principles

- **Zero-Monolith Modularity:** Every page (`index.html`, `pages/*.html`) and every UI section (`components/sections/<page>/*.js`) lives in its own dedicated file.
- **Shared Common UI:** Reusable components (Navbar, Footer, Modals, Buttons) are isolated in `components/common/`.
- **Design Tokens:** Brand colors, typography, spacing, and layout utilities are centralized in `styles/tokens.css`, `styles/reset.css`, and `styles/global.css`.
- **No Build Step Required:** Runs natively in modern browsers using standard HTML5, CSS3, and ES6+ modules.

## Folder Structure

```text
aircare-projects-redesign/
├── .gitignore
├── README.md
├── index.html                          # Home page shell
├── pages/                              # Dedicated HTML file per sub-page
├── assets/                             # Images, icons, and downloadable brochures
│   ├── images/
│   ├── icons/
│   └── brochures/
├── styles/                             # Design tokens, reset, global & section styles
│   └── sections/
├── components/
│   ├── common/                         # Shared UI (Navbar, Footer, Modals, Buttons)
│   └── sections/                       # 1-file-per-section modules
│       ├── home/
│       ├── about/
│       ├── cleanroom/
│       ├── products/
│       ├── projects/
│       └── contact/
├── data/                               # Structured JS data modules (specs, case studies)
└── js/                                 # App initialization & DOM helpers
```

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/aircare-projects-redesign.git
   ```
2. Open `index.html` via a local static server (recommended for ES modules) or VS Code Live Server.
