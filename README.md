# 10 m "Is it open now?" Predictor

A single-page web tool that estimates whether the 10 meter amateur band (28 MHz) is open
from your location right now, adjusted for your power and antenna (built around an attic dipole).
Works on a phone or desktop browser. No install, no account, no server.

## Use

Open the page, enter your Maidenhead grid square (for example `EN34`), and press **Check 10 m now**.
Settings are saved in your browser only. You can also bookmark a link such as
`?grid=EN34&units=mi&pwr=100`.

On a phone, use your browser's *Add to Home Screen* to get an app-style icon.

## How it works

1. **Solar data** (F10.7 flux and planetary Kp) from NOAA SWPC.
2. **Recent 28 MHz WSPR spots** from [wspr.live](https://wspr.live), for stations near your grid
   (a rough latitude/longitude box is sent, nothing else).
3. Each spot's SNR is shifted for your power, antenna gain and a horizontal dipole's figure-8 pattern
   (you choose the wire direction), then rated for FT8, CW and SSB.
4. Results are shown by compass direction, plus a count of local WSPR stations so you can judge how much data backs the answer.

## Limits

- It shows what is open **now**, not a forecast. It is not VOACAP.
- It borrows nearby WSPR stations as stand-ins for yours, assumes about 0 dBi reference antennas, and models the dipole pattern simply. Treat results as estimates.
- "No data" can mean few WSPR stations run near you, not that the band is closed.

Data: NOAA Space Weather Prediction Center, wspr.live (WSPR network). Not affiliated with either.
