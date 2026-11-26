# Momentum Dashboard

A lightweight Chrome new-tab dashboard prototype inspired by Momentum. It combines a clock and greeting with a daily focus prompt, a virtual duck, hydration glasses, a friends popup, an audio-themed widget, a quote, and market ticker examples. This is a student prototype, not the official Momentum product.

## Data collection

The extension does not collect or fetch user data from APIs. Quotes, ticker values, friend details, weather text, and track names are hard-coded demonstration content. The background photo and Inter font are loaded from Unsplash and Google Fonts over the network; the dashboard still has a generic sans-serif font fallback if the font cannot load.

## Data persistence

Nothing is saved to a database or browser storage. The goal, checkbox, hydration glasses, popup, and widget states exist only in the open new-tab page and reset when it reloads. No account or backend is required.

## User interaction

- Enter a daily focus goal and press Enter; use its checkbox to mark it complete.
- Click the hydration glasses to toggle their filled appearance.
- Use the duck buttons to switch between the completed and missed-deadline visual states.
- Click the people icon to open or close the example friends popup.
- Click “Skip Track” to see the mock track label change.
- Market tickers and the weather, quote, friend, and track content are examples; they do not update from live services.

## Setup

Requirements: desktop Google Chrome. The project has no package manager dependencies, build step, or configuration file.

1. Download or clone this repository.
2. Open `chrome://extensions` in Chrome and enable **Developer mode**.
3. Select **Load unpacked** and choose this project folder (the folder containing `manifest.json`).
4. Open a new tab to view the dashboard.

The Unsplash background and Google Font require an internet connection. The project requirements are in [V1_PM doc for momentum chrome extension.docx](V1_PM%20doc%20for%20momentum%20chrome%20extension.docx).

## Learning and challenge

The current implementation uses browser DOM events and CSS classes to make the dashboard interactive without a framework or build system. One visible limitation is that interaction state is transient: keeping a daily goal or hydration count across tabs would require persistence and date-aware reset logic, which this version does not implement. Personalize this section before submission with what you learned, a challenge you personally encountered, and how you approached it.

## Limitations and assistance

This is a visual prototype, not a complete implementation of the project brief. Calendar/task integrations, focus-time recommendations, real weather-aware music playback, friend connections, configurable live market data, and saved daily state are not implemented. There is no screenshot or short demonstration in the repository yet; add one before submitting.

GitHub Copilot assisted with this repository review and documentation update. The repository does not document whether tutorials or external code were used; verify and disclose any such sources before submission. The background photo is served by Unsplash and the font by Google Fonts; confirm that their use meets your publication requirements.
