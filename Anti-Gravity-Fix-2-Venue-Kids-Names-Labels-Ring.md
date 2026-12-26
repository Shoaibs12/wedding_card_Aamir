# Anti-Gravity Fix 2 — Muslim Venue Visual, Kids' Invitation Video, Blessing Names, No "Scene" Labels, Ring Photo Upright

**Site live at:** https://weddingcardaamir.vercel.app/ (Fix 1 already applied: clapperboard date reveal, no Share button, no embedded map.)
**What this fix is:** five changes Ted asked for on 26 Dec 2026. Only these changes. Do not change anything else: no change to the names, dates, verse, gallery order, countdown, song, colours or fonts, and no change to the scroll-scrub animation (scrolling still drives every video scene frame by frame, forward and backward; videos still never autoplay or loop).

## Fix 1 — Scene Six venue visual: Muslim wedding concept

**Problem:** the current venue clip (royal lawn with a maroon canopy) reads as a Hindu ceremony setup. The visual must be a Muslim wedding concept instead.

Do this:
- Replace the venue clip `video/clip-4-venue-dusk.mp4` with the new clip `video/clip-4-venue-muslim.mp4` and its poster `video/posters/poster-4-venue-muslim.jpg` (both are added to the project assets; the new clip is generated in Google Flow and processed the same way as the others: 720×1280, no audio, watermark cropped, one continuous shot, no cuts).
- The new visual is a royal Muslim wedding reception at dusk: deep maroon and gold drapes on Islamic pointed arches, glowing fanoos lanterns, a crescent moon, geometric Islamic patterns, jasmine and roses. No mandap-style canopy, no marigold garlands.
- Everything else in the venue section stays exactly as it is: same pinned scroll-scrub, same hard cuts from black, same address, same February 2027 calendar with 2 February highlighted, same single "View on Map" button. Only the visual changes.

## Fix 2 — New section: the kids' invitation video (tap to play only)

Add a new section after The Family section and before the Wishes & Duas (Send a Message) section.

- Heading: "A Special Invitation". Small gold line under it: "Tap to play".
- The video file is `video/kids-invitation.mp4` with poster `video/posters/poster-kids-invitation.jpg` (both added to the project assets; 37 seconds, landscape 16:9, H.264 with sound). It shows the kids (Daniyal, Yazdaan & Osama, and the baby at the end) inviting the guests to the wedding.
- **Tap to play ONLY.** No autoplay, no scroll-scrub, and it must NOT start when the guest scrolls it into view. It only plays when the guest taps it.
- Before playing, it shows the poster frame with a gold play button in the centre, inside a gold border with letterbox bars and film grain, like the other scenes. The frame is 16:9 landscape, full width of the card column — do not crop it to portrait.
- Tapping plays the video WITH its sound. Tapping again pauses it. When it ends, the play button comes back so the guest can replay it.
- While the kids' video is playing, the background song pauses. When the kids' video ends or is paused, the background song resumes.
- If the guest scrolls away while the kids' video is playing, it pauses (and the background song resumes).

## Fix 3 — Blessing names (family section)

Two changes in The Family section. Keep the existing names exactly as they are; only add what is written here. Same gold styling and layout as the existing names. Nothing else in the section changes.

**"Awaiting to welcome you"** becomes exactly:
> Saleema Bi, Mohammad Shafi, Zafar Mohammad, Mazhar Mohammad, Nazar Mohammad, Mohammad Khizar & Sohail Sheikh

(Sohail Sheikh is added right after Mohammad Khizar.)

**"With Best Compliments from:"** becomes exactly:
> Saleema Bi, Mohammad Shafi, Zafar Mohammad, Mazhar Mohammad, Nazar Mohammad & Mohammad Khizar, Mohammad Uzair & Hina Khan, Mohammad Zubair & Zeenat Parveen, Mohammad Umair Kashif, Mohammad Aamir, Mohammad Zaki Muzaffar, Mohammad Zaheen Muzaffar, Ruhi Mehjabeen, Mohammad Shafaat, Mohammad Ashar Adeeb, Mohammad Muddassir, Mohammad Sujat, Mantasha Firdous, Zunaira Kulsum, Mahireen Firdous, Mohammad Zohain

## Fix 4 — Remove every "Scene One / Scene Two / ..." label from the card

**Problem:** the card shows labels like "Scene One · The Couple" and "Scene Two · Sacred Blessing". Those "Scene" words are not wanted on the card.

Do this — remove the "Scene" part everywhere it appears on the card, keep only the heading:
- "Scene One · The Couple" → "The Couple"
- "Scene Two · Sacred Blessing" → "Sacred Blessing"
- "Scene Three — Save the Date" → "Save the Date"
- The clapperboard top line "SCENE THREE" → "ZAHEER WITH NARGIS"
- "Scene Four — The Event" → "The Event"
- "Scene Five — The Countdown" → "The Countdown"
- "Scene Six — The Venue" → "The Venue"
- "Scene Seven — The Gallery" → "The Gallery"
- "Scene Eight — The Family" → "The Family"
- "Scene Nine — Wishes & Duas" → "Wishes & Duas"
- "Scene Ten — The Finale" → "The Finale"
- The words "Scene One", "Scene Two", etc. must not appear anywhere on the card — not in headings, not in labels, not in alt text that guests can see. (The scene numbers in the build guide are only for the guide, never for the card.)

## Fix 5 — Ring/hands photo upright (it was sideways)

**Problem:** the hands photo (`photos-couple/couple-hands-ring.jpg` — groom's hand holding the bride's henna hand with the bouquet) appears tilted/sideways on the card. It is a landscape picture that was stored rotated into a portrait frame.

Do this:
- Use the corrected file `photos-couple/couple-hands-ring.jpg` from the updated assets pack. It has already been rotated upright: landscape 1676×939, groom's sherwani on the left, the joined hands in the centre, bride's hair hanging vertically on the right. Do not rotate it again, do not re-encode it, do not change the file.
- In the gallery grid (3:4 portrait cell), keep `object-fit: cover` centred on the joined hands and bouquet, so the crop shows the hands, not the edges.
- In the lightbox, show the full landscape photo, upright, heads/hands the right way up, no rotation or transform.

## Checklist — verify every line before you finish

- [ ] Venue section shows the new Muslim-concept visual (Islamic arches, fanoos lanterns, crescent moon), scroll-scrubbed like before, same address, calendar and single "View on Map" button. No mandap canopy, no marigold.
- [ ] Kids' invitation section sits after The Family and before Wishes & Duas. It does NOT autoplay and does NOT scrub — it only plays when tapped, with sound, in a 16:9 landscape frame, and the background song pauses while it plays and resumes after. Scrolling away pauses it.
- [ ] Blessing names: "Awaiting to welcome you" ends "...Mohammad Khizar & Sohail Sheikh". "With Best Compliments from" has the original six names followed by Uzair & Hina Khan, Zubair & Zeenat Parveen, Umair Kashif, Aamir, Zaki Muzaffar, Zaheen Muzaffar, Ruhi Mehjabeen, Shafaat, Ashar Adeeb, Muddassir, Sujat, Mantasha Firdous, Zunaira Kulsum, Mahireen Firdous, Zohain — exactly as written in Fix 3, same styling.
- [ ] No "Scene One / Scene Two / ..." text anywhere on the card. Headings read The Couple, Sacred Blessing, Save the Date, The Event, The Countdown, The Venue, The Gallery, The Family, A Special Invitation, Wishes & Duas, The Finale. Clapperboard top line reads "ZAHEER WITH NARGIS".
- [ ] Hands photo (`couple-hands-ring.jpg`, corrected landscape file) is upright in the gallery grid (cropped to the joined hands) and full landscape in the lightbox. No tilt, no sideways.
- [ ] The scrolling animation still works exactly as before: scrolling drives every video scene frame by frame, forward and backward, no lag, no autoplay, no loops.
- [ ] Everything else is unchanged: names, dates, verse, gallery order, countdown, music, colours, fonts.
