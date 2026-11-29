# Treadmill Remote

A single-file web app (`index.html`, no build step) that reads and changes **speed** and **incline** on a
**NordicTrack T6.5S** over Bluetooth LE, from an iPad running the
[Bluefy](https://apps.apple.com/app/bluefy-web-ble-browser/id1492822055) browser (Web Bluetooth).

**Status: proof of concept.** The protocol comes from the open-source
[qdomyos-zwift](https://github.com/cagnulein/qdomyos-zwift) project (`src/devices/proformtreadmill/proformtreadmill.cpp`,
the "Nordictrack T6.5S" profiles). It has been tested only against a simulated treadmill, not real hardware yet.
That is what the debug log is for.

## ⚠️ Safety first

- **Keep the physical safety key clipped to you at all times.** It is your real emergency stop. The on-screen STOP
  button only slows the belt to 0.5 mph (the treadmill refuses speed 0 over Bluetooth). It is a convenience, not a safety device, and Bluetooth can fail.
- If the Bluetooth connection drops, **the belt keeps running at its last speed.** The app shows a red banner, but
  you must use the console or the safety key to stop.
- Start the belt **from the treadmill console**. The app deliberately won't send speed commands while the belt reads 0.
- Try it at walking speed first, with the incline flat.
- Limits enforced by the app: speed 0.5–10 mph, incline 0–10 %, and no single speed command changes the speed by
  more than 1 mph. Presets ramp in 0.5 mph steps, about one per second.

## Before you connect

**Fully disconnect/close the iFit app** (and anything else paired with the treadmill, such as Zwift or qdomyos-zwift).
The treadmill accepts only one Bluetooth connection at a time. If another app holds it, the treadmill won't show up
or the connection will fail.

## How to use

1. Open `https://csvanderzee-cmd.github.io/treadmill-remote/` **in Bluefy** (Safari and Chrome on iPad have no Web Bluetooth).
2. Wake the treadmill console and clip on the safety key.
3. Tap **Connect** and pick the treadmill. If nothing matches, turn on **Show all devices** and try again.
4. Wait for **Connected**. The init sequence takes about 10 s. The big numbers show the live speed (mph) and incline (%). The **BELT** chip next to the status shows what the treadmill itself reports: IDLE (not started), RUNNING, or STOPPED.
5. Start the belt from the console, then use the buttons: speed ±0.1 / ±0.5, incline ±0.5 / ±1, presets
   (Walk 3.0 / Jog 5.0 / Run 6.5 mph, incline 0 / 3 / 6 %).
6. **STOP** (always visible at the bottom) **slows the belt to the 0.5 mph minimum. It does not stop it.** The T6.5S rejects a speed of 0 (confirmed from a real log), so only the **safety key or the console STOP button** actually halts the belt. The app tells you whether the treadmill accepted the command.
7. If the link drops, tap **Reconnect** (retries the same device) or **Pick device**.

The screen wake lock is requested so the iPad doesn't sleep mid-run. If Bluefy doesn't support it, set
*iPad Settings → Display & Brightness → Auto-Lock → Never*.

## If it doesn't work: debug panel

Open **Debug panel** at the bottom. It logs every packet sent (`TX`) and received (`RX`) as hex with timestamps.
Tap **Copy Log** and paste it into the chat. Things you can change there:

| Setting | Why |
|---|---|
| **Protocol profile**: v81 / v83 / v81 Miles | qdomyos-zwift has three T6.5S profiles with different init bytes. If the wrong one is used, the treadmill may connect but never answer. Try the others (reconnect after changing). |
| **Checksum** | Default is the sum of bytes 6–13 (matches qz's init packets). The alternative reproduces qz's T6.5S formula (`lo + 0x12`), which looks like a bug in qz but may be what the firmware tolerates. |
| **Speed unit on the wire** | km/h ×100 per qz. If the readout is 1.6× off versus the console, switch to mph. The panel shows the raw numbers. |
| **STOP method** | Default *Slow to 0.5 mph*. *Experimental: pause mode* writes the treadmill's Mode field (3 = pause, which is what the console STOP does; then 1 = idle), checks that the belt state really leaves RUNNING, and otherwise falls back to slowing down. The qdomyos-zwift stop packet and *Speed 0* are kept only for testing: a T6.5S rejects both (confirmed from real logs). |
| **Allow commands while belt reads 0** | Off by default. Can start a stopped belt. Leave off unless asked. |

## Protocol notes (from qdomyos-zwift)

- Service `00001533-1412-efde-1523-785feabcd123`; write `…1534…`; notify `…1535…`.
- Messages: header `FE 02 <len> <frames>` + 20-byte frames. Init is 22 writes (400 ms apart), then a 6-packet poll
  cycle every 200 ms per packet; the treadmill answers with status notifications.
- Set speed/incline: `FE 02 0D 02`, then `FF 0D 02 04 02 09 04 09 02 01 <01|02> <lo> <hi> 00 <chk>`, value ×100 little-endian,
  speed in km/h. Status packet `00 12 01 04 02 2E …`: speed = u16 LE at bytes 10–11 ÷ 100 (km/h), incline = s16 LE at 12–13 ÷ 100.

## Hosting on GitHub Pages

Settings → Pages → *Deploy from a branch* → branch + `/ (root)` → Save. The site is at
`https://<user>.github.io/<repo>/` within a minute or two. Web Bluetooth needs HTTPS, which Pages provides.

## Disclaimer

Unofficial, unaffiliated with NordicTrack/iFit. Use at your own risk.
