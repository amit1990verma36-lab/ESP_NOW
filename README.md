# ESP32 Smart Control

An installable, offline-ready web app for controlling ESP32 boards over Bluetooth LE and ESP-NOW.

## Install and use offline

1. Host the project on GitHub Pages or another HTTPS site. Service workers and Web Bluetooth require a secure context (HTTPS, or localhost).
2. Open the site once while online and wait for it to finish loading so the app shell can be cached.
3. Install it from the browser menu (or use the browser's install icon). After that, the interface and its local controls load offline.

Bluetooth control works without internet when the ESP32 is nearby. AI chat and weather updates require an internet connection. The browser must also support Web Bluetooth (Chrome-based browsers).
