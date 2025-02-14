# Technical Information

## Overview

DeSharpify is a browser add-on designed to replace the German sharp ß with the standard ss in responses from multiple AI platforms (ChatGPT, GitHub Copilot Chat, and Google Gemini). It works by scanning the DOM for text nodes containing ß or ẞ and replacing them with ss or SS, respectively.

## Key Components

- **manifest.json**: Contains metadata about the add-on, including its name, version, description, permissions, and scripts.
- **background.js**: Manages the extension's state and handles communication with different platform tabs.
- **Platform-specific content scripts**:
  - **chatgpt-content.js**: Handles text replacement for ChatGPT
  - **copilot-content.js**: Handles text replacement for GitHub Copilot Chat
  - **gemini-content.js**: Handles text replacement for Google Gemini

## How It Works

1. **Initialization**: The add-on initializes with its enabled state and sets the appropriate icon.
2. **Tab Management**: The background script tracks tabs for supported platforms:
   - ChatGPT (`*://*.chatgpt.com/*`)
   - GitHub Copilot Chat (`*://copilot.microsoft.com/*`)
   - Google Gemini (`*://gemini.google.com/app/*`)
3. **DOM Scanning**: Each platform-specific content script scans its respective DOM for text nodes containing ß or ẞ every 2 seconds.
4. **State Management**: 
   - The extension's state (enabled/disabled) is maintained in the background script
   - When toggled, the state is broadcast to all active tabs of supported platforms
5. **Visual Feedback**: The extension icon updates to reflect the current state (enabled/disabled)

## Permissions

The add-on requires permissions to access:
- `*://*.chatgpt.com/*`
- `*://copilot.microsoft.com/*`
- `*://gemini.google.com/*`

## License

DeSharpify is licensed under the GNU General Public License v3.0 (GPL-3.0).