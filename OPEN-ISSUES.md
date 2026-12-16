# Open issues

Problems that have been seen but not yet fixed. When one is fixed, move the fix into the checklist (README.md), note it in CHANGELOG.md, and delete it from this list.

## 1. Blob at the seam corner of every part
- **Seen (runs 3 and 4):** a small ragged blob at the same corner of every flow tile, on the back edge where each layer starts and ends (the seam, placed at the back). Visible on top surfaces, not only the first layer.
- **Settings in use when seen:** pressure advance 0.025 (default, untuned), retraction 0.8 mm, z-hop 0.4 mm, wipe on, nozzle 210 °C (215 °C first layer).
- **Likely causes, most likely first:** pressure advance not tuned for this printer and filament; retraction and push-back amounts not tuned; the nozzle lowering (z-hop) onto the seam point; nozzle slightly hot.
- **Pressure advance test done (2026-11-20):** blobs at line starts visible from 0 to about 0.025 and gone from about 0.035; 0.04 chosen and added to the Material Table.
- **Next step:** confirm on the next print that the seam blobs are gone at 0.04. If some remain, run a retraction test, then try a hidden seam option (for example a scarf seam).

## 2. Ooze string while heating lands at the start of the purge line
- **Seen (run 4, on camera):** while the nozzle heats to printing temperature (raised, front right), a thin string still oozes out despite the 1.5 mm pull-back. When the nozzle comes down it is laid as a small curl at the start of the purge line that does not stick for a moment.
- **Confirmed fixed:** the backwards wipe over the purge line keeps the nozzle clean; no curl reached the nozzle or the print.
- **Next step:** test a larger pull-back before heating (about 2.5 mm, pushed back by the same amount before the purge). Only change the start code if the curl gets smaller and nothing else gets worse.
- 2026-11-26: owner saw the heat-up curl ride on the nozzle onto the print again (red housing, 10:28). Start code changed: 2.5 mm pull-back before heating and a 2 mm dab at the purge start to glue the curl to the plate. To prove: on the next prints the curl stays in the dab at the purge start on camera and nothing reaches the pad or the part.
- 2026-11-26 11:00, first print with the new start code (blue-letter keycap): a string still oozed while heating; the dab printed but a curl still hung on the nozzle through the purge line; the prime pad then took it and the parts' first layers were clean. So far the pad does the catching, not the dab. Keep watching both on the next prints.
- 2026-11-26: a prime pad next to the model (step 19, `prime_pad.py`) now takes the missing 0.8 mm and anything the tip carries from the purge line. To prove: the first print with a pad shows a full first line on the model and no curl at its start.

- 2026-11-23: the cold-nozzle check before the clicker test showed a ~4 cm orange string hanging from the tip after cooling from the 190 °C cleaning temperature. The owner chose to start without pulling it off (print cancelled for another reason before the purge, so the effect is unknown).

- 2026-11-23 (key clicker test v2): fine strings between two small parts 3 mm apart and small ooze curls flicked onto the plate during the print, at 240 °C with the clean orange settings. Parts not affected. A string also hung from the tip again after cooling. Next: try 235 °C or a little more retraction on two-part plates, and space small parts further apart.

- 2026-11-23 (key clicker v3): 235 °C, 1.0 mm retraction and avoid crossing walls did not reduce the stringing; strings at the housing's keyring tab and between the parts, curls on the plate. Cause found in the G-code: a lone + post on a one-line ring footprint (knocked loose, became spaghetti) and two parts printed together (hops between them every layer). Not the spool. Next print: snap-off column under the post, one part at a time, clean settings (240 °C, 0.8 mm).

- 2026-11-23 (key clicker v4): the keycap, printed on its own with no brim, came off the plate at layer 5 and stuck to the nozzle. Its footprint is a thin wall ring, so step 25 required a 4 mm brim; the spool note's "no brim" (for parts on a solid face) was wrongly carried over. Next print: 4 mm brim, glue stick on both part spots.

- 2026-11-23 (key clicker v5): printed one part at a time with a 4 mm brim at the clean settings: no strings, keycap held. Supports the cause above (hops between parts). Still to check in hand: the + post on its snap-off column and the switch fit.

- 2026-11-24 (found while simulating the keycap plate file, not on a print): the start code pulls the filament back 0.8 mm before its backwards wipe and never pushes it back; the slicer's own pull-back and push-back cancel each other. So the first line of every print (usually the brim) starts with about 0.8 mm of filament missing, roughly 2 cm of thin line. Harmless on a brim. If a first line ever starts with a gap that matters, add "push the filament forward 0.8 mm" after the lift at the end of the start code.

- 2026-11-24 (white PETG #5, keycap test): again a small curl on the tip after heating to 190 °C for brushing; the owner started anyway (print cancelled for another reason, so the effect is unknown).

## 3. Bed measuring takes about 3 minutes every print (changed, to confirm)
- **Seen:** measuring the whole bed at every print is reliable but slow.
- **Change made (2026-11-20):** start code now measures a 3 × 3 grid instead of the full grid, at the owner's request.
- **Next step:** confirm on the next print that it takes well under a minute and the first layer is still even across the whole plate. If corners come out thin or thick, try a 4 × 4 grid.

## 4. Parts knocked loose near the top of a print
- **Root cause (run 4, from the camera recording, 1 frame per second):** a small front tile lifted at one edge while its top layers were printing; the nozzle then picked up a blob from it and dragged several tiles across the plate.
- **Contributing causes:** bed lowered from 55 to 50 °C after the first layer; small tiles without a brim; top surfaces and outer walls at 200 mm/s; 5 °C hotter and less pull-back than run 3 (more ooze at each seam).
- **Checklist changes made:** bed stays at one temperature for the whole print; brim on every part under about 30 × 30 mm; outer walls and top surfaces at about 100 mm/s on small parts and calibration tests.
- **Still to confirm:** rerun the flow test with these changes; if it completes with no part lifting, close this issue.

## 5. Printer drops off Wi-Fi during a print
- **Seen (overnight print, 2026-11-20 02:17):** about 20 minutes into the print the printer stopped answering on the network (no ping, no status, no API), while the camera showed it still printing from its own storage.
- **Impact:** status-based watching, pausing over the network and the finish notification stop working; only the cameras still work.
- **Next step:** check whether the printer comes back by itself; consider a fixed address and a stronger Wi-Fi signal near the printer, and check the printer's power-saving or Wi-Fi settings. Watching by camera must not depend on the printer's network.

## 6. Push-on fits come out too loose
- **Seen (overnight black PETG print, 2026-11-20):** the spinner caps were designed with a hole 0.2 mm wider than the 8 mm peg they press onto. They slide on and fall straight off; there is no grip at all.
- **Lesson so far:** a hole made bigger than the peg gives a sliding fit, not a push-on fit. A part meant to stay on needs a hole the same size as the peg or slightly smaller.
- **Gear fidget caps (same print):** hole exactly the size of the 5 mm peg; they push on firmly and stay.
- **Next step:** reprint the spinner caps with a smaller hole, find the size that pushes on firmly by hand and stays, and record the working sizes for each material in the checklist's practical notes.

## 7. Print-in-place dragon: small parts knocked loose in the first layers
- **Seen (2026-11-20, Glorious Baby Dragon at 1.2×, neon green PLA, 0.28 mm layers):** from about 19:21 (layer 4 to 7) small pieces were knocked off and dragged outside the model, first at the left, then a tangle at the back right. Owner saw it and paused; cancelled at 9 %. Photos: `prints/records/glorious_dragon_failed_phone1.jpg` and `glorious_dragon_failed_timeline.jpg` in the project folder.
- **Causes found in the sliced file:** only the outer walls were slowed; inner walls ran at 300 mm/s, infill at 270, gap fill at 200, acceleration 10 000 mm/s². Hundreds of tiny feet, claws and segment bottoms touch the plate and none had a brim or mouse ears. The bed went from 55 °C (first layer) to 60 °C after it, because the filament preset had no bed temperature for the plate type the command line uses. The checklist was skipped at the owner's request, so steps 24 and 27 were not checked.
- **Why it was not stopped automatically:** the camera watcher said PROBLEM several times, including twice in a row at 19:29, but each answer began with "OK," and the script read only the first verdict word. The sender also stopped looking at the camera after the first layer and left it to the watcher.
- **Changes made:** step 24 now slows every speed (walls, infill, gap fill, top) to about 100 mm/s and acceleration to about 4000 for small parts and print-in-place models; step 54 now says any answer mentioning PROBLEM counts, and that the sender keeps looking every 5 minutes even with a watcher. Bed temperature set to one value for every plate type in the PLA presets.
- **Still to confirm:** the reprint with these changes (started 19:40) finishes with no part knocked loose. Then close this issue.

## 8. Nozzle partly, then fully blocked after switching from clear PETG to PLA
- **Seen (2026-11-20 evening, neon green Elegoo PLA, loaded straight after Slic3D clear PETG at 250 °C):** first dragon reprint had lacy, see-through fill (taken for stringing); next run laid solid small parts but a hollow head piece; purge tests at 245 °C gave only a hair-thin strand (25, 40, 100 mm pushed); finally the printer moved through a whole start with nothing coming out. Photos: `prints/records/glorious_dragon_underextrusion_head.jpg`, `glorious_dragon_try4_starved_head.jpg`, `flow_test_*.jpg` in the project folder.
- **Likely cause:** PETG left in the nozzle when PLA was loaded, never flushed at PETG temperature; PLA at 205 to 215 °C cannot clear it. Possibly made worse by the extruder grinding the filament once it could not push through.
- **Likely cause found (21:40):** a file left on the printer by the previous owner printed the same neon green perfectly at 220 °C. Every failed run used 205 °C (215 °C first layer only). This neon PLA seems to need about 220 °C to melt fast enough; at 205 °C it under-extrudes, the extruder slips and it can jam. To confirm: print the flexi dragon at 220 °C with nothing else changed.
- **Narrowed down (21:30 test):** a small crystal at normal speeds also starved, so the slowed settings are not the cause; the PETG theory is also weaker (silk PLA printed fine after black PETG this morning). Remaining suspects: a partly blocked nozzle, or this spool (grinding or diameter). Next: swap or clear the nozzle, then print the same small crystal in the cyan PLA. If cyan prints well, the neon green spool is the problem.
- **Not yet confirmed:** unload and look at the filament end (ground notch, blob), clear the nozzle with the needle at 240 °C or swap it, reload and check for a full, steady stream.
- **Proposed checklist change once confirmed:** when the previous filament printed hotter (for example PETG before PLA), purge the new filament at the previous filament's temperature (about 80 to 100 mm) before cooling to the new one, and check the stream is full and steady before printing.

## 9. One green light: confirm the agent can do the old person-at-printer checks (changed, to confirm)
- **Change made (2026-11-21):** the person at the printer now only gives the green light; the agent watches the start, judges dryness and checks the nozzle tip on camera, and decides spool storage from the files.
- **To confirm on the next prints:** the nozzle tip can be judged clean on phone 1 with the head at the front; damp filament can be told from the purge line on camera (steam, bubbles, rough line) without hearing it; a bad first layer is seen and stopped over the network quickly enough; FILAMENTS.md and PRINT-LOG.md are enough to judge how a spool was stored. If any of these cannot be done reliably, add the missing check to the green light list rather than bringing back a separate step for the person.
- **Known risk:** if the printer drops off Wi-Fi (issue 5), the agent cannot stop it; the person must be reachable for that.

## 10. Camera watcher pauses good prints (honeycomb / open lattice parts)
- **Seen (2026-11-22, honeycomb tennis ball):** two false pauses. 22:56: Haiku answered "OK, PROBLEM: ... nothing is wrong" and the parser counts PROBLEM anywhere in the answer. 23:04: it read the closing top of the ball (nozzle laying lines on hexagon walls) as "printing in mid-air". Both pictures showed a perfect print; the owner got two PAUSED pushes. Earlier it also called the purge line at the front "spaghetti" (not two in a row, so no pause).
- **Changed:** `watch_print.sh` now treats an answer that also says "nothing wrong", "no problem", "looks fine" or "not sure" as OK.
- **Seen again (2026-11-24, face-down keycaps):** small flat parts far back in phone 1's frame, with a hand in view, were read as "no keycaps on the plate"; "OK, PROBLEM: ..." counted as a problem and a PAUSED push went out at 22:39 on a good print. Ideas: zoom phone 1 (200 %) on the parts for small prints; tell Haiku where the parts are in the picture; ignore answers that mention a hand.
- **Still open:** the "mid-air" misreading on lattice and honeycomb parts. Ideas: tell Haiku what the top of the part looks like in the description; ask it to compare with the previous picture; require three PROBLEM answers in a row for lattice parts; or ignore "mid-air" when the print is past 50 %.
- **Seen again (2026-11-29 15:58, keycap plate 2):** two PROBLEM answers about the purge line's upright loop ("strand trailing", then "parts shifted") paused a good print for about 1.5 minutes. The script still paused by default although step 40 says alert only. **Changed:** `watch_print.sh` now never pauses unless `PAUSE_ON_PROBLEM=1` (owner asked for it on that print); problem alerts at most every 10 minutes, camera alerts at most every 30 minutes (it had pushed a camera alert every ~40 s while phone 1 was offline). Describe the purge loop and prime pad in the watcher's description.

## 11. Network cancel and pause ignored during a print
- **Seen (2026-11-24, 4-keycap test):** two `jobCtl_cmd` cancels to 192.168.68.52:8898 (the first during bed measuring, state WAIT_ON_TOOL), a pause, `M26` over 8899 and a cancel sent straight to 192.168.68.152 all answered "Success" and were ignored; the print went on into its first layers until the owner pressed Stop on the screen. The same pause call worked on 2026-11-22 (tennis ball).
- **Why it matters:** the camera watcher and `alert.sh pause` rely on this call; the colour-swap plan relies on the printer obeying pause-type commands.
- **2026-11-24, next print:** a network pause at layer 2 of the face-down keycap test worked within 3 s (resumed about 16 s later, probably at the screen). So it is not always ignored; likely it depends on the printer's state (the first cancel was sent during the start, WAIT_ON_TOOL, and every command after it was ignored). Next: on a short print, send a cancel only after the first layer and see whether it takes.
- **Next step:** before the next print, with nothing at stake, test pause/resume/cancel over the network on a short print (and after bed measuring, not during it). Note the firmware state each time. Until confirmed, someone must stay reachable to press Stop on the screen.

## 12. Recording stops before a print that had a long pause finishes
- **Seen (2026-11-24, face-down keycaps):** the recording was started with the print's estimate (0.8 h); the colour-swap pause lasted 79 min, so the recorder's safety stop (estimate + 1 h) ended it at 22:56, six minutes before the print finished.
- **Next step:** for prints with a planned pause, start the recording with the estimate plus the longest likely wait (say +2 h), or let the recorder extend its stop time while the printer reports PAUSED.

## 13. Face-down keycaps: string tufts at the back corner, one keycap lifted
- **Seen (2026-11-24, face-down 4-keycap test, owner's photos `prints/records/keycaps_facedown_test4_tuft_owner_photo.jpg`, `keycaps_facedown_test4_lift_owner_photo.jpg`):** two of four keycaps grew a tuft of white strings at the back edge from the early layers, and one keycap's edge lifted a little off the plate.
- **Cause of the tufts (from the G-code):** printed by layer, the nozzle jumps between the four keycaps every layer (one jump 84 mm, end to end), and every keycap's layer starts at the same point at its back (seam at the back). PETG oozes during each jump and the string is laid at that same start point every layer, so it piles up. Same cause as key clicker v2/v3; v5 (one part at a time) had none. One at a time is not practical for 49 per plate (the slicer's 76 mm head clearance allows about 9).
- **Likely causes of the lift, most likely first:** the nozzle hitting the growing tuft at that corner every layer and levering it up; the solid face (about 1 mm of solid layers under the walls) shrinking as it cools, pulling the corners up, with no brim (step 25 exception) and the 0.8 mm chamfer making the first layer smaller (18.4 mm); part fan 30–50 % from layer 2. A hand and a stick were also on the plate at about 22:37 (layer 2).
- **Also seen (owner's photo `prints/records/keycaps_facedown_test4_edge_line_owner_photo.jpg`): a line round every keycap about 1 mm above the face.** Cause: the 0.8 mm 45° chamfer on the face edge prints as four stepped 0.2 mm layers, then the straight wall starts; the step where they meet shows as a line, and the squashed first layer (first-layer shrink off, for the letters) adds a small lip. That band is the part of the side that shows above the housing rim. Fix to try: a 0.4 mm chamfer (two layers, so the line sits at the very edge and reads as a crisp bevel) or a plain square edge. Also fine strings on top of the + post (hidden inside).
- **The face itself (owner's photo `prints/records/keycaps_facedown_test4_face_owner_photo.jpg`):** letters sit flush and in place, but the S and D have breaks, the K a gap, and the white face is a patchwork of lines going different ways. Causes from the file: gap fill was off (`gap_fill_target = nowhere`) with the classic wall generator, and the letters narrow to 0.7–1.2 mm at their necks, so narrow spots inside a letter were left empty; the white first layer has 3 walls following every letter outline and round the edge, then short 45° fill in the leftovers, which reads as squiggles on the face.
- **Next step (one change set, then a 4-keycap test):** for the face: Arachne walls and gap fill everywhere on both colours, 0.42 mm lines for the letter layer, letters made 0.15 mm bolder all round (no neck under about 1 mm), only one wall on the white first layer so the rest is straight parallel lines; check coverage in a simulated face picture from the G-code before printing. Also retraction 0.8 → 1.2 mm at 45 mm/s, white at 235 °C, wipe 3 mm, nearest-neighbour order of the keycaps; part fan off for the first 5 layers; glue stick under every keycap. If a corner still lifts: small discs ("mouse ears") under the corners, or a smaller chamfer.
- **Built (2026-11-25), not printed yet: `prints/keycaps_ckids_facedown_v2_test4_petg.gcode`** (4 keycaps, about 30 min plus the swap; picture `prints/records/keycaps_facedown_v2_face_before_after_sim.png`). A face simulator (`designs/keyclicker/face_sim.py`) draws the first layer from the G-code at real line width; on the old file it reproduces the owner's photo (breaks in K, D, S, patchwork face). Changes, each checked in the simulator:
  - profiles written by `designs/keyclicker/make_face_profiles.py`: "0.20mm Keycap face v2 logo/body @AD5M" (Arachne, gap fill everywhere, no gap-fill filter, one wall on the first layer, 0.42 mm first-layer lines, thin lines allowed down to 50 %, face lines straight across at 0°, objects labelled) and filament "White PETG Keytek face-down (AD5M)" (235 °C, 1.2 mm retraction at 45 mm/s, 3 mm wipe, fan off for the first 5 layers);
  - letters 0.10 mm bolder (0.15 closed up the S's slots and turned it into a blob), white slivers under 0.24 mm filled, and the letter layer 0.05 mm wider than its pocket so the colours meet without a hairline: bare plastic inside the letters 1.7 → 0.015 mm², biggest bare spot on the face 0.67 → 0.06 mm²;
  - 0.4 mm bevel instead of the 0.8 mm chamfer;
  - keycaps reprinted in snake order, reversed every layer (`serpentine()` in plate_flush.py): longest jump 85 → 28 mm, and each layer starts on the keycap the last one ended on.
  Still to do by hand at the print: glue stick under each keycap.

## 14. Recorder treats a resume after a colour-swap pause as a new print
- **Seen (2026-11-26, raised keycap test):** after the M25 pause and a network resume at 10:16, printcam sent a second "Started" push and a "Halfway" push (at 86 %) within two seconds, and no "Finished" push when the print completed at 10:17:44. No pause push was sent at 10:12 either.
- **Likely cause:** its once-per-print notification logic keys on a state change from paused back to printing as a new job.
- **Next step:** in printcam, keep the same job across PAUSED → printing for the same file name, and send a "Paused" push. Until fixed, send the swap and finished pushes by hand (./alert.sh).
- 2026-11-26 11:14 (blue-letter keycap): same again; this time the pause push said "Print ended (pause)", then Started and Halfway after the resume, no Finished.

## 15. Keycap at the plate's outer column lifted on a full 41-cap plate
- **Seen (2026-11-26, keycap plate 1, layers 3–6, about 13:00–13:20):** one keycap in the left (outer) column, third row from the back, came loose / lifted; the owner took it off the plate mid-print. Its centre column's foot stayed on the plate and the printer keeps printing that cap in the air. The other 40 caps were fine on camera. Picture: `prints/records/keycaps41_plate1_cap_removed_zoom.jpg`.
- **Settings:** 240 °C, bed 75 °C, 4 mm brim, glue stick over the whole plate, 3 × 3 bed measurement, caps at 28.2 mm pitch out to X ±84.6.
- **Likely causes:** the outer columns sit near the plate edge, where the 3 × 3 measurement only extrapolates (open issue 3 already says to try a finer grid if edge parts come out wrong) and where the plate runs a little cooler; possibly thinner glue at the edge.
- **Also seen (owner's photo from above, about 13:30, `prints/records/keycaps41_plate1_owner_photo_post_missing.jpg`):** a second keycap, back row, middle column, lost its centre column (the snap-off column and + post): only the 8.4 mm foot ring is left. The cap prints on but has no + socket, so it is scrap. Likely cause: the nozzle knocked the slim 5.5 mm column off its 0.6 mm foot while crossing the plate (41 caps = hundreds of crossings per layer, Auto Lift 0.4 mm, travel acceleration 10 000 mm/s²); single-cap tests had nothing to cross. Fine hairs between a few caps.
- **From the recording (2026-11-26 evening):** the nest at the back left grew from about 13:30 at the removed cap's spot (printing in the air); the front-row cap that lost its post had its ceiling collapse into strands at about 15:15 (the post holds the ceiling up). Both tangles began as one failed cap each.
- **Single-part cancel, tested 19:56 on the idle printer:** the network channel (8899) answers "Received, ok" to every M-code, even invalid ones, and gives no answer to Klipper's own commands (EXCLUDE_OBJECT); there is no way from here to cancel one part of a running print on the stock firmware. Options for the owner: community firmware that adds it, or prevention (below).
- **Fixes in the next files (built 2026-11-26 evening, `_v2`):** lift 0.8 mm on every travel (1.0 mm above the layer), travel acceleration 4000, avoid crossing walls, part labels in the file; keycap plates 6 × 6 (35 caps) at 30.2 mm pitch with 5 mm brims, every cap at least 15 mm in from the safe area; 5 × 5 bed measurement on full plates; white filament retraction 1.2 mm with a 3 mm wipe; glue stick to the plate edges.
- **Owner's request (2026-11-26):** set up cancelling a single part mid-print (Klipper exclude object) right after this print, because one lost cap otherwise leaves a growing tangle for the rest of the plate (it had to be paused and cleared by hand at layer 10). Plan: 1) idle printer: test whether the stock firmware knows `EXCLUDE_OBJECT` (harmless query); 2) slice with part labels and exclude-object markers on; 3) prove it on a small 2–4 part print by cancelling one part mid-print; 4) only then use it on the big plates. If the stock firmware lacks it, report the options (community firmware) to the owner before changing anything.
- **Next step for the next full plate:** lift 0.8 mm on every travel and travel acceleration about 4000 mm/s², a 5 × 5 bed measurement for plates that cover the bed (about a minute more), and glue stick taken right out to the plate edges. Check the outer column on camera through the first layers. If it happens again, keep the outer ring of positions empty.
- **2026-11-29, keycap plate 2 (first `_v2` plate: 35 caps, 5 mm brims, 5 × 5 measurement, lift 0.8, accel 4000):** no cap lifted, outer columns included; all 35 complete on camera. **The fix worked on one plate**; close after the owner's in-hand check and one more plate.

## 16. One column of a 25-housing plate came out with rough walls — CLOSED 2026-11-27: lighting, not a defect
- **Resolved (owner, 2026-11-27, in hand):** all 25 housings have the same streaky layer lines; that column only looked rougher because it is nearest the phone's light (torch/flash), which lights its walls from the side. No print change needed. Lesson: before calling one area of a plate defective from camera pictures, check whether it is simply the area nearest the light; ask for an in-hand check before changing anything.
- **Seen (2026-11-26/27, 25 blue housings v2, spool 13):** the 5 housings in the column nearest the printer's black vent panel (right-hand column from phone 1) have rough, speckled walls from about layer 16 to the top. The other 20 are smooth and glossy. Pictures: `prints/records/photos/20261127_blue_housings_v2_plate.jpg`, `20261127_blue_housings_v2_rough_column.jpg`.
- **Not known yet:** it may be partly how the torch light catches that column, so the owner's in-hand check comes first: is the wall really rough, and does it matter for the fit?
- **Possible causes to check:** that column sits near the plate edge by the vent panel, where air from the part fan or the case may cool it differently. The print order is not by column (from the file: h18, h17, h22, h23, h24, h19, …), so it is not simply "printed last". It could also be a slicer change for those 5 parts (wall order, seam, or fuzzy/ironing setting) – compare their G-code with a smooth column.
- **Next step:** owner checks the 5 in hand; compare the G-code of one rough and one smooth housing; on the next plate keep that column empty or move the grid in from the edge.
- **2026-11-27, plate 2 (same file):** the G-code of a rough-column housing (h19) and a middle one (h01) is identical (move types, speeds, fan, layers 16–30). The same file printed again and the same 5 (right-hand column from phone 1, X ≈ +70, nearest the vent panel) came out rough again; the other 20 smooth. **Cause is the position on the plate, not the file.** Likely airflow from the vent side or the part fan blowing harder on that column. Still open: does it matter for fit/looks (owner's call), and the fix: move the grid away from that side (for example 5 × 5 shifted left, or 4 columns × 6 rows away from X > +55), then reprint and compare.


## 17. Camera watcher misses the finish and then sends a false "empty plate" alert
- **Seen (2026-11-26/27 and 2026-11-27, 25-housing plates):** after the print finished, `watch_print.sh` kept running. On 27 Nov the printer reported PAUSED after the finish, so the watcher waited as if for a colour swap; when the owner then took the parts off, Haiku saw an empty plate twice and the watcher pushed "PROBLEM: plate is empty" at 17:53. The night before it ran on until its time limit.
- **Cause:** the watcher only looked for "PAUSED" in `ff.py status` and relied on Haiku saying FINISHED twice.
- **Fix (2026-11-27):** the watcher now reads the 8898 status every round and stops when it is completed, cancelled or ready, or when the printer is no longer BUILDING; only BUILDING + PAUSED counts as a pause. To confirm on the next print's finish.
- **2026-11-30 (blue housing plate 3):** a new way to stop early: at 01:21 (35 %) a failed status read ("State : ? / ?" while phone 1 was dropping) counted as "no longer BUILDING" and the watcher quit. Fixed: unknown reads are ignored, and two real non-printing reads in a row are needed. The finish itself was not tested this time (the watcher had been stopped while phone 1 was off); confirm on the next print.

## 18. Recorder push pictures not saved (permission denied) — CLOSED 2026-11-29
- **Seen (2026-11-28 21:16, doorbell prototype):** printcam logged `push: picture not saved ([Errno 13] Permission denied: '/opt/homeassistant/config/www/printcam-preview-.../notify/...jpg')` and sent the Started push without its picture.
- **Likely cause:** the notify folder inside Home Assistant's config is owned by another user since the switch from ntfy to Home Assistant pushes.
- **Next step:** on cortex, give printcam's user write access to that folder (or have printcam write elsewhere and serve it), then check the next Started push carries a picture.
- **Cause and fix (2026-11-29):** an `alert.sh` test on 2026-11-28 created the `notify` folder with sudo, so it belonged to root while printcam runs as tal. Folder given to tal; `alert.sh` no longer uses sudo. The 15:31 Started push of keycap plate 2 carried its picture.

## 19. Plate-level camera view: no first layer check, false watcher alerts
- **Seen (2026-11-28, doorbell prototype):** phone 1 had been moved down to plate level and looked across the plate edge-on. The black first layer and the purge line could not be seen (steps 37 and 38 not done on camera), and the watcher twice read the plate's grey front lip as a grey part "off the plate" or the print "in mid-air" (21:40, 21:57), sending false alerts. Describing the view to the watcher ("the big light-grey bar is the plate's edge") stopped them; the owner later raised the phone.
- **Next step:** add to step 31: before sending, take a phone 1 picture and confirm it looks down on the whole plate; if not, ask for the phone to be moved before the green light. Keep the watcher's description of what the camera sees (plate edge, colours) in `watch_print.sh`'s prompt.
- **2026-11-29:** phone 1 was still low for the keycap start (tip not visible; purge line seen edge-on but readable). After it came back from a Wi-Fi drop at about 16:32 the owner had raised it: the view from above shows the whole grid clearly (see `prints/records/photos/20261129_keycaps35_v2_plate2_finished.jpg`). Keep it there.

## 20. Phone 1 drops off Wi-Fi during prints
- **Seen:** 2026-11-28 (IP Webcam stopped, port refused) and 2026-11-29 16:06–16:32 during keycap plate 2 (no route to host: off the network). Phone 2 has been off the network since at least 2026-11-28.
- **Likely cause:** the torch is on for the whole print and the phone may not be charging fast enough, or Android stops IP Webcam / Wi-Fi to save power.
- **Next step:** check phone 1 stays on its charger with the torch on (battery level from `ff.py phone phone1`), turn off battery optimisation for IP Webcam and keep Wi-Fi on during sleep; bring phone 2 back.
- **2026-11-29/30 overnight (blue housing plate 3):** worse: drops at 01:20 (50 s), 01:26 (30 s), 02:21–02:32, and from 04:11 to the end of the print (06:04 and after). At 06:04 the phone answered ping again but IP Webcam refused connections, so the app had stopped, not just Wi-Fi. No finish picture. The watcher now waits 5 minutes before a camera push (short drops no longer wake the owner).
- **2026-11-30 (blue housing plate 4):** phone 1 stayed off all day (IP Webcam stopped, phone on Wi-Fi), phone 2 too: a whole 8 h 41 min print with no camera, no first layer check and no finish photo. Needs the phone fixed before the next print.
- **2026-11-30/12-01 (blue housing plate 5):** a third print in a row with no camera at all (IP Webcam still stopped on phone 1, phone 2 off the network).
- **2026-12-13 and 2026-12-15 (TPU ball, TPU clog):** both phones off the network (no ping at .75 or .76). The 17 h clog printed with no camera at all.

## 21. Spool ran out mid-print and the printer carried on with no plastic
- **Seen:** 2026-11-30/12-01, blue housing plate 5 (spool 13, Blue PETG Lite). The spool ran out partway; the printer printed the rest in the air, reported the job "completed" at 03:09 and never paused. All 25 housings wasted.
- **Settings in use:** `keyclicker_housings_25_blue_petg_v2.gcode` (191 g), started from the printer's screen, speed 150 %. No camera (issue 20).
- **Cause:** (1) the AD5M did not pause on runout, so it cannot be relied on. Likely because the filament end is fixed to the spool's core and never leaves the sensor. (2) The spool's remaining weight was estimated from file weights (about 230 g), never weighed, against a 191 g job: no margin, and the estimate was wrong. (3) No camera, so nobody saw extrusion stop. (4) The agent told the owner the printer would pause on runout, and recorded the print as OK from the printer's "completed" status alone.
- **Fix:** the green light's filament check now requires weighing any spool that may be short and never starting a job without a clear margin (README, green light item 1). A print is only recorded OK after it is seen on camera or in hand. Prove with the next print on a part-used spool.

## 22. printcam treats a planned M25 swap as the end of the print
- **Seen:** 2026-12-02, keycap plate 3: at the M25 stop (13:28, 84 %) printcam pushed "Print ended (pause)"; on resume (14:53) it pushed "Started" and "Halfway at 84 %" again.
- **Effect:** confusing pushes; the swap push itself has to come from a separate script.
- **Next step:** in printcam on cortex, treat BUILDING + PAUSED as a pause (push "Paused: swap the colour / check the printer"), not as an end, and don't re-send Started/Halfway on resume.

## 23. White spool 11 tangled mid-print
- **Seen:** 2026-12-02, keycap plate 4, at about 80 % (21:19): the filament tangled and the plate was ruined; cancelled by the owner.
- **Cause:** not yet known (a crossed loop on the spool from a loose end after an unload is the usual cause). No camera, so it was not caught early.
- **Next step:** when unloading, keep the loose end clipped into the spool's edge hole; before the next prints on spool 11, unwind a few turns and check for crossed loops.

## 24. A part sliced floating above the bed (strike box lid, 2026-12-05)
- **Seen:** the L-shaped lid's flange stuck out 1.8 mm past its front face; flipped for printing, only the flange edge touched the plate and the 70 × 55 mm panel printed in mid-air. Owner spotted it; cancelled at 27 %. No cameras that print.
- **Cause:** no check that each part's big flat face is on the bed; step 27's layer preview was not looked at layer by layer (only a 3D render of the whole plate).
- **Fix to make:** add to step 27: for every part, check the first layer covers its intended bottom face (compare first-layer area with the part's footprint, or render layer 1 alone), and scan the STL for downward-facing areas above the bed. `designs/door_box/wall_box.py` now asserts the panel is a flat plate on the bed and reports downward area.

## 25. Clearing right after a finish: first upload refused, Finished push lost (2026-12-08)
- **Seen:** (1) the keycap plate's "completed" screen was cleared over the network at about 17:16; the upload at 17:17:17 came back `{"code":-1,"message":"Send file error"}` from the printer itself; the same upload 33 s later was accepted. (2) The camera check finished at about 17:32:10 and I cleared the screen at about 17:32:40: the recorder never sent its Finished push (it polls every 30 s and never saw the completed state). Sent by hand.
- **Cause:** (1) likely the printer still settling after the clear (or the 8899 session held by a status read at that moment); (2) clearing too soon.
- **Fix to make:** step 44: clear the completed screen only after the Finished push shows in the recorder's log (step 43 already checks it). Step 35: if the upload returns "Send file error", wait about 30 s and send once more before treating it as a failure. Better: printcam also sends Finished when a job it saw running disappears (state READY after BUILDING).

## 26. Recorder disk failed: no recordings (2026-12-13)
- **Seen:** 22:51, airless TPU ball. `ff.py rec start` answered "/mnt/store is not mounted"; on cortex `/mnt/store` (/dev/sda1, ext4) is mounted with the `shutdown` flag and reading it gives Input/output error. printcam also failed to save its state. The upload and the 3D preview still worked. Cameras were off anyway (issue 20).
- **Also:** the agent sent the print in the same command as `rec start` and did not check `"recording": true` first (step 34 says do not start the print without the recorder).
- **2026-12-15 (TPU clog):** still failing: `/mnt/store` mounted with `shutdown`, reading it gives Input/output error, `rec status` says store_mounted false. Printed without a recording on the owner's green light (phones were off too). printcam's store could be moved to cortex's main disk (41 GB free) as a stopgap; not done.
- **Next step:** owner to check the disk on cortex (`dmesg`, fsck, cable/drive health) before anything else is written to it; Frigate media sits on a separate disk below it (/mnt/store/frigate-media, someone else's). Always check the rec start reply before sending.

## 27. Checklist has no TPU settings, and step 21's travel lift conflicts with TPU (2026-12-15)
- **Seen:** preparing the TPU clog. The Material Table has no TPU row (no cleaning temperature, no pressure advance) and the Moisture Table has no TPU row, so step 8 and step 10 could not be followed as written; values came from spool 14's note in FILAMENTS.md. Step 21 asks for a 0.8 mm lift on every travel, but the TPU ball's strings were put down partly to z-hop, so the clog ran with z-hop off.
- **Next step:** after the clog comes off, add a TPU row to both tables from what the ball and the clog show (temperature, retraction, z-hop, flow cap, drying), and say in step 21 when the lift is left off (one large part, stringy material).

## 28. TPU clog: hairy, drooped patches on unsupported overhangs (2026-12-16)
- **Seen:** shoe 1 (`croc_clog_107_green_tpu14.gcode`): whiskery, drooped surface along the outside where the upper meets the sole edge, and inside the heel collar. Owner's photos `prints/records/photos/20261216_tpu_clog1_*`.
- **Settings in use:** 0.28 mm layers, 2 walls, tree supports only below 30° from flat, overhang walls 8–30 mm/s, fan 50–80 % (100 % from 25 % overhang), 225 °C.
- **Cause:** about 200 cm² of wall faces down at 30–50° from flat with no support; each 0.28 mm layer steps out about 0.4 mm, so the outer line hangs in the air and TPU droops.
- **Tried for shoe 2:** supports to 35° (27.7 h), 40° (30.7 h), 50° (34.7 h) and 0.24 mm layers (24.5 h) all cost far more time, so not used. Shoe 2 runs overhang walls reversed on odd layers, extra loops on overhangs, full fan from 10 % overhang, fully-hanging walls at 6 mm/s and 220 °C, for about 15 min more. Compare the same patches on both shoes.
- **Real fix if still bad:** variable layer height (thin layers only in the 30–50° bands) from the slicer window, or a different split of the shoe.

