# Anti-Gravity Fix 3 — Muslim Venue Clip + Kids' Video Plays Fast on Phones

**Site live at:** https://weddingcardaamir.vercel.app/ (Fix 1 and Fix 2 already applied.)
**What this fix is:** two changes Ted asked for on 26 Dec 2026. Only these changes. Do not change anything else: no change to the names, dates, verse, gallery, countdown, song, colours or fonts, and no change to the scroll-scrub animation (scrolling still drives every video scene frame by frame, forward and backward; videos still never autoplay or loop).

## Fix 1 — Venue section: swap in the Muslim-concept clip

**Problem:** the venue section still shows the old lawn clip (maroon canopy, fairy lights), which reads as a Hindu ceremony setup. The replacement clip is ready.

Do this:
- Replace the venue clip `video/clip-4-venue-dusk.mp4` with `video/clip-4-venue-muslim.mp4` and its poster `video/posters/poster-4-venue-dusk.jpg` with `video/posters/poster-4-venue-muslim.jpg` (both in the updated assets pack; 720×1280, 4 seconds, no audio, watermark already cropped out, one continuous shot, no cuts). The new visual is a royal Muslim wedding hall: stone Islamic arches, glowing fanoos lanterns, a red-carpet aisle, and a large glowing crescent moon at the end, camera gliding forward.
- Remove every reference to the old venue clip and poster. The old lawn visual must not appear anywhere on the card.
- Everything else in the venue section stays exactly as it is: same pinned scroll-scrub (fully buffered before the scene, like the other clips), same hard cuts from black, same address, same February 2027 calendar with 2 February highlighted, same single "View on Map" button. Only the visual changes.

## Fix 2 — Kids' video: must start fast and visibly on phones

**Problem:** on a phone, tapping the play button in "A Special Invitation" looks like nothing happens. The video does play, but it starts too slowly and gives the guest no sign that it is loading.

Do this:
- Replace `video/kids-invitation.mp4` with the lighter file of the same name in the updated assets pack (same video, 37 seconds, 720p, now 5.0 MB instead of 9.7 MB, so it starts much faster on mobile data).
- Change the kids' video to `preload="auto"` so it is already buffered before the guest taps. If that slows the opening, start loading it when the guest scrolls near the section — but it must be ready to play the moment the section is on screen.
- On tap, immediately show a loading state (a gold spinner or "Loading…" in the play button area) until the first frame is actually playing, then hide it. The guest must never tap and see nothing happen.
- Make sure the whole video stage is tappable and no decorative overlay (film grain, falling petals, letterbox bars) sits above it intercepting touches. Decorative overlays must have `pointer-events: none`.
- Keep everything else about the section exactly as it is: tap to play only (no autoplay, no scroll-scrub, does not start when scrolled into view), plays with sound, background song pauses while it plays and resumes after, scrolling away pauses it, play button returns when it ends.

## Checklist — verify every line before you finish

- [ ] Venue section shows the new Muslim hall clip (arches, fanoos lanterns, glowing crescent, red carpet), scroll-scrubbed frame by frame like the other scenes, same address, calendar and single "View on Map" button. The old lawn/canopy visual appears nowhere.
- [ ] Kids' video: on a real phone, tapping play starts the video quickly with sound, with a visible loading state if it needs a moment. Background song pauses while it plays and resumes after. Scrolling away pauses it. It still never autoplays and never scrubs.
- [ ] The scrolling animation still works exactly as before on every video scene: frame by frame, forward and backward, no lag, no autoplay, no loops.
- [ ] Everything else is unchanged: names, dates, verse, gallery, countdown, music, colours, fonts.
