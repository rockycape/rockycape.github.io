# TheLight Christmas — Chrome PWA

A standalone Chrome Progressive Web App (PWA) for playing **TheLight Christmas** (*Always Joyful*) by PositiveMedia.

## 1. Run Locally or Host on HTTPS
Chrome requires `localhost` or `https://` to install a PWA. To run locally:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080` in Google Chrome.

## 2. Install as a Chrome App
1. Open `http://localhost:8080` in Chrome.
2. Click the **Install App** button in the top-right header (or click the **Install** icon in Chrome's address bar).

## 3. Connect the Live Stream URL
TheLight's stations page (`https://www.thelight.com.au/stations`) plays audio inside an embedded web player without displaying the raw stream URL publicly. To connect the live audio stream:
1. Open `https://www.thelight.com.au/stations` in Chrome.
2. Press **F12** (DevTools) → **Network** tab → filter by **Media** (or search for `mp3` / `aac` / `m3u8`).
3. Click **Play** on **TheLight Christmas** and copy the audio stream request URL.
4. In this PWA, click **Stream Setup**, paste the URL, and click **Save & Connect**.
