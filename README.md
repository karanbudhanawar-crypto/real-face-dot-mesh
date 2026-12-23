# Real Face — LED Dot Matrix

A browser-based LED dot-matrix portrait effect. Load a photo, video, or live camera stream and render the real image as a grid of glowing warm-white dots.

## Run locally
Open `index.html` in a modern browser. For camera access, serve it from localhost or HTTPS.

## Deploy on Render
Create a Render Static Site connected to this repository. Use branch `main`, leave the build command empty (or `echo no build required`), and set the publish directory to `.`.

## Features
- Upload a portrait or video
- Live camera mode (browser permission required)
- Adjustable dot spacing, glow, blush, zoom, fit, and dot color
- Optional connections between adjacent bright dots
- Live video/camera preserves movement and blinking from the source

No external API keys or build tools are required.