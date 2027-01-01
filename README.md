# ContractLens AI — Login Page

A responsive, animated login-page prototype for ContractLens AI, an AI-assisted contract analysis project built for the Agentic AI Hackathon conducted by Product Space.

## Current progress (Day 1)

- Login UI with animated contract, lens and stamp characters
- Email and password input validation
- Password visibility toggle and reduced-motion support
- Responsive layout and automatic light/dark theme

**Prototype only:** Login, Google sign-in, sign-up, password recovery and “Remember for 30 days” are not connected to an authentication service. No credentials are stored or sent. AI analysis and the contract dashboard are planned, not implemented in this repository.

## Run locally

Open `index.html` in a browser, or run from this folder:

```bash
python -m http.server 8000
```

Open http://localhost:8000. The Google Fonts stylesheet requires an internet connection; a system font is used otherwise.

## Project structure

```text
ContractLens-Login/
├── index.html       # HTML, CSS, SVG and JavaScript
├── README.md
├── .gitignore
└── screenshots/
    └── .gitkeep
```

## Next steps

- Connect the UI to the team's authentication provider and implement real session handling.
- Integrate the AI backend for contract upload and analysis.
- Add dashboard and test the end-to-end workflow.
- Save a screenshot of the actual login page in `screenshots/` and add it to this README when ready.

## Team notes

This repository contains the login UI only. Coordinate with the team before merging backend code. Never commit API keys, passwords, real contracts or `.env` files. Use synthetic sample contracts for demos.
