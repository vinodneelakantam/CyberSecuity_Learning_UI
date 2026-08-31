# CyberSecuity_Learning_UI

![JavaScript](https://img.shields.io/badge/JavaScript-ES%20Modules-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

Interactive browser-based learning workbench for automotive embedded cybersecurity flows.

This project presents security concepts as synchronized:
- Numbered sequences
- Sequence diagrams
- Backend behavior logs
- Security control summaries
- Failure and recovery narratives

It is designed to make architecture and runtime behavior understandable for both engineers and reviewers.

## Live Demo

GitHub Pages: https://vinodneelakantam.github.io/CyberSecuity_Learning_UI/

## What This Covers

Security topics available from the in-app selector:
- Secure Boot
- Security Storage
- Secure Diagnostics
- Secure Logging
- Secure JTAG

Platform options:
- TDA4VM (Jacinto7)
- Jacinto7 Generic

## Key Features

- Guided step playback: previous, next, play/pause, replay
- Synchronized views: sequence list, SVG diagram, backend log
- Functional, security, and error-flow tab filters
- Visual Flow vs Backend Log view mode
- Learning mode switch (Beginner / Intermediate / Expert)
- Search and jump-to-concept support
- Domain-driven architecture + narrative rendering
- Fully static deployment (GitHub Pages friendly)

## Tech Stack

- HTML5
- CSS3
- Vanilla JavaScript (ES modules)
- GitHub Pages for hosting

No build system or framework is required.

## Screenshots

<!-- TODO: Add screenshots of the app here (e.g., Internal Flow, Security Controls, Failure & Recovery views). -->

## Getting Started

This is a fully static site with no `package.json` and no build step.

### Prerequisites

- A modern web browser
- Python 3 (or any static file server) to serve the files locally

### Local Run

Because the app uses ES modules, run it from a local web server (recommended) instead of opening the file directly.

```bash
cd /workspaces/CyberSecuity_Learning_UI
python3 -m http.server 8080
```

Then open:
- http://localhost:8080

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.
