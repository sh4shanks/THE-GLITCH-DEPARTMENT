# THE GLITCH DEPARTMENT

"We take absolutely nothing seriously. Professionally."

## Run it
Open `index.html` in any modern browser. No build step, server, account or API key is needed.

## Structure
- `index.html`: the complete site. HTML, CSS and JavaScript live in this one file, exactly as in the published artifact.
- `README.md`: this file.
- `CHECKSUM.txt`: SHA-256 of `index.html`, so you can confirm it is an unmodified export.

## Contents (all inside index.html)
- 7 departments: Complaints, Excuses, Reality Check, Brain Cell Recruitment, Big Red Button, Approval Board, Employee Database
- 14 employees, 18 classified documents, 35+ achievements (35 original plus 4 added in Phase 5), 8 clues
- Subject Zero investigation board, visitor dossier, emergency system (22 incidents), first-visit orientation

## External resources
The only external request is the Google Fonts stylesheet (Space Grotesk, JetBrains Mono). If it cannot load, the site falls back to system fonts. There are no other local assets, images or scripts.

## Saved data
Progress is stored in your browser's localStorage under these keys: `gd`, `gd_progress_v1`, `gd_v5`, `gd_intro_v1`, `gd_bseen_v1`. Nothing is sent anywhere. Opening the file from a different location or browser starts with fresh progress, because localStorage is per origin.
