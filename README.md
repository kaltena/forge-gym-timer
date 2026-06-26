# Forge Gym Timer

A single-file, offline-capable gym timer web app for strength training, conditioning, and competition-style workouts.

## Features

- Timer modes for EMOM, Tabata, AMRAP, For Time, Stopwatch, Countdown, and Custom intervals
- Quick-launch workout templates, including Tabata Classic, Powerlifting, HIIT, and CrossFit AMRAP 20
- Voice controls for starting, pausing, resetting, skipping intervals, and building workouts from a phrase
- Audio cues, spoken countdowns, mute control, volume control, and background ducking
- Screen wake lock and fullscreen controls for gym-floor visibility
- Saved templates, workout history, lap notes, and CSV export using browser storage
- Installable/offline behavior when served over `http://` or `https://`

## Usage

Open `index.html` in a modern browser, or serve the folder locally for the best offline/install experience:

```powershell
python -m http.server 8080
```

Then browse to:

```text
http://localhost:8080
```

## Common workflows

1. Choose a timer mode from the mode tabs.
2. Adjust the mode settings in **Mode Setup**.
3. Select **Apply**, then **Start**.
4. Use **Next** to skip to the next interval or **Reset** to restart.
5. Save custom setups with **Save Template** and review prior sessions in **History / Laps**.

## Voice commands

Enable **Mic**, then try commands such as:

- "Start", "Pause", "Resume", or "Reset"
- "Next", "Skip", "Finished", or "Done"
- "Add time" or "Add round"
- "Build Tabata 40 seconds work 20 seconds rest 5 rounds"
- "Create EMOM every 60 seconds for 10 rounds"
- "Build AMRAP 20 minutes"
- "Create a 3 minute rest timer"

Voice recognition support depends on the browser and device.

## Browser support

Forge Gym Timer is built with standard HTML, CSS, and JavaScript. No build step or package install is required. Chrome and Edge provide the broadest support for install prompts, speech recognition, wake lock, fullscreen, and service worker caching.

## Project structure

```text
.
├── index.html
└── README.md
```

## Development

Edit `index.html` directly and refresh the browser. If you are testing offline/install behavior, run a local web server instead of opening the file directly because service workers require a web origin.
