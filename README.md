# HF "Is it open now?" Predictor (10, 20 and 40 m)

A single-page web tool that estimates whether the 10, 20 or 40 meter amateur band (28, 14 or 7 MHz) is open
from your location right now, adjusted for your power and antenna (built around an attic dipole).
Works on a phone or desktop browser. No install, no account, no server.

## BuddiPole version

`buddipole.html` is the same tool tuned for a portable BuddiPole horizontal dipole instead of an attic dipole.
The antenna menu is the mounting (tripod, about 8 ft, +3 dBi; or mast, about 20 ft, +5 dBi), the wire-direction
control works as before, the end-on null is limited to -25 dB instead of -15 dB, and a rough coil-loading
loss is applied per band (10 m 0 dB, 20 m -1 dB, 40 m -3 dB). It keeps its own saved settings, so it doesn't
interfere with the main page. The gain and loss figures are estimates.

## Use

Open the page, pick a **Band**, enter your Maidenhead grid square (for example `EN34`), and press **Check now**.
Settings are saved in your browser only. You can also bookmark a link such as
`?grid=EN34&band=20&units=mi&pwr=100` (`band` is 10, 20 or 40).

On a phone, use your browser's *Add to Home Screen* to get an app-style icon.

## How it works

1. **Solar data** (F10.7 flux and planetary Kp) from NOAA SWPC.
2. **Recent WSPR spots on the chosen band** (28.126, 14.097 or 7.040 MHz) from [wspr.live](https://wspr.live), for stations near your grid
   (a rough latitude/longitude box is sent, nothing else).
3. Each spot's SNR is shifted for your power, antenna gain and a horizontal dipole's figure-8 pattern
   (you choose the wire direction), then rated for FT8, CW and SSB.
4. Results are shown by compass direction, plus a count of local WSPR stations so you can judge how much data backs the answer.

## Band notes

- **10 m** leans on solar flux and daylight. **20 m** is open most of the day and less flux-dependent.
  **40 m** is mainly a night DX band; by day it carries short and medium paths only.
- The dipole pattern uses a different assumed takeoff angle per band (15 degrees on 10 m, 20 on 20 m, 30 on 40 m) and the antenna
  presets are rough 10 m figures, so 40 m estimates are the most optimistic. Heavy 20/40 m WSPR traffic can hit the
  20,000-spot fetch cap; the page then reports "truncated".

## Limits

- It shows what is open **now**, not a forecast. It is not VOACAP.
- It borrows nearby WSPR stations as stand-ins for yours, assumes about 0 dBi reference antennas, and models the dipole pattern simply. Treat results as estimates.
- "No data" can mean few WSPR stations run near you, not that the band is closed.

Data: NOAA Space Weather Prediction Center, wspr.live (WSPR network). Not affiliated with either.
