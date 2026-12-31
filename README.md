# 🎛️ Vintage Marantz 2100L Tuner & 5025B Cassette Deck (Node-RED Dashboard 2.0)

A nostalgic, interactive **1970s Marantz Hi-Fi Stack** built in **Node-RED** using **Dashboard 2.0 (`@flowfuse/node-red-dashboard`)**, running on a Raspberry Pi 5 and designed for a 10-inch landscape tablet.

Switch seamlessly between the **Marantz 2100L Stereo Tuner** and the **Marantz 5025B Cassette Deck** using the top `SELECTOR` buttons!

![Marantz 2100L Stereo Tuner](screenshot-tuner.png)
![Marantz 5025B Cassette Deck](screenshot-deck.png)

## ✨ Features
- **Input Selector & Master Power:** Switch smoothly between `FM TUNER` and `TAPE / DECK` without overlapping audio, plus a `POWER` switch with Screen Wake Lock support.
- **Marantz 2100L Stereo Tuner:**
  - Classic Marantz-blue illuminated **88 – 106 MHz** dial with Signal & Tuning meters and a `STEREO` indicator.
  - Interactive horizontal **Gyro-Touch tuning wheel** (drag left/right) and brushed aluminum **0–100 Master Volume knob**.
  - Displays custom station logos, live ICY stream metadata (`StreamTitle`), automatic **400x400 album artwork** via iTunes Search, and live local weather.
- **Marantz 5025B Stereo Cassette Deck:**
  - Brushed silver cassette door with viewing window, warm backlight, and an animated cassette tape with spinning reels.
  - Plays local `.mp3` files in **Shuffle** mode with mechanical piano keys (`REW`, `PLAY`, `PAUSE`, `STOP`, `FF`) and a 3-digit tape counter with `RESET`.
  - **Real-time Web Audio API VU Meters:** Warm amber-lit analog VU meters driven directly by the left and right audio channels.

## 🛠️ Requirements
1. **Node-RED** (v4 or v5)
2. **Dashboard 2.0:** Install `@flowfuse/node-red-dashboard` via *Manage Palette*.
3. **`curl` & `head`:** Used by the `exec` node to fetch live ICY radio metadata.

## 🚀 Installation
1. **Enable `httpStatic` in `~/.node-red/settings.js`:**
   Uncomment `httpStatic` and point it to a folder for your station logos and MP3 files:
   ```javascript
   httpStatic: '/home/pi/logos/',

Restart Node-RED (sudo systemctl restart nodered).
2. Add Station Logos & MP3 Files:
	• Place station logos (e.g. radio1.jpg, radio2.jpg) inside /home/pi/logos/
	• Create a subfolder /home/pi/logos/muziek/ and place your .mp3 files inside it.
3. Create zenders.json:
Save your station list to /home/pi/zenders.json:

[
  { "naam": "NPO Radio 1", "url": "https://icecast.omroep.nl/radio1-bb-mp3", "logo": "/radio1.jpg" },
  { "naam": "NPO Radio 2", "url": "https://icecast.omroep.nl/radio2-bb-mp3", "logo": "/radio2.jpg" },
  { "naam": "NPO 3FM", "url": "https://icecast.omroep.nl/3fm-bb-mp3", "logo": "/3fm.jpg" },
  { "naam": "Omrop Fryslan", "url": "https://d3pvma9xb2775h.cloudfront.net/icecast/omropfryslan/radio.mp3", "logo": "/frysland.jpg" },
  { "naam": "Sky Radio", "url": "https://playerservices.streamtheworld.com/api/livestream-redirect/SKYRADIO.mp3", "logo": "/skyradio.jpg" },
  { "naam": "Radio 538", "url": "https://playerservices.streamtheworld.com/api/livestream-redirect/RADIO538.mp3", "logo": "/538.jpg" },
  { "naam": "Qmusic", "url": "https://stream.qmusic.nl/qmusic/mp3", "logo": "/qmusic.jpg" },
  { "naam": "100% NL", "url": "https://stream.100p.nl/100pctnl.mp3", "logo": "/100nl.jpg" },
  { "naam": "Radio 10", "url": "https://playerservices.streamtheworld.com/api/livestream-redirect/RADIO10.mp3", "logo": "/radio10.jpg" }
]


4. Import the Flow:
	• Download flow.json and import it via Menu > Import in Node-RED.
	• Update the file paths in the Lees zenders.json (file in) node and Zoek alle MP3's (exec) node to match your username.
	• Click Deploy and open http://<your-pi-ip>:1880/dashboard/....
