# Session 4 — 2026-08-04

## The gist

Big session — went from "board is flashed but not on WiFi" all the way to watching the dashboard actually detect a real person in real time, then found (and dug pretty deep into) a genuine bug in the detection pipeline along the way. Provisioned the board onto my home network, switched the dashboard off simulated data for good, ran a live detection test with my dad as the test subject, chased down a WiFi signal reading that turned out to be unreliable, and caught a transient bug in the Signal Features panel that's now logged for next time instead of rabbit-holed today.

## The technical play-by-play

1. **Confirmed the board on USB.**
   It showed up as `/dev/cu.usbmodem101`, identified directly by macOS as an Espressif "USB JTAG/serial debug unit" — confirms it's the ESP32-S3's native USB port talking straight to the chip.

2. **Provisioned WiFi.**
   Used `firmware/esp32-csi-node/provision.py` (the newer, more full-featured of the two provisioning scripts in the repo). Had to install one missing pip package (`esp-idf-nvs-partition-gen`) first. I ran the actual provisioning command myself in Terminal — kept the WiFi password out of the chat entirely. It printed `NVS provisioning complete!`.
   - Confirmed my home network is a single merged SSID across 2.4/5/6GHz bands (Eero Pro 6E) — no separate 2.4GHz-only network needed, Eero steers each device to the band it supports.

3. **Confirmed the board joined WiFi and is reachable.**
   Forced a clean reboot via `esptool ... chip_id --after hard_reset`, then listened for raw UDP traffic on port 5005 — caught 184 packets in 15 seconds coming from the board's new IP on my home network. That's stronger proof than a WiFi-join log line: it's not just on the network, it's actively streaming sensing data.

4. **Switched the dashboard to real hardware data.**
   ```
   cargo run -p wifi-densepose-sensing-server --no-default-features -- --source esp32
   ```
   Confirmed via `/api/v1/status` (`source: esp32`) and `/api/v1/stream/status` (`active: true`) — no more simulated data.

5. **Hit the same port-8080 gremlin as Session 1, different flavor.**
   Dashboard loaded fine over `127.0.0.1` but `localhost` gave `ERR_EMPTY_RESPONSE` in Chrome. Root cause this time: a completely unrelated `python -m http.server 8080` process had been running in the background for **28 days** (since July 7), squatting the port over IPv6. Killed it (confirmed it was harmless/abandoned first), and `localhost:8080` started working immediately.

6. **Ran the live detection test.**
   Walked through the dashboard's tabs — the "Sensing" tab (not "Live Demo") is the one tied directly to real hardware, with a green "LIVE — ESP32 HARDWARE" banner as the clearest tell it's not faked. Confirmed live detection two ways: watching the on-screen bars react to my dad walking in and out, and independently by tapping the board's own serial log directly (bypassing the browser entirely) and watching its presence score climb in real time while someone was in the room.
   - Noted for later: "Pose Fusion" and "Observatory" tabs are separate standalone pages that expect a manually-typed WebSocket URL and aren't wired to this server by default — future/unfinished tooling, not a bug.

7. **Chased a WiFi signal strength discrepancy — found the real explanation.**
   RSSI on the Sensing tab read -85 to -89 dBm (weak) while the board's own serial log read -29 to -32 dBm (strong) moments earlier. Traced the firmware's actual packet-packing code and confirmed it writes the real hardware RSSI correctly — no parsing bug there. Along the way I caught and corrected my own mistake: I'd been comparing the Sensing tab's actual RSSI field (`features.mean_rssi`, delivered live over the WebSocket) against a *different* REST endpoint (`/api/v1/nodes`) that isn't what the tab displays. Once compared apples-to-apples, the discrepancy didn't point to a walls/distance issue — it pointed toward the Signal Features bug below.

8. **Found a real bug in the Signal Features panel — logged, not fixed today.**
   Dad noticed the Signal Features panel (Variance / Motion Band / Spectral Power) all reading exactly the same number, with Confidence at an impossible 329%. Added temporary stage-tagged debug logging into the live ESP32 ingest path in `wifi-densepose-sensing-server/src/main.rs` (4 checkpoints: raw feature extraction → smoothing → adaptive-model blending → final WebSocket transmission) and ran it live for 87 seconds / 630 cycles. In steady state, every field is provably independent and confidence never exceeds 1.0 — so it's not a permanently-broken computation. Confirmed afterward: the real bug is a **brief single-frame spike** — confidence flashes to ~700–800% for a split second, with Variance/Motion Band/Spectral Power collapsing to one repeated value at the exact same moment, then the next good frame overwrites it. Likely a single bad or uninitialized frame slipping through — possibly a divide happening before a value is fully set.

## Known issue for next session

**Transient single-frame spike in the Signal Features pipeline.** Confidence briefly spikes to ~700-800% (should be capped at 100%) and Variance/Motion Band/Spectral Power collapse to one shared value, for roughly one frame, then self-corrects. Not reproducible in normal steady-state logging (630 clean cycles captured with no repeat). Leading theory: an uninitialized or partially-computed frame getting read/divided before it's fully populated. The stage-tagged debug logging (`[DBG-STAGE1-EXTRACT]` / `STAGE2-SMOOTH` / `STAGE3-ADAPTIVE` / `STAGE4-FINAL-TX]`) is still in `main.rs`, uncommitted, ready to catch it — next time it happens on screen, grab the timestamp and pull those exact log lines.

## Result

✅ Board fully provisioned, connected, and confirmed live. Dashboard is running on real hardware data, not simulated. Watched it detect a real person (my dad) in real time, verified two independent ways. Found and clearly logged one real bug for next time instead of chasing it today.

## Housekeeping

- `v2/Cargo.lock` — still modified locally from earlier build activity, left uncommitted (same as Session 1).
- `v2/crates/wifi-densepose-sensing-server/src/main.rs` — modified with the diagnostic stage-tagged logging described above. Left in place uncommitted, intentionally, so next session can catch the transient spike live. Fine to strip out once the bug's fixed, or sooner if it turns out to be too noisy.
- Dev server stopped cleanly at end of session; port 8080 confirmed free.

## Next session
- Catch the transient Signal Features spike live using the debug logging already in place, find the exact line where a value gets read/divided before it's fully set, and fix it.
- Decide whether to keep or strip the diagnostic logging once the bug's resolved.
