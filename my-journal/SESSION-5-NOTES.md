# Session 5 — Status wrap-up (written 2026-12-02)

## The gist

This entry closes out the public journal. After Session 4, I kept working on the project locally with a different AI tool and didn't log those sessions here. By the end of that work, the board was detecting my dogs in the living room and sending alerts to my phone, and it's been running ever since. This entry lists the issues I worked through in that stretch and explains why public updates stop here.

## Issues worked through after Session 4

1. **Transient Signal Features spike.** This is the single-frame bug logged in Session 4: confidence briefly jumps to ~700–800% while Variance, Motion Band and Spectral Power collapse to one shared value.
2. **RSSI discrepancy on `/api/v1/nodes`.** That endpoint's signal-strength reading swung widely while the board's own serial readout stayed steady.
3. **Scaling detection down to dog size.** The upstream firmware and models are tuned for detecting people, so detecting a dog took tuning.
4. **Phone notifications.** I set up a scheduled agent that sends an alert to my phone when the dogs are detected in the living room.

## Result

✅ Deployed in my living room and in daily use. Detection works on my dogs, and alerts reach my phone.

## Why the public log stops here

The system now runs on live data from inside my home. Under this project's local-first design (no cloud, no camera, nothing shared externally), that data, the deployment setup and my network details stay off GitHub.

## What's next

The system is running, and I make occasional bug fixes locally. I'll post an update here if I add a new use case, upgrade the hardware or change my router setup.
