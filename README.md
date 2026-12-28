# Walking pad

A one-page web app that shows live stats and saves walks from a Bluetooth walking pad. Built for the UREVO URTM063, using the standard Fitness Machine Service (FTMS, `0x1826`).

- Reads Treadmill Data (`0x2ACD`). Through the Control Point (`0x2AD9`) it can stop the belt and set speed while the belt is moving. It never sends Start.
- It stops the belt if the pad counts no steps for 30 seconds (can be turned off).
- Speed is limited to 0.6 to 3.1 mph, and to 0.5 mph above the belt's current speed per change.
- Walks are stored in the browser (`localStorage`). Nothing is uploaded.
- On iPhone, open it in the Bluefy browser, because Safari has no Web Bluetooth.
- Everything is in `index.html`. There is no build step.
- If the connection drops while the belt is moving, the pad keeps running. The app sounds an alarm and keeps trying to reconnect, but only the remote or power switch can stop the belt.
