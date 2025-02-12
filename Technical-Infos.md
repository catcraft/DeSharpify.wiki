# Technical Information

## Overview

DeSharpify is a browser add-on designed to replace the German sharp ß with the standard ss in ChatGPT responses. It works by scanning the DOM for text nodes containing ß or ẞ and replacing them with ss or SS, respectively.

## Key Components

- **manifest.json**: Contains metadata about the add-on, including its name, version, description, permissions, and scripts.
- **background.js**: Handles the core functionality of the add-on.
- **content.js**: Scans and replaces text nodes in the DOM at regular intervals.

## How It Works

1. **Initialization**: The add-on is initialized when installed or enabled.
2. **DOM Scanning**: The content script (`content.js`) scans the DOM for text nodes containing ß or ẞ every 2 seconds.
3. **Text Replacement**: The script replaces ß with ss and ẞ with SS.
4. **Visibility Change Handling**: The script stops scanning when the document is hidden and resumes when it becomes visible again.
5. **Toggle Functionality**: The add-on can be enabled or disabled via messages from the background script.

## Permissions

The add-on requires permission to access `*://*.chatgpt.com/*` to function correctly.

## License

DeSharpify is licensed under the GNU General Public License v3.0 (GPL-3.0).