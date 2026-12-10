# Anti-Gravity Fix 1 — Scroll Lag, Clean Cuts, New Date Reveal, No Share, No Map

**Site live at:** https://weddingcardaamir.vercel.app/
**What this fix is:** the card is built and deployed, and it was checked live on 10 Dec 2026. The content is all correct (names, dates, verse, family, gallery, countdown, music). These are the problems found on the live site, and only these problems. Do not change anything else: no change to the names, dates, verse, family, gallery, countdown, song, colours or fonts.

## Fix 1 — The scroll-scrub videos lag / don't play (the main fix)

**Problem:** on a real phone the video scenes lag and stutter as you scroll. In a desktop browser the videos don't play at all and the scenes fall back to still images. The videos are already small (720p, under 1 MB each), so the file size is NOT the problem. The problem is the videos are not fully loaded when the guest scrolls into the scene, so every frame seek stalls or fails.

Do this:
- Before a scene can be scrubbed, its video must be FULLY loaded into memory. Load each clip with `fetch()` and turn it into a blob URL (`URL.createObjectURL`), or wait until the video's `readyState` is 4 (`HAVE_ENOUGH_DATA`) and the `canplaythrough` event has fired. Do not start scrubbing a scene until its video is fully buffered.
- Start loading each clip one scene earlier (when the guest enters the previous scene), so it is ready before they arrive.
- Only set `currentTime` when the video is ready and not already seeking. Keep the `requestAnimationFrame` lerp loop that is already there.
- Pause every video that is not on screen. Only the current scene's video is active.
- If a video still cannot play, the scene must still move with the scroll: drive the poster image with a slow scroll-linked zoom (Ken Burns tied to scroll progress) so the scene is never a dead still.
- After this fix, scrolling slowly on a real phone must move every video frame by frame, forward and backward, with no lag, no stutter and no stills.

## Fix 2 — Clean hard cuts between scenes ("proper cut")

**Problem:** scenes blend into each other instead of cutting cleanly. The next scene bleeds in at the edges before the current one ends, and the Scene One → Scene Two change splits the screen (the couple image slides up while the silk rises from below). It should feel like a film cut, not a morph.

Do this:
- No crossfade between video scenes. Each scene ends with a quick fade to black (about 200 ms) at the end of its scroll range, and the next scene cuts in from black.
- No two videos are ever visible at the same time.
- Each scene's text fades out completely before the cut.
- Remove the split-slide transition between Scene One and Scene Two — it is a hard cut from black, like every other scene change.
- On desktop (where the card is a centred column with a blurred side-fill), the side-fill must always show the CURRENT scene only, never the next scene.

## Fix 3 — Scene Two dead spot

**Problem:** for about a full screen of scrolling, Scene Two shows only dark-red silk with gold particles and no text — the verse only fades in late. It reads as an empty or broken stretch.

Do this:
- The verse text ("And We created you in pairs", Surah An-Naba 78:8, and the blessing) must fade in early — at about 15% through the scene's scroll range.
- Shorten Scene Two's scroll distance to about 120vh so the scene doesn't linger empty.
- The particle video must visibly move while scrolling (or, if it falls back to the still, the still must zoom with the scroll).

## Fix 4 — Replace the scratch card with a film-slate clapperboard (no more scratching)

**Problem:** the scratch card leaves foil residue, the eraser trails cross out the label, a black dot is left at the edge, and it never fully clears.

Remove the scratch card completely — the canvas, the gold foil, the rub interaction, all of it — and build this instead:
- A film-slate clapperboard in dark maroon with gold edges and gold text. The top line reads "SCENE THREE" and the board reads "SAVE THE DATE" in large letters, with a small gold line under it: "Tap the clapper to reveal".
- The clapper arm (the striped top bar) is the button. When the guest taps it, the arm snaps down with a quick animation and a soft click, and the board flips/fades into a gold title card that reads: "Tuesday, 2 February 2027" (large), "25 Sha'ban 1448 · 7:00 PM onwards" and "Pande Garden, Amrai Lawn, Nagpur".
- Tapping the title card again flips it back to the clapperboard. Fully reversible.
- No canvas, no scratching, no residue — just a tap. It must work first time on a phone.

## Fix 5 — Remove the Share Invitation button

Remove the "SHARE INVITATION" button from the finale completely, and remove all of its code (the share title/text/URL logic). The finale is now only: the fireworks video, "With love & duas, Zaheer with Nargis", and the blessing line. Nothing else is added in its place.

## Fix 6 — Remove the embedded map, keep one "View on Map" button

**Problem:** the live embedded Google Map is too much on the page.

Do this:
- Remove the embedded Google Map iframe completely.
- Keep the venue address exactly as it is: "Pande Garden, Amrai Lawn, Ring Road, Jafar Nagar, Nagpur", and the February 2027 calendar with 2 February circled in gold.
- There is currently a duplicate "Get Directions" link — remove the duplicate. There must be exactly ONE map button in the venue section.
- That one button is labelled "View on Map" (gold outline, same style as the other buttons) and opens this link: `https://www.google.com/maps/dir/?api=1&destination=Pande+Garden,+Amrai+Lawn,+Ring+Road,+Jafar+Nagar,+Nagpur`

## Fix 7 — Music player must not be primed before entry

The music player must show the play state (not pause) before "Tap to Enter", and no audio must play or be primed before that tap. After the tap, the song starts and the player shows pause, exactly as it does now.

## Fix 8 — Thin black strip on the Gallery feature image

During upward scrolling a thin black strip appears at the top of the Scene Seven image. Fix it: the scene media must cover the full scene at every scroll position (overscan the image/video by a few pixels on all sides so no gap can ever show).

## Checklist — verify every line before you finish

- [ ] Scroll slowly on a real phone: every video scene moves frame by frame, forward and backward, no lag, no stutter, no stills.
- [ ] Scene changes are hard cuts from black. No crossfade, no split-slide, no next scene bleeding in early. Side-fill (desktop) shows the current scene only.
- [ ] Scene Two: the verse appears early in the scroll, no long empty stretch.
- [ ] The scratch card is gone. The clapperboard is there: tap the clapper, it snaps, the date title card appears; tap again, it flips back.
- [ ] No "Share Invitation" button anywhere on the page, and no share code left.
- [ ] No embedded map anywhere. Venue address + February calendar + exactly one "View on Map" button that opens Google Maps.
- [ ] Music does not play before "Tap to Enter". Player shows play state until entry.
- [ ] No black strip on the gallery image when scrolling up.
- [ ] Everything else is unchanged: names, dates, verse, family, gallery, countdown, music, colours, fonts.
