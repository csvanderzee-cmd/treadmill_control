# Treadmill Remote

A single-file web app (`index.html`, no build step) that reads and changes **speed** and **incline** on a
**NordicTrack T6.5S** over Bluetooth LE, from an iPad running the
[Bluefy](https://apps.apple.com/app/bluefy-web-ble-browser/id1492822055) browser (Web Bluetooth).

**Status: proof of concept.** The protocol comes from the open-source
[qdomyos-zwift](https://github.com/cagnulein/qdomyos-zwift) project (`src/devices/proformtreadmill/proformtreadmill.cpp`,
the "Nordictrack T6.5S" profiles). It has been tested only against a simulated treadmill, not real hardware yet.
That is what the debug log is for.

**Phone and tablet:** the layout adapts. On a phone (checked at iPhone 14 size, 390 × 844) the header, routine card, **Speed | Incline** side by side, and the big red **STOP** all fit on one screen with no scrolling. In each panel the fine ±0.1 / ±0.5 buttons are on the top row and the coarse ones below. Speed is blue, incline is orange, routines and AI are purple, go is green and STOP is red. Landscape and iPad use the same compact layout.

## ⚠️ Safety first

- **Keep the physical safety key clipped to you at all times.** It is your real emergency stop. The on-screen STOP
  sends the same pause command as the console STOP button (confirmed on a T6.5S), but it travels over Bluetooth and can fail. It is a convenience, not a safety device.
- If the Bluetooth connection drops, **the belt keeps running at its last speed.** The app shows a red banner, but
  you must use the console or the safety key to stop.
- The belt only starts when you press **START BELT** and a countdown finishes (CANCEL or STOP aborts it), or from the treadmill console. The app won't send speed commands while the belt reads 0.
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
5. Press **START BELT** (shown while the belt is IDLE or STOPPED; there's a countdown and a CANCEL button) or start from the console, then use the buttons: speed ±0.1 / ±0.5, incline ±0.5 / ±1, presets
   (Walk 3.0 / Jog 5.0 / Run 6.5 mph, incline 0 / 3 / 6 %).
6. **STOP** (always visible at the bottom) writes the treadmill's pause mode, the same as the console STOP, and checks that the belt state really leaves RUNNING. If the treadmill refuses, it falls back to slowing the belt to the 0.5 mph minimum and tells you so.
7. If the link drops, tap **Reconnect** (retries the same device) or **Pick device**.

## Routines (intervals and random)

The **Routine** card (under the status bar) holds your saved routines. **EDIT / CHOOSE** opens the editor; **START ROUTINE** runs the selected one.

- **Intervals:** an optional warm-up, a list of steps (seconds, speed, incline) repeated N times, and an optional cool-down.
- **Random:** a bounded random walk. Every 30-75 s (you choose) speed and incline move by at most a set amount and bounce off the range edges, so the speed never jumps around wildly. The plan is generated up front from a seed (shown in the debug log), so a run can be reproduced.
- Five templates are built in (walk/jog intervals, hill climb, pyramid, random walk, 90-min hike). Edit them, duplicate them, or build your own. **PREVIEW PLAN** shows what a routine will do. **EXPORT / IMPORT** copies a routine as text so you can back it up or share it.
- Every value is clamped to the app limits (0.5-10 mph, 0-10 %), and speed changes ramp at 0.5 mph per step (about one step per 1.2 s), so a big change takes a few seconds. A step's time includes its ramp.
- If the belt is stopped, START ROUTINE first starts it (with the usual countdown), then begins. If the belt is already running there's a 3-second "routine starts in" countdown.
- **At the end** the routine can stop the belt (pause, like STOP). Switch that off in the editor to leave it running.

What a routine does when something goes wrong:

| Situation | Result |
|---|---|
| You tap any speed or incline button | The routine **keeps running**. Your change holds for the rest of the current step; the next step goes back to the plan values. **RESET TO PLAN** undoes it early. Use PAUSE to freeze the routine |
| You press END ROUTINE | Routine ends and the belt is paused (same as STOP) |
| You press STOP | Routine ends and the belt is paused |
| Bluetooth drops, no data for 5 s, the belt stops, or speed/incline no longer match what was sent (changed on the console) | Routine **halts** with a red banner and an alarm beep. RESUME works once the belt is running and the link is back |
| The page is suspended (iPad screen locked) | Routine halts |

**Important:** a dropped Bluetooth link cannot stop the belt. The belt keeps running at its last speed (this was seen in testing), so stay on the belt side of the room, keep the safety key on, and never start a routine with speeds you couldn't handle if the app froze.

The screen wake lock is requested so the iPad doesn't sleep mid-run. If Bluefy doesn't support it, set
*iPad Settings → Display & Brightness → Auto-Lock → Never*.

## AI hike chat (Claude API)

Tap **✨ AI HIKE** on the Routine card (or **BUILD A HIKE WITH CLAUDE** in the editor) and describe the hike you want ("90 minutes, three big climbs, easy recovery between"). Claude drafts a routine, and you see a preview card with the summary and the first steps. **ADD TO MY ROUTINES** saves and selects it; **ADD + EDIT** also opens the editor. Ask follow-ups ("make the climbs shorter") and it drafts a revised version. Nothing starts until you press **START ROUTINE** as usual.

- **Setup:** you need your own Claude API key from console.anthropic.com. API billing is separate from a Claude chat subscription. Tap **KEY**, paste it, pick a model, **SAVE**. The key is stored only in this browser on this device (localStorage), sent only to `api.anthropic.com`, and never written to the debug log. Use a dedicated key with a low spend limit. Anyone who can open this page in your browser profile can use the key, so don't save it on a shared device.
- **Claude can only draft.** It has one tool that creates a routine. It cannot start, stop or control the belt. Every draft goes through the same limits as the editor (0.5-10 mph, 0-10 %), and the card tells you when values were rounded or limited, when a draft reaches 6 mph or more, and when a routine is random (a new plan each run, so the preview is only an example).
- **What is sent:** your chat messages and a fixed system prompt that describes the app's limits. No device ids, logs or saved routines are sent. Chat history lives in memory only (**NEW** clears it, reloading the page clears it).
- Review the preview before you add it. Claude can misjudge a total length or a pace, and it knows nothing about your fitness.

## If it doesn't work: debug panel

Open **Debug panel** at the bottom. It logs every packet sent (`TX`) and received (`RX`) as hex with timestamps.
Tap **Copy Log** and paste it into the chat. Things you can change there:

| Setting | Why |
|---|---|
| **Protocol profile**: v81 / v83 / v81 Miles | qdomyos-zwift has three T6.5S profiles with different init bytes. If the wrong one is used, the treadmill may connect but never answer. Try the others (reconnect after changing). |
| **Checksum** | Default is the sum of bytes 6–13 (matches qz's init packets). The alternative reproduces qz's T6.5S formula (`lo + 0x12`), which looks like a bug in qz but may be what the firmware tolerates. |
| **Speed unit on the wire** | km/h ×100 per qz. If the readout is 1.6× off versus the console, switch to mph. The panel shows the raw numbers. |
| **STOP method** | Default *Pause mode*: writes Mode=3 (what the console STOP does), then Mode=1, verifies the belt state, else slows to 0.5 mph. The qdomyos-zwift stop packet and *Speed 0* are kept only for testing: a T6.5S rejects both (confirmed from real logs). |
| **START method** | *Auto*: if the belt is paused it resumes at 1.0 mph (speed + Mode=2 in one message), otherwise it sends the qdomyos-zwift start sequence. The sequence includes a console unit flag, so the default is the *imperial* variant (mph, starts at 1.0 mph, the same as your console); *metric* is available. *Mode=2 only* resumes at whatever speed the treadmill remembers: use with care. Every start is verified by the belt state reaching RUNNING. |
| **Start countdown** | 3 to 10 s before the belt is told to start. |
| **Allow commands while belt reads 0** | Off by default. Can start a stopped belt. Leave off unless asked. |

## Known behaviour (from field logs)

- **Copy Short** (debug panel) copies a compact log: events and commands only, with the status stream sampled about every 30 s. Use it instead of Copy Log after a long run.

- STOP works by writing Mode = 3 (pause). Speed 0 and the qz stop packet are rejected by the T6.5S.
- When the belt is paused, START resumes it with one message (speed 1.0 mph + Mode = 2). The belt reports state 2 and runs normally (a 5+ minute run was logged).
- From idle, START sends the qdomyos-zwift start sequence. The belt then reports state 10 and a counter that counts down from 180 once per second. At zero it switches to the normal running state and the belt keeps going (confirmed in a 5-minute routine run: no stop at 3 minutes).
- Pulling the safety key makes the belt report state 8 (NO SAFETY KEY) with speed 0. The treadmill then rejects Mode writes, so STOP sends nothing in that state (or when the belt already reports IDLE / STOPPED).
- A dropped Bluetooth link does not stop the belt.

## Protocol notes (from qdomyos-zwift)

- Service `00001533-1412-efde-1523-785feabcd123`; write `…1534…`; notify `…1535…`.
- Messages: header `FE 02 <len> <frames>` + 20-byte frames. Init is 22 writes (400 ms apart), then a 6-packet poll
  cycle every 200 ms per packet; the treadmill answers with status notifications.
- Set speed/incline: `FE 02 0D 02`, then `FF 0D 02 04 02 09 04 09 02 01 <01|02> <lo> <hi> 00 <chk>`, value ×100 little-endian,
  speed in km/h. Status packet `00 12 01 04 02 2E …`: speed = u16 LE at bytes 10–11 ÷ 100 (km/h), incline = s16 LE at 12–13 ÷ 100.

## Hosting on GitHub Pages

**Still seeing an old version after an update?** Check the version line at the top of the page. `?v=N` only bypasses your *browser* cache, so if the number is still old, the new code probably isn't published yet. Look at the repo's **Actions** tab: the latest *pages build and deployment* run must be green. Pushing again while a deploy is still running cancels it, and GitHub's deploy step occasionally hangs or fails. Use *Re-run all jobs* on the failed run, wait for it to finish, then reload with a new `?v=` number.

Settings → Pages → *Deploy from a branch* → branch + `/ (root)` → Save. The site is at
`https://<user>.github.io/<repo>/` within a minute or two. Web Bluetooth needs HTTPS, which Pages provides.

## Disclaimer

Unofficial, unaffiliated with NordicTrack/iFit. Use at your own risk.
