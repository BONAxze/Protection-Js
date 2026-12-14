<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" width="84" height="84" role="img" aria-label="Protection-Js Icon">
  <path d="M32 6 L52 14 V30 C52 44.5 43.4 53.6 32 58 C20.6 53.6 12 44.5 12 30 V14 Z" fill="#111827" stroke="#2563eb" stroke-width="3" stroke-linejoin="round"/>
  <path d="M32 13 L46 18.8 V29.8 C46 40.8 39.8 48.1 32 51.8 C24.2 48.1 18 40.8 18 29.8 V18.8 Z" fill="#1d4ed8" opacity="0.25"/>
  <path d="M24 32 L30 38 L41 26" fill="none" stroke="#60a5fa" stroke-width="3.5" stroke-linecap="round" stroke-linejoin="round"/>
</svg>

# Protection-Js

A lightweight, client-side JavaScript library designed to add basic defensive measures to web applications.

</div>

## Overview

Protection-Js helps reduce casual inspection attempts, discourage quick content copying, and limit rapid clicks or page loads directly in the browser. It runs on the client side with zero external dependencies or build tools.

## What It Is Used For

* Discouraging common developer tool and source inspection shortcuts (`F12`, `Ctrl+Shift+I`, `Ctrl+Shift+J`, `Ctrl+Shift+C`, and `Ctrl+U`) and customizing `console.log` output.
* Blocking text copying (`copy`) and right-click context menus (`contextmenu`), and attempting to overwrite the clipboard when `PrintScreen` is released.
* Preventing the page from being embedded inside an `iframe` by redirecting `window.top.location` to the current page.
* Tracking `load` and `click` events within a configured time window and displaying a temporary block screen when the threshold is exceeded.

## How It Works

Execution starts automatically on `DOMContentLoaded` via `initProtection()`, which initializes three modules:

1. **Anti-Inspect (`antiInspect`)**
   * Listens for `keydown` events to block developer tools and view-source shortcuts, displays an alert, and redirects to `about:blank`.
   * Overrides `console.log` to print a message stating that access to developer tools is blocked.
   * Passes a custom `devtools` object with a `toString` override to `console.log`; if triggered, it replaces `document.body.innerHTML` with a message and reloads the page.
2. **Advanced Protection (`advancedProtection`)**
   * Prevents `copy` and `contextmenu` events and shows alert messages.
   * Listens for `keyup` on `PrintScreen` to write an empty string to the clipboard via `navigator.clipboard.writeText('')` and show an alert.
   * Checks `window !== window.top` to break out of framing contexts.
3. **Request Rate / DoS Guard (`ddosProtection`)**
   * Uses built-in defaults of `20` max events (`maxRequests`) within a `10000` ms (10-second) window (`timeWindow`), with a `30000` ms (30-second) block duration (`banTime`) and periodic counter resets when not banned.
   * When `requestCount` exceeds `maxRequests`, sets `isBanned = true`, replaces `document.body.innerHTML` with a temporary block notice showing the ban duration in seconds, and reloads the page after `banTime` expires.

> **Technical Note:** Because all checks run in the browser (client-side), determined users can bypass or disable them, and event counting relies on `load` and `click` events rather than server-side enforcement or network-level DDoS mitigation.

## Language & Tech Stack

* **Language:** JavaScript (ES6+)
* **Environment:** Browser (Client-Side)
* **Dependencies:** None
* **Build Tools:** None required

## Installation and Usage

Place `protection-index.js` in your project directory and include it in your HTML document. Placing the `<script>` tag right before the closing `</body>` tag ensures DOM elements are loaded before the script runs.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Protected Website</title>
</head>
<body>

    <h1>Hello World</h1>
    <p>This content is protected by Protection-Js.</p>

    <!-- Link the protection script here -->
    <script src="protection-index.js"></script>
</body>
</html>