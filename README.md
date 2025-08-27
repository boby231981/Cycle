# Cycle
Browser Tab Cycler

A tiny Windows utility that automatically cycles through browser tabs at a fixed interval. Perfect for dashboards, rotating status pages, wallboards, or any situation where you need to glance at multiple tabs hands-free.  Supports Google Chrome and Microsoft Edge.

✨ Features
Auto-cycle through N tabs every X seconds
Browser selection: Chrome or Edge
Set tab count (e.g., only cycle the first 5 tabs)
Start/Stop control with a simple GUI
Remembers state while running (no extra setup needed)
Portable EXE build (x64 or x86 version)

🚀 Usage
Open your browser (Chrome or Edge).
Arrange the tabs you want to cycle (e.g., place your dashboards in the first 5 tabs).
Launch Browser Tab Cycler.
Choose:
Browser: Google Chrome / Microsoft Edge
Number of tabs: how many leading tabs to rotate (e.g., 5)
Delay (sec): how long to stay on each tab (e.g., 10)
Click Start. The app will:
Find the chosen browser window
Bring it to foreground
Send Ctrl+1, Ctrl+2, … up to the number you set, then loop
Click Stop to pause cycling at any time.

⚠️ Notes, Tips & Limitations
The browser window must remain visible and focused; Windows can block simulated input to background apps.
Keep your monitors awake (disable sleep/screensaver) for display walls.
Only the first 9 tabs can be directly selected via Ctrl+1..9. Set “Number of tabs” ≤ 9 for direct index jumps (recommended).
You can still set higher, but Chromium will treat Ctrl+9 as “last tab.” This script targets your explicit count.
If multiple browser windows are open, it selects the first matching window in the WinList. Pin/arrange as needed.

🖥️ GUI Preview
Select browser (Chrome/Edge)
Number of tabs (defaults to 5)
Delay (sec) (defaults to 10)
Start/Stop buttons with state toggling

## ☕ Support & Donations
If you find this project useful, consider buying me a coffee ❤️  

- [![Ko-fi](https://img.shields.io/badge/Ko--fi-Donate-orange)](ko-fi.com/boby231981)
- [![PayPal](https://img.shields.io/badge/PayPal-Donate-blue)](https://paypal.me/boby231981)
