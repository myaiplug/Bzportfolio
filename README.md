# Brian Jutz | Audio × AI × Creative Technology

Live portfolio: https://myaiplug.github.io/Bzportfolio/

Recruiter-oriented portfolio for two role tracks: Audio Editing Specialist / AI Audio Trainer and Creative Technologist / Audio Software.

## Features
- Responsive portfolio landing page
- Two role-specific HTML resumes and plain-text downloads
- Browser-side audio inspection demo using Web Audio API
- Direct links to live product pages, browser demos and source repositories
- Project descriptions constrained to public product-page and repository documentation

## Run locally
Open `index.html` in a browser or serve the folder with any static HTTP server.

## Important demo limits
The embedded audio inspection interaction is a small portfolio demonstration. It calculates decoded sample peak, RMS, crest factor and full-scale sample count locally in the browser. It does not calculate integrated LUFS, true peak with oversampling, or run the CoProducer engine. Audio files are not uploaded.

The CoProducer public product page may report its local analysis engine as offline unless the local desktop engine is running. Its recorded before/after examples remain accessible on that page.

## Project evidence
- CoProducer source: https://github.com/myaiplug/coproducer
- Liminal StemSplit source: https://github.com/myaiplug/liminal-stemsplit
- ScrewAI source: https://github.com/myaiplug/ScrewAI-App
- NoDAW Labs hub: https://nodaw-labs-hub.vercel.app/

Static HTML/CSS/JavaScript. No build step or external runtime dependencies beyond Google Fonts.
