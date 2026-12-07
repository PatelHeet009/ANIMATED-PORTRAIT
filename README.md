
✨ Animated ASCII Portrait

Turn any photo into a living, glowing ASCII portrait using plain HTML, CSS, and JavaScript. No libraries, build steps, or servers—your photo never leaves your computer.

✨ Features

• Alive & Interactive: Breathes, blinks, tracks your cursor with its eyes, and reacts to mouse ripples and clicks.
• Dynamic Wind: Hair strands blow gently in the wind while clothing stays anchored.
• Cinematic Reveal: Scrambles and decodes into focus with soft lighting, film grain, and background removal.

🚀 Quick Start (30 Seconds)

1. Download or git clone this repo and open index.html in any browser.
2. Click Choose a photo (or drag and drop one onto the page).
3. Press C, then click the left eye, right eye, and bottom of the chin to enable blinking and gaze tracking.

💾 Save Permanently (Optional)

To make the page load directly to your photo (requires Node.js):
1. Place your photo (e.g., my-photo.jpg) in the project folder and run:bash
node tools/embed-photo.js my-photo.jpg
Use code with caution.
2. Open index.html, press C, and click your eyes and chin. The coordinates are copied to your clipboard.
3. Paste those eyes and face values into the top of the newly generated my-portrait.js file and reload. (Note: my-portrait.js is git-ignored to keep your photo private.)

⌨️ Controls

• C — Calibrate eyes and chin
• D — Debug view (shows green overlays for eyes, face, wind, body, and hands)
• T — Toggle theme (Dark mode vs. Paper mode)
• S — Save current frame as a PNG
• R — Replay opening reveal

🎨 Fine-Tuning & Tips

• Best Photos: Use a head-and-shoulders shot (700–1200px wide) with even lighting and a plain light or transparent background.
• Customization: Tweak wind, body, hand, and fingers coordinates at the top of my-portrait.js (or portrait.js). Adjust character density (CHAR_SIZE) and speed (REVEAL_SECONDS) in animated-ascii.js.
License: MIT
