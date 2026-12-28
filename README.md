# Walking pad

A one-page web app that shows live stats and saves walks from a Bluetooth walking pad. Built for the UREVO URTM063, using the standard Fitness Machine Service (FTMS, `0x1826`).

- Reads Treadmill Data (`0x2ACD`) only. It never sends commands to the pad.
- Walks are stored in the browser (`localStorage`). Nothing is uploaded.
- On iPhone, open it in the Bluefy browser, because Safari has no Web Bluetooth.
- Everything is in `index.html`. There is no build step.
