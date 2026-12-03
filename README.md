# single-menu-fix-v53 — Experience Page update (based on v52)

v52 plus all the settings from the hologram v2/v3 builds. Everything else
is v52: "You are not ready for this Experience" loading screen, camera
opens when ready, Smoke button (off by default), 360° button + auto-spin,
clean top bar, label below it, no Drag: Rotate button, tidy bottom hint,
all 3 dishes, Add to cart + Photo in AR, self-hosted libs/.

## 1. Real-time countdown: the number is now the REAL seconds left
Before (v52): the number stayed on "3" for the whole load, then jumped
2, 1 and opened. On slow mobile data the customer stared at "3" for a
long time and thought the phone was stuck.
Now: the page measures the phone's real data speed and works out the real
seconds left, and shows that number.
- The speed is measured from the 3D dish download (it starts the moment
  the page opens, so there is usually a speed sample before the customer
  even taps Scan) and again from each engine file as it finishes.
- Seconds left = (bytes still to download) / (measured speed), +2 seconds
  for the camera itself to start. File sizes are fixed numbers from this
  zip: engine 1.4 MB + 1.7 MB, target photo file 886 KB (McArt),
  440 KB (MR-Pizza) or 244 KB (VegPizza).
- Slow data: the number can be big, like 45 or 60, and it counts down
  from there, one number per second. Fast data: a small number like 2 or 3.
- The number jumps to the newest real estimate whenever a file finishes,
  so if the connection gets faster or slower, the number follows it.
- The first second or two it may show 15 while the speed is still being
  measured, then it jumps to the real number.
- If it reaches 1 and the camera is still not ready, it holds at 1 and
  shows "Almost there..." (with moving dots) until the camera is ready.
- New "← Back to menu" button at the bottom of the loading screen: the
  customer can always go back to the dish page, even on slow data.
  Tapping it stops the camera start and never shows an error for
  cancelling.

One honest limit: the last step (the camera starting) does not report its
own progress, so if the connection gets even slower during that last step,
the number can still hold at 1 for a short while — but it shows
"Almost there..." with moving dots, so the customer can see it is still
working.

## 2. Detach works straight away, no need to touch the pizza first
Before (v52): if Detach was tapped in the first 1.5 seconds after the
pizza popped up, the pizza was still in its pop-up animation (tiny size,
still turning), so it looked like it vanished and nothing happened.
Touching/dragging the pizza first only worked because by then the 1.5
seconds had passed.
Now: Detach finishes the pop-up animation first (full size, straight
angle) and then detaches, so it works the moment the pizza appears.
When you tap "Attach back", the pop-up animation is put back, so the
pizza pops up again the next time as before.

## Upload
Upload the WHOLE folder to GitHub, replacing everything. Wait 2 minutes,
then scan in Incognito. Test on slow mobile data: watch the number start
big and count down, and tap Detach the moment the pizza appears.
