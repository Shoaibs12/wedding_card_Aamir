# Anti-Gravity Build Guide — Zaheer with Nargis Walima Invitation (Cinematic Film Design, v2)

**Goal:** one single-page, mobile-first wedding invitation website for the Walima Reception of Zaheer with Nargis — built like a short film, not like a card. This is a NEW design, deliberately different from the earlier wedding card. Do NOT reuse the envelope opening, the curtains, the white marble theme or the jasmine columns of that card. No mistakes: every date, venue, verse and rule below is final. Do not invent anything not listed here.

**Names:** Zaheer with Nargis. Groom: Mohammad Zaheer. Bride: Nargis Anjum. (Groom first — the hosts are the groom's parents.)
**Hosts:** Mrs. & Mr. Zahoor Mohammad Noor Mohammad — "Cordially invite you and your family to grace the auspicious occasion of the Walima Reception of their beloved son."
**Event:** Walima Reception — Tuesday 2 February 2027, 7:00 PM onwards. Venue: Pande Garden, Amrai Lawn, Ring Road, Jafar Nagar, Nagpur.
**Hijri date:** 25 Sha'ban 1448 (Umm al-Qura, verified). Tuesday 2 February 2027.
**Groom:** MOHAMMAD ZAHEER, S/o Zaheer Mohammad, Naik Road, Mahal, Nagpur.
**Bride:** NARGIS ANJUM, D/o Mubeen Khan, Khari, Post Ghorad, Tah. Bichhua, Dist. Chhindwara, M.P.
**Awaiting to welcome you:** Saleema Bi, Mohammad Shafi, Zafar Mohammad, Mazhar Mohammad, Nazar Mohammad & Mohammad Khizar.
**"We Look Forward to Your Gracious Presence and Blessings."**
**With Best Compliments from:** Saleema Bi, Mohammad Shafi, Zafar Mohammad, Mazhar Mohammad, Nazar Mohammad & Mohammad Khizar.
**Verse (only ONE verse in the whole invitation):** "And We created you in pairs" — Surah An-Naba 78:8. Arabic: وَخَلَقْنَاكُمْ أَزْوَاجًا. Blessing under it: "May Allah bless this union with endless love, mercy and barakah. May He fill their hearts with understanding, their home with peace and their journey together with countless blessings. Ameen Ya Rabbal Alameen."
**Countdown target:** Tuesday 2 February 2027, 7:00 PM IST.
**Google Calendar link:** `https://calendar.google.com/calendar/render?action=TEMPLATE&text=Walima+Reception+%E2%80%94+Zaheer+with+Nargis&dates=20270202T133000Z/20270202T153000Z&details=Walima+Reception%2C+7%3A00+PM+onwards&location=Pande+Garden%2C+Amrai+Lawn%2C+Ring+Road%2C+Jafar+Nagar%2C+Nagpur`

Build a single-page, mobile-first wedding invitation website for a Muslim wedding: **Zaheer (groom) with Nargis (bride)**. It must work perfectly on a phone browser first, and also look good on desktop. One page, scrolls top to bottom, no sign-in, no payment, no backend.

## The concept: "The Walima — A Royal Premiere"

This invitation is a short film. The guest does not open a card — they press play on a premiere. Every section is a **Scene**, shot like a film: a full-screen moving video background (made in Google Flow), cinematic black letterbox bars at the top and bottom, film grain over everything, and text that fades in like film credits. The whole card is dark, rich and golden — deep maroon and gold, like a royal cinema. This is the opposite of the earlier card's bright white marble.

- **Colours:** deep maroon #2A0E14 (backgrounds), maroon #5C1A24 (panels), gold #C9A227 (titles, foil, dividers), soft gold #B9975B (labels, borders), champagne #F5E6E0 (body text on dark), cream #FAF5EC (cards only where a light panel is needed).
- **Typography:** Great Vibes (the names, flowing gold calligraphy), Cormorant Garamond (headings), Jost (11px letterspaced uppercase labels, gold #B9975B), Amiri (Arabic verse). The names must look hand-written in gold, not set in a plain serif. No system serif, no emojis anywhere, no dark pill buttons — buttons are transparent with a 1px gold outline.
- **Film language:** every video scene has thin black letterbox bars top and bottom, a subtle film-grain overlay across the whole page, and text that fades up slowly like credits. Headings are small gold labels ("The Couple", "Sacred Blessing", "Save the Date"...) — the words "Scene One", "Scene Two" etc. must NEVER appear on the card (Ted, 26 Dec 2026); scene numbers in this guide are only for the guide. Motion is slow and smooth (60fps), never fast, never janky.
- **Scroll-scrub video (the core mechanic — this is how the videos work):** the videos do NOT autoplay and do NOT loop. Each video scene is pinned full-screen while the guest scrolls through it, and the scroll position drives the video frame by frame — scroll down and the video plays forward, scroll up and it rewinds. One continuous shot per scene, no cuts. The video IS the scroll.
- **Gold foil:** the names, the monogram and the headings use a gold gradient (light gold → deep gold → light gold) with a slow shimmer sweep when they first appear. It must look like foil, not flat yellow.
- **Living scene:** fine gold dust drifts across the whole page, rose petals fall gently and continuously in the background, a soft warm light glows behind the hero. Always subtle — alive, never busy — and it must never slow the page down.

## The video assets (Google Flow — 6 clips, 9:16, ~3.9 seconds each, scroll-scrubbed)

The clips are made in Google Flow by Ted (see `Google-Flow-Asset-Prompts-Zaheer-Nargis.md` for the exact prompts) and were received 9 Dec 2026 — all 6 were checked frame by frame and all 6 are used; none was ditched. Each clip is scrubbed by scroll — see "Scroll-scrub video" below. The files in this pack are already processed for the card: compressed to 720×1280 H.264, audio stripped (the site plays them muted), and Flow's small watermark star in the bottom-right corner cropped out. Each clip is ~3.9 seconds, 24fps, one continuous shot with no cuts (verified). A poster still for each clip is in `video/posters/` for the fallback. If a clip is missing when you build, use its poster frame and keep the layout — do not leave an empty black box.

| Clip | File | Scene | What it shows |
|---|---|---|---|
| 1 — Opening Hall | `video/clip-1-opening-hall.mp4` | Opening + hero background | Empty royal hall, maroon drapes, golden arches, chandeliers, rose petals drifting, camera gliding forward |
| 2 — The Couple, Alive | `video/clip-2-couple-alive.mp4` | Hero (the couple) | The standing illustration, slow push-in, petals falling, gold dust — faces stay still, no warping |
| 3 — The Ring Moment | `video/clip-3-ring-moment.mp4` | Gallery feature scene | The ring photo, slow push-in toward the hands, golden backlight — faces stay in profile, no warping |
| 4 — Venue at Dusk | `video/clip-4-venue-dusk.mp4` | Venue scene | Royal lawn at dusk, maroon and gold canopy, fairy lights, white and gold chairs, palm trees, camera moving forward |
| 5 — Golden Calligraphy Particles | `video/clip-5-calligraphy-particles.mp4` | Verse scene | Golden particle ribbons swirling on deep maroon silk — abstract, no readable text, no letters |
| 6 — Golden Finale | `video/clip-6-finale-fireworks.mp4` | Closing scene | Golden fireworks bursting over a palace silhouette, gold confetti falling |

### Scroll-scrub video (how the videos work — build this exactly)

This is the core mechanic of the whole card. Read it carefully — it is different from a normal video background.

- **No autoplay, no loop.** No video on this card ever plays by itself and no video ever loops. The guest's scroll is the only thing that moves the video.
- **Pinned scenes.** Each video scene is a pinned (position: sticky) full-screen section. The guest scrolls through about 200vh (2 screen heights) of scroll distance per clip while the video stays pinned on screen. (The clips are ~4 seconds each, not 8 — 200vh keeps the scrub at a natural, cinematic speed.)
- **Scroll drives the frames.** JavaScript maps the scene's scroll progress (0 to 1) to the video's currentTime (0 to its full duration). Scroll down = the video plays forward, frame by frame. Scroll up = the video rewinds, frame by frame. Scrolling back returns the video to its earlier frames — fully reversible, like everything else on this card.
- **Smooth it.** On scroll, record the target time; every animation frame (requestAnimationFrame), move the video's currentTime toward the target in small steps (a lerp/easing) so the scrubbing is smooth and not jumpy. If the browser stutters when setting currentTime directly, draw the video frames to a canvas instead — canvas rendering is smoother on phones.
- **Video setup.** Every video is muted, playsinline, preload="auto". The music is separate — it plays on its own from "Tap to Enter" and is never tied to the scroll.
- **Preload before the scene — FULLY buffered, not just preload="auto".** `preload="auto"` alone does NOT work on phones: the browser only buffers a little, so every frame seek stalls or fails and the scene falls back to a still. This was the live bug on 10 Dec 2026. Before a scene can be scrubbed, its video must be FULLY loaded into memory: load each clip with `fetch()` and turn it into a blob URL (`URL.createObjectURL`), or wait until the video's `readyState` is 4 (`HAVE_ENOUGH_DATA`) and the `canplaythrough` event has fired. Do not start scrubbing a scene until its video is fully buffered. The first clip (opening hall) must be fully buffered before "Tap to Enter" reveals the opening. Later clips start loading while the guest is in the previous scene and must be fully buffered before their scene is reached — never let the guest scroll into a scene whose video is not ready. If a video is not ready yet, show its poster frame (the matching still photo) with a slow zoom until it is.
- **Fallback.** If a video fails to load, or the browser cannot scrub smoothly, show the matching still photo with a slow scroll-linked Ken Burns zoom instead, so the scene still moves with the scroll and is never a dead still. The card must still work perfectly with stills.
- **Hard cuts between scenes — no crossfade.** No two videos are ever visible at the same time. Each scene ends with a quick fade to black (about 200 ms) at the end of its scroll range, and the next scene cuts in from black. Each scene's text fades out completely before the cut. On desktop (centred column with a blurred side-fill), the side-fill must always show the CURRENT scene only, never the next scene.
- **Text appears at fixed scroll points.** In each scene, the text arrives at set points in the scroll — for example, in the hero the names fade in at about 20% through the clip and "Scroll down" at about 60% — and fades out again when the guest scrolls back. Fully reversible. The verse in Scene Two must fade in EARLY, at about 15% through the scene, and Scene Two's scroll distance is about 120vh (shorter than the other scenes) so it never sits empty.
- **One continuous shot, no cuts.** Each clip must be a single continuous movement with no cuts and no sudden changes — because the guest scrubs through every frame, forward and backward. A cut or a jump in the clip will look broken when scrubbed. (This is why the Flow prompts say "one continuous shot" — the clips are made for scrubbing.)
- **Compressed for phones.** Videos are H.264, 720p vertical, low bitrate, so scrubbing stays smooth on a cheap phone.
- **Text appears at fixed scroll points.** In each scene, the text arrives at set points in the scroll — for example, in the hero the names fade in at about 20% through the clip and "Scroll down" at about 60% — and fades out again when the guest scrolls back. Fully reversible.

## Scenes in order

### Scene 0 — The Premiere (opening, no envelope, no curtains)

1. **Black screen, monogram.** The page opens on black. A gold "Z & N" monogram draws itself line by line with a shimmer (about 1.5 seconds), then the words "Zaheer with Nargis" fade in small beneath it, then "A Walima Premiere".
2. **The hall video plays.** Clip 1 (opening hall) fades in full-screen behind, letterbox bars top and bottom, film grain on. The camera glides through the hall.
3. **"Tap to Enter".** A thin gold-outline button, "Tap to Enter", appears at the bottom. Tapping it starts the music (the tap is a click, so the browser allows sound) and scrolls into Scene 1. The music must NOT start before this tap.
4. **No envelope. No curtains. No "Tap to Open".** This opening is completely different from the earlier card.

### Scene 1 — The Couple

- Clip 2 (the couple, alive) full-screen, letterbox bars, film grain. The names **"Zaheer with Nargis"** appear over it like a film title in large gold calligraphy (Great Vibes, "with" in italic), then a small gold line: "Walima Reception". A small **"Scroll down"** with a chevron. NO dates on this scene.
- The video slowly pushes in as the guest scrolls (parallax).

### Scene 2 — The Verse

- Clip 5 (golden calligraphy particles) full-screen, dark. The verse appears over it like credits: Arabic وَخَلَقْنَاكُمْ أَزْوَاجًا, then "And We created you in pairs" (Surah An-Naba 78:8), then the blessing. This is the ONLY verse/dua in the whole invitation — do not add any other dua, verse or blessings sheet anywhere.

### Scene 3 — The Date (film-slate clapperboard — tap to reveal, NO scratch card)

- A film-slate clapperboard in dark maroon with gold edges and gold text. The top line reads "SCENE THREE" and the board reads "SAVE THE DATE" in large letters, with a small gold line under it: "Tap the clapper to reveal". Above the board, the label "Scene Three — Save the Date".
- The clapper arm (the striped top bar) is the button. When the guest taps it, the arm snaps down with a quick animation and a soft click, and the board flips/fades into a gold title card that reads: "Tuesday, 2 February 2027" (large), "25 Sha'ban 1448 · 7:00 PM onwards" and "Pande Garden, Amrai Lawn, Nagpur".
- Tapping the title card again flips it back to the clapperboard. Fully reversible. No canvas, no scratching, no residue — just a tap.

### Scene 4 — The Event

- Event details on a dark panel with a gold border: Walima Reception, Tuesday 2 February 2027, 7:00 PM onwards, Pande Garden, Amrai Lawn, Ring Road, Jafar Nagar, Nagpur. Hosts: "Mrs. & Mr. Zahoor Mohammad Noor Mohammad". Below it, the groom and bride lines: "MOHAMMAD ZAHEER, S/o Zaheer Mohammad, Naik Road, Mahal, Nagpur" and "NARGIS ANJUM, D/o Mubeen Khan, Khari, Post Ghorad, Tah. Bichhua, Dist. Chhindwara, M.P." Add to Google Calendar button (the link above).
- **No dress code section.** No dress code was given for this Walima. Do not invent one.

### Scene 5 — The Countdown

- Hold-the-moon countdown to Tuesday 2 February 2027, 7:00 PM IST (see Feature 1). The digits are split-flap style — each digit flips over when it changes, like a station clock.

### Scene 6 — The Venue

- Clip 4 (venue, Muslim wedding concept — `video/clip-4-venue-muslim.mp4`, replacing the original royal-lawn clip which read as a Hindu ceremony setup; Ted, 26 Dec 2026) full-screen, letterbox bars. The visual is a royal Muslim wedding reception at dusk: deep maroon and gold drapes on Islamic pointed arches, glowing fanoos lanterns, crescent moon, geometric Islamic patterns, jasmine and roses — no mandap canopy, no marigold. Over it: the venue address and a small February 2027 calendar with 2 February highlighted, plus ONE gold-outline button labelled "View on Map" that opens Google Maps navigation to "Pande Garden, Amrai Lawn, Ring Road, Jafar Nagar, Nagpur" (`https://www.google.com/maps/dir/?api=1&destination=Pande+Garden,+Amrai+Lawn,+Ring+Road,+Jafar+Nagar,+Nagpur`). NO embedded live map on the page.

### Scene 7 — The Gallery

- Clip 3 (the ring moment) plays as a full-screen feature first, then the 6 pictures in a 2×2 grid on phones too (2 per row, same 3:4 shape, object-fit cover). Order: ring-ceremony, couple-hands-ring, couple-hands-henna, couple-standing-illustration, couple-seated-verse, welcome-board. Tapping any photo opens the full-screen lightbox (see Feature 7). The hands photo `couple-hands-ring.jpg` is a landscape picture that was stored rotated sideways; the pack file has been corrected upright (landscape 1676×939, groom left, bride right). In the grid cell, object-fit cover centred on the joined hands and bouquet; in the lightbox, the full landscape photo upright, no rotation (Ted, 26 Dec 2026: it appeared tilted on the live card).

### Scene 8 — The Family

- "Awaiting to welcome you": Saleema Bi, Mohammad Shafi, Zafar Mohammad, Mazhar Mohammad, Nazar Mohammad, Mohammad Khizar & Sohail Sheikh. Then "We Look Forward to Your Gracious Presence and Blessings." Then "With Best Compliments from:": Saleema Bi, Mohammad Shafi, Zafar Mohammad, Mazhar Mohammad, Nazar Mohammad & Mohammad Khizar, Mohammad Uzair & Hina Khan, Mohammad Zubair & Zeenat Parveen, Mohammad Umair Kashif, Mohammad Aamir, Mohammad Zaki Muzaffar, Mohammad Zaheen Muzaffar, Ruhi Mehjabeen, Mohammad Shafaat, Mohammad Ashar Adeeb, Mohammad Muddassir, Mohammad Sujat, Mantasha Firdous, Zunaira Kulsum, Mahireen Firdous, Mohammad Zohain. (Names confirmed by Ted 26 Dec 2026; Sohail Sheikh goes right after Mohammad Khizar in the Awaiting list only.)

### Scene 8B — A Special Invitation (the kids' video, tap to play only)

- Heading "A Special Invitation", small gold line "Tap to play". The video `video/kids-invitation.mp4` (37 seconds, landscape 16:9, H.264 with sound; poster `video/posters/poster-kids-invitation.jpg`) shows the kids (Daniyal, Yazdaan & Osama, and the baby at the end) inviting the guests to the wedding.
- **Tap to play ONLY.** No autoplay, no scroll-scrub, and it must NOT start when scrolled into view. Before playing: poster frame with a gold play button in the centre, gold border, letterbox bars, film grain. The frame is 16:9 landscape, full width of the card column — do not crop it to portrait.
- Tapping plays it WITH sound; tapping again pauses; when it ends, the play button comes back for replay. While it plays, the background song pauses; when it ends or is paused, the song resumes. Scrolling away while it plays pauses it (and resumes the song).

### Scene 9 — Send a Message

- Heading "Send a Message", subtext "Leave a dua or a wish for Zaheer with Nargis.", two reply chips above the fields — "Joyfully Accepts" and "Regretfully Declines" — tapping one fills the message field with that reply, two fields ("Your name", "Your message") and a "Send via WhatsApp" button in the standard thin gold-outline style. Tapping it opens WhatsApp with the guest's message prefilled — text: "Assalamu Alaikum! [their name] sends duas and best wishes for Zaheer with Nargis: [their message]" — via `https://api.whatsapp.com/send?text=` so the guest picks the recipient. Then show a toast: "Thank you for your duas!" Do not add any phone number — none has been given.

### Scene 10 — The Finale

- Clip 6 (golden finale) full-screen, letterbox bars, film grain. Over it: "With love & duas, Zaheer with Nargis" and a short Shukran line: "May Allah bless this union with endless love, mercy and barakah. Ameen." A faint "Z & N" monogram watermark behind the closing. This is the final gate — the end credits of the film. NO Share Invitation button anywhere on the card.

### Link preview (WhatsApp) — invisible tags only, nothing visible changes

- The file `og-image.jpg` (1200×630, supplied) lives in the website root, next to index.html, served at the site's root URL as `/og-image.jpg`. It is NOT shown anywhere on the page. It shows Zaheer with Nargis, their names in gold and the venue on a deep maroon background — and NO date on it.
- Inside `<head>`, right after the existing `<title>Wedding Invitation — Zaheer with Nargis</title>`, add exactly:
  - `<meta name="description" content="Pande Garden, Amrai Lawn · Nagpur">`
  - `<meta property="og:title" content="Zaheer with Nargis · Walima">`
  - `<meta property="og:description" content="Pande Garden, Amrai Lawn · Nagpur">`
  - `<meta property="og:image" content="https://<the-site-domain>/og-image.jpg">` plus `og:image:width` 1200 and `og:image:height` 630 (use the real deployed domain)
  - `<meta property="og:url" content="https://<the-site-domain>/">` and `<meta property="og:type" content="website">`
  - `twitter:card` summary_large_image, `twitter:title` "Zaheer with Nargis · Walima", `twitter:description` "Pande Garden, Amrai Lawn · Nagpur" and `twitter:image` as above.
- The preview shows NO date anywhere — not on the image, not in the description. The date stays everywhere on the website itself.
- Do NOT change anything visible on the page for this: no change to design, layout, text, photos, music or any section.

### Features (build all of them)

1. **Hold-the-moon countdown.** A moon graphic the guest holds (press and hold) — while held, the countdown numbers appear: days, hours, minutes, seconds to Tuesday 2 February 2027, 7:00 PM IST. The digits are split-flap style — each digit flips over when it changes. Releasing hides them again.
2. **Film-slate clapperboard date reveal.** A dark maroon clapperboard with gold text ("SCENE THREE", "SAVE THE DATE", "Tap the clapper to reveal"). Tapping the clapper arm snaps it down and flips the board into a gold title card with the date, Hijri date, time and venue. Tapping again flips it back. No scratching, no canvas, no residue.
3. **Add to Google Calendar.** The button on the event scene opens the Google Calendar link above.
4. **Scatter petals — ambient only.** Rose petals fall gently and continuously across the whole page. There is no "Scatter the petals" button on this card (that was the earlier card).
5. **Send Message section.** See Scene 9 (with RSVP reply chips).
7. **Lightbox gallery.** Tapping any gallery photo opens it full-screen on a dark backdrop, with a close button, left/right arrows to move between photos, and a small caption naming the moment. Swiping works on phones.
8. **Music player.** A small elegant player, bottom-right, appears after "Tap to Enter": a round gold-outline button with an animated equalizer (three bars that dance while the song plays, still when paused), and next to it the song name in small gold letters: "Bismillah — Salim Sulaiman". Tapping toggles pause/play.
9. **Scroll progress.** A thin gold line at the very top of the screen fills from left to right as the guest scrolls, showing how far through the invitation they are.
9. **"View on Map" button.** One gold-outline button in the venue scene that opens Google Maps navigation to the venue (see Scene 6). No embedded live map on the page.

### Music rules (hard rules, do not break them)

- There is **ONE song**: `music/walima-song.mp3` — "Bismillah" by Salim Sulaiman, Kailash Kher & Munawar Masoom (Coke Studio @ MTV, Season 3), 390 seconds. It starts at the verse (the long intro is already cut — the file starts where the verse starts, at 3:15 of the original). Do not add any other song.
- **The music starts when the guest taps "Tap to Enter".** That tap is a click, so the browser allows the sound. The music must NOT start when the page first loads, before the tap.
- The song loops (when it ends, it starts again from the beginning).
- Volume about half.

### Scroll behaviour (hard rule)

- All scroll animations are **fully reversible** — scrolling back returns every scene, including the finale, to its original position. Nothing stays stuck or half-open.
- Video scenes are scrubbed by scroll (see Scroll-scrub video): scrolling down plays the video forward frame by frame, scrolling up rewinds it. The video never plays by itself and never loops.

### Top 1% standard — what makes this card one of the best (do all of these)

This is not a basic invitation. It must feel like one of the best wedding cards ever made — the kind guests screenshot and forward. Judge every scene against this standard:

- **It opens like a short film.** Black screen, drawing "Z & N" monogram, theatre dim, the hall video gliding forward, the names appearing like a film title. The first 5 seconds must give goosebumps.
- **It moves like a film, not a slideshow.** Every scene reveals on scroll with a soft fade and a gentle rise, staggered so text arrives line by line. Videos parallax at different speeds from the text. Motion is smooth (60fps), never janky, and fully reversible.
- **Typography is the design.** The names in flowing gold calligraphy (Great Vibes) with a foil shimmer, headings in Cormorant Garamond, labels in letterspaced Jost, Arabic in Amiri. Nothing set in a system font anywhere.
- **Gold foil everywhere it matters.** Names, monogram, headings and dividers use a real gold gradient with a slow shimmer sweep. It must look like foil on paper, not flat yellow.
- **Every detail is considered.** Letterbox bars and film grain on every video scene. A thin gold scroll-progress line at the top. Ornamental gold dividers between scenes. A faint "Z & N" monogram watermark behind the closing. The countdown flips like a station clock. The gallery opens in a full-screen lightbox. The venue has a live map with directions. The reply has "Joyfully Accepts / Regretfully Declines" chips. The music player shows an equalizer that dances while the song plays.
- **It feels alive.** Gold dust drifts, light glows, petals fall gently in the background — always subtle, never busy.
- **It is fast and flawless on a cheap phone.** All images and videos preloaded before the reveal, animations use transform/opacity only (no layout jank), videos compressed for mobile, nothing blocks scrolling, nothing overlaps, nothing clips. Test on a real phone: open, tap to enter, scroll top to bottom and back, tap every button, play the song, open the lightbox, scratch the ticket, hold the moon. Everything must work first time.

### Do NOT

- Do not build an envelope opening or curtains — that was the earlier card. This card opens like a film premiere.
- Do not use the white-marble theme, jasmine columns or the bright airy look of the earlier card. This card is dark, cinematic, maroon and gold.
- Do not add a second verse, dua or blessings sheet — only the one verse above.
- Do not add a dress code — none was given.
- Do not invent parent names, family names, a dress code, a WhatsApp number, or a message from the couple. Use only the names and details listed at the top of this guide.
- Do not use the welcome-board image's text anywhere else on the page — it says "Zaheer & Nargis" and "February 02, 2027" baked into the image; that is fine inside the image itself, but the page text must always read "Zaheer with Nargis" and the date as "Tuesday, 2 February 2027".
- Do not bake text into any video. All words come from the website, never from the video.
- Do not use any Hindu imagery (no Ganesh, diya, elephants, toran) — Muslim aesthetic only.
- Do not use placeholder photos. All 6 pictures are real/supplied.
- Do not put text overlapping graphics. Do not use emojis anywhere. Do not use dark pill buttons.

## Assets

### Music (use this one song only)
| File | Use | Notes |
|---|---|---|
| `music/walima-song.mp3` (390 s) | Background music, loops | "Bismillah" by Salim Sulaiman, Kailash Kher & Munawar Masoom (Coke Studio @ MTV Season 3). Starts at the verse — the intro before 3:15 is already cut. |

### Videos (Google Flow — 6 clips, made by Ted, received 9 Dec 2026, all 6 checked and used; see `Google-Flow-Asset-Prompts-Zaheer-Nargis.md`)
| File | Use | Notes |
|---|---|---|
| `video/clip-1-opening-hall.mp4` (~3.9 s) | Opening + hero background | Empty royal hall, camera gliding forward |
| `video/clip-2-couple-alive.mp4` (~3.9 s) | Hero (the couple) | Standing illustration, slow push-in, faces still |
| `video/clip-3-ring-moment.mp4` (~3.9 s) | Gallery feature scene | Ring photo, slow push-in toward the hands |
| `video/clip-4-venue-dusk.mp4` (~3.9 s) | Venue scene | Royal lawn at dusk, camera moving forward |
| `video/clip-5-calligraphy-particles.mp4` (~3.9 s) | Verse scene | Golden particle ribbons, no readable text |
| `video/clip-6-finale-fireworks.mp4` (~3.9 s) | Closing scene | Golden fireworks over palace silhouette |
All 6 clips: 720×1280 H.264, 24fps, no audio, Flow watermark cropped out, no cuts. Poster stills in `video/posters/` (fallback if a video fails to load).

### Pictures (use these 6 — no placeholders)
| File | What it is | Use |
|---|---|---|
| `photos-couple/ring-ceremony.jpg` (1086×1448) | REAL photo: groom putting the ring on the bride's finger, golden backlight | Gallery, first + feature scene poster |
| `photos-couple/couple-hands-ring.jpg` (1676×939, landscape, corrected upright 26 Dec 2026) | REAL photo: groom's hand holding the bride's henna hand with the ring, bouquet | Gallery (grid crops to the joined hands; lightbox shows full landscape) |
| `photos-couple/couple-hands-henna.jpg` (1071×1469) | REAL photo: bride's henna hands with bangles resting on the groom's arm | Gallery |
| `photos-couple/couple-standing-illustration.jpg` (1087×1447) | Illustration: couple standing, groom in pink sherwani + turban, bride in pink dupatta | Gallery + first frame for Flow clip 2 |
| `photos-couple/couple-seated-verse.jpg` (1136×1385) | Illustration: couple seated on a throne with "And We created you in pairs" (An-Naba 78:8) | Gallery |
| `photos-couple/welcome-board.jpg` (1024×1536) | Welcome board design: "WELCOME TO THE WALIMA OF Zaheer & Nargis", February 02, 2027 | Gallery, last |

### Preview image
| File | Use |
|---|---|
| `og-image.jpg` (1200×630) | Link preview only. Website root, next to index.html. Zaheer with Nargis in gold on deep maroon, venue, NO date. Not shown on the page. |

## Checklist — verify every line before you finish

- [ ] First screen is black with the gold "Z & N" monogram drawing itself (~1.5 seconds), then the hall video fades in with letterbox bars and film grain, then "Tap to Enter". NO envelope, NO curtains, NO "Tap to Open".
- [ ] Scroll-scrub works on a real phone: scrolling down plays each video forward frame by frame, scrolling up rewinds it, the video never plays by itself and never loops. Each clip is one continuous shot with no cuts. No lag, no stutter, no stills — every video is fully buffered before its scene.
- [ ] Scene changes are hard cuts from black. No crossfade, no split-slide, no next scene bleeding in early. Side-fill (desktop) shows the current scene only.
- [ ] No music plays before "Tap to Enter". The moment it is tapped, the song starts by itself and loops. The player shows the play state (not pause) until entry.
- [ ] Hero: clip 2 (couple, alive) full-screen, names "Zaheer with Nargis" like a film title in gold calligraphy, "Walima Reception" below, "Scroll down". NO dates on this scene.
- [ ] Verse scene: only ONE verse — "And We created you in pairs" (An-Naba 78:8) over the golden particles video, with the blessing. No other dua anywhere. The verse fades in early (about 15% through the scene), no long empty stretch.
- [ ] Clapperboard date reveal: tap the clapper, it snaps, the date title card appears (Tuesday, 2 February 2027 · 25 Sha'ban 1448 · 7:00 PM onwards · Pande Garden, Amrai Lawn, Nagpur); tap again, it flips back. No scratch card anywhere.
- [ ] Event scene: Walima Reception, Tuesday 2 February 2027, 7:00 PM onwards, Pande Garden, Amrai Lawn, Ring Road, Jafar Nagar, Nagpur. Hosts "Mrs. & Mr. Zahoor Mohammad Noor Mohammad". Groom and bride lines with full addresses. Add to Google Calendar button works.
- [ ] Countdown counts down to Tuesday 2 February 2027, 7:00 PM IST, with split-flap digits that flip when they change.
- [ ] Venue scene: clip 4 (venue at dusk) full-screen, address, February 2027 calendar with 2 February highlighted, exactly ONE "View on Map" button that opens Google Maps. NO embedded map anywhere.
- [ ] Gallery: clip 3 feature scene, then 6 pictures, 2 per row on phones too, same 3:4 shape, object-fit cover. Tapping any photo opens the full-screen lightbox with arrows and captions. No placeholder anywhere. No black strip on the feature image when scrolling up.
- [ ] Family scene: hosts, "Awaiting to welcome you" with all six names, "We Look Forward to Your Gracious Presence and Blessings.", "With Best Compliments from:" with the six names.
- [ ] Send Message: "Joyfully Accepts" / "Regretfully Declines" chips fill the message, name + message fields, opens WhatsApp with the text prefilled, toast "Thank you for your duas!". No phone number added.
- [ ] Finale: clip 6 (golden finale) full-screen, "With love & duas, Zaheer with Nargis", "Z & N" watermark behind the closing. NO Share Invitation button anywhere on the page.
- [ ] Link preview: page source contains the og:title, og:description and og:image tags, and `/og-image.jpg` loads. The preview shows NO date — not on the image, not in the description.
- [ ] Music player toggles pause/play, equalizer dances while playing, song name "Bismillah — Salim Sulaiman" shown.
- [ ] Thin gold scroll-progress line fills at the top as the guest scrolls.
- [ ] All scroll animations are fully reversible, including the finale.
- [ ] No emojis, no dark pill buttons, no text overlapping graphics, no Hindu imagery, no invented details.
- [ ] TOP 1% CHECK: open it on a real phone, tap to enter, scroll top to bottom and back, tap every button, play the song, open the lightbox, tap the clapperboard, hold the moon. Everything works first time, nothing janks, nothing overlaps, nothing clips. It must feel like a film, not like the earlier card.

## Notes for Ted (not for Anti-Gravity)

- **New design (9 Dec 2026):** the first version of this guide was too similar to the Rahil & Aiman card (envelope, curtains, white marble). This v2 is a complete redesign — a cinematic film ("A Royal Premiere") with Google Flow video backgrounds, letterbox bars, film grain, scenes instead of sections, and a dark maroon-and-gold look. Nothing from the earlier card's opening or theme is reused.
- **Scroll-scrub (9 Dec 2026, Ted):** the Flow videos are used frame by frame — scrolling drives the video forward and backward, they do NOT autoplay or loop. Each scene is pinned while the guest scrolls through its ~4 seconds. See the "Scroll-scrub video" section in the guide. The clips must be one continuous shot with no cuts, because the guest scrubs through every frame.
- **Google Flow clips — RECEIVED 9 Dec 2026, all 6 kept, none ditched.** Ted generated all 6 clips from the Flow prompts and sent them via Google Drive. Muse checked every clip frame by frame: all are 9:16, ~3.9 seconds, 24fps, one continuous shot with no cuts, no garbled text, no face warping. The couple clip's faces stay still, the particles clip forms abstract ribbons with no readable text. The clips in this pack are already processed for the card: compressed to 720×1280, audio stripped, and Flow's small watermark star in the bottom-right corner cropped out. Originals (1080×1920 with audio) are kept in the working folder, not in the pack. If a clip ever needs regenerating, the prompts are in `Google-Flow-Asset-Prompts-Zaheer-Nargis.md`.
- **DEPLOYED 10 Dec 2026:** https://weddingcardaamir.vercel.app/ — built from this guide, live and checked. All content is correct (names, dates, verse, family, gallery, countdown, music).
- **FIX 1 (10 Dec 2026, Ted):** the live site's scroll-scrub videos lag on a real phone and don't play at all in a desktop browser (scenes fall back to stills) — because `preload="auto"` does not fully load the videos on phones, so every frame seek stalls. Fix: fully buffer each clip into memory (fetch → blob URL, or wait for `readyState` 4 + `canplaythrough`) before its scene, load one scene early, and keep a scroll-linked Ken Burns fallback. Also in Fix 1: hard cuts from black between scenes (no crossfade, no split-slide), Scene Two verse fades in early (no empty stretch), the scratch card is replaced by a film-slate clapperboard tap-to-reveal, the Share Invitation button is removed, the embedded map is removed (one "View on Map" button only), the music player must show play state until entry, and the thin black strip on the gallery image is fixed. See `Anti-Gravity-Fix-1-Scroll-Lag-Scratch-Map-Share.md` — paste it onto the existing build. Fix 1 was applied and redeployed (clapperboard with "SCENE THREE" top line confirmed live 26 Dec 2026).
- **FIX 2 (26 Dec 2026, Ted):** five changes. (1) Scene Six venue visual reads as Hindu (mandap-like canopy) — replace clip 4 with a Muslim wedding concept clip (Islamic arches, fanoos lanterns, crescent moon, geometric patterns, jasmine/roses; Flow prompt is Clip 7 in the Flow prompts file; Ted generates it, Muse processes it as `video/clip-4-venue-muslim.mp4`). (2) Add the kids' invitation video as a new "A Special Invitation" section after The Family — tap-to-play ONLY, no autoplay, no scroll-scrub; background song pauses while it plays and resumes after; scrolling away pauses it. Video received 26 Dec 2026 (.mov HEVC 1080p, 37s, 50 MB; Daniyal, Yazdaan & Osama + baby meow ending, with a CarryMinati meme insert around 24s kept as Ted sent it), converted to `video/kids-invitation.mp4` (720p H.264, 9.7 MB) with poster. (3) Blessing names confirmed by Ted 26 Dec 2026: "Awaiting to welcome you" gains "& Sohail Sheikh" right after Mohammad Khizar; "With Best Compliments from" keeps the original six and adds Uzair & Hina Khan, Zubair & Zeenat Parveen, Umair Kashif, Aamir, Zaki Muzaffar, Zaheen Muzaffar, Ruhi Mehjabeen, Shafaat, Ashar Adeeb, Muddassir, Sujat, Mantasha Firdous, Zunaira Kulsum, Mahireen Firdous, Zohain. (4) Remove every "Scene One/Two/..." label from the card, keep only the headings; clapperboard top line "SCENE THREE" → "ZAHEER WITH NARGIS". (5) Hands photo `couple-hands-ring.jpg` was a landscape picture stored rotated sideways (portrait 939×1676); corrected upright to landscape 1676×939 in the pack 26 Dec 2026. See `Anti-Gravity-Fix-2-Venue-Kids-Names-Labels-Ring.md`. Still owed: Ted generates the Muslim venue clip in Flow (Clip 7 prompt) and sends it to Muse to process before the fix is pasted final. Ted also sent a dress-code screenshot from the Aiman card on 26 Dec — purpose unconfirmed (asked; do not add a dress code to the Walima card unless Ted supplies the text).
- **Map pin spelling (check with the family):** the Google Maps pin for the venue reads "Pandey Lawn (NEW PANDEY GARDEN…)" while the invitation says "Pande Garden". The invitation keeps Ted's spelling for now — only change it if the family confirms "Pandey".
- **Vercel project name:** the deployed link is `weddingcardaamir.vercel.app` — "aamir" is not in the couple's names. If that was a typo when the project was created, rename the Vercel project; if it was intentional, ignore this.
- **Song:** "Bismillah" by Salim Sulaiman, Kailash Kher & Munawar Masoom (Coke Studio @ MTV Season 3). Ted's exact YouTube link is blocked for download, so the same song was taken from the Coke Studio upload. The verse starts at 3:15 exactly as Ted guessed (measured). The file starts at the verse, 390 seconds, loops.
- **Still missing from the family** (add only when supplied): a dress code, a WhatsApp number for Send Message (guests pick the recipient for now), a message from the couple.
- **Hosting:** deploy on Vercel (same as the Rahil & Aiman card) and use the real domain in the og:image / og:url tags.
- **WhatsApp cache:** after the first deploy, share the link with `?v=2` the first time to force a fresh preview.
