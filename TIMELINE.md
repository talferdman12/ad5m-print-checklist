# Print timeline

The full text record of every print on this printer, oldest first. PRINT-LOG.md is the one-line summary of the same prints; this file keeps the detail: exact settings, what happened in order, what worked and what did not.

Every print gets an entry the same day, including prints that were cancelled at once, prints from other computers or sessions, and prints started from the printer's own screen (README golden rule 7). Entries made after the fact say so, and say "not recorded" for anything that was not written down at the time rather than guessing.

## Template (copy for each print)

```
### YYYY-MM-DD HH:MM–HH:MM — <what was printed> — <OK / failed / cancelled>
- File: <print file name>
- Spool: <number and name from FILAMENTS.md>
- Settings: nozzle <first layer / rest> °C, bed <°C>, layer <mm>, brim <mm or none>, seam <where, blended or plain>, speeds <normal or slowed to …>, fan <%>, profiles <print / filament preset>
- Changed since the last print with this spool: <…>
- What happened: <in order, with times; who stopped it and why>
- Result: <what came off the plate>
- What worked: <…>
- What did not: <…>
- Photos, recording, logs: <paths>
```

## Entries

Entries up to 2026-11-21 morning were written afterwards (2026-11-21) from PRINT-LOG.md, the recorder's list, the print files, photos, watcher logs and session transcripts.

### 2026-11-19 — About 10 prints from other tools (trophy, cones, clicker, silk vase and others) — mixed
- File: various, sliced for other printers or by hand
- Spool: various, including silk PLA
- Settings: the printer's own leveling on; no clean start code yet
- What happened: before this checklist existed.
- Result: ooze smeared at every start, blobs, strings, small parts knocked loose
- What did not: the default start (heating over the plate), fast moves over small parts. These led to the clean start code (README steps 12–18) and the small-part rules.
- Photos, recording, logs: owner's photos only

### 2026-11-19 — Flow test, run 1 — cancelled
- File: `flowrate_0_PLA_29m0s.gcode.3mf` (OrcaSlicer, AD5M profile)
- Spool: 1, cyan PLA Basic
- Settings: 220 °C, the printer's own leveling on
- What happened: the owner paused, then cancelled at layer 2.
- Result: hooks at the start of every outline
- Photos, recording, logs: owner's photo

### 2026-11-19 — Flow test, run 2 — cancelled
- File: `flowtest_pla_damp_cleanstart.gcode`
- Spool: 1, cyan PLA Basic, lightly damp
- Settings: start code holds 140 °C, 210 °C, skirt, slow first layer, printer leveling off
- What happened: the start code heated right above the purge spot and lowered onto the drip.
- Result: cancelled, smear at the purge
- What did not: heating above the purge spot (fixed: heat while raised and parked beside it)
- Photos, recording, logs: owner's photos, `prints/records/flow_test_2_no_flow.jpg`

### 2026-11-19 — Flow test, run 3 — OK
- File: `flowtest_run3.gcode`
- Spool: 1, cyan PLA Basic, lightly damp
- Settings: bed measured at 140 °C, filament pulled back before heating, heating while raised, angled approach to the purge
- Result: finished; even first layer; small seam blob at each tile corner. The tiles were lost before they were read.
- What worked: the clean start code
- Photos, recording, logs: `prints/records/flow_test_3_purge_100mm.jpg`

### 2026-11-19 23:32 – 2026-11-20 00:05 — Flow test, run 4 — failed
- File: `flowtest_run4.gcode`
- Spool: 1, cyan PLA Basic
- Settings: 210 °C, normal (not damp) settings, wipe back over the purge line
- What happened: stopped at layer 9: a small tile lifted and the nozzle dragged several tiles.
- What did not: small tiles without a brim (led to the brim rule, README step 25)
- Photos, recording, logs: recorder "Flow test run 4 - cyan PLA" (kept as failed)

### 2026-11-20 (just after midnight) — Pressure advance pattern — OK
- File: `pa_pattern_run1.gcode`
- Spool: 1, cyan PLA Basic
- Settings: bed held at 55 °C for the whole print
- Result: line-start blobs below about 0.035; pressure advance 0.04 chosen for PLA
- Photos, recording, logs: `prints/records/pa_pattern_run1_finished.jpg`, `pa_pattern_run1_closeup.jpg`

### 2026-11-20 (just after midnight) — Flow test, run 5 (proof run) — cancelled
- File: `flowtest_run5_proof.gcode`
- Spool: 1, cyan PLA Basic
- Settings: pressure advance 0.04, brim on small parts, walls and top at 100 mm/s
- What happened: cancelled at 14 % by choice, to switch to a fun print.
- Result: up to layer 2: clean purge, flat and stuck first layer; the brims of close tiles merged into one sheet
- What worked: the brim kept small tiles down; pressure advance 0.04

### 2026-11-20 (before the overnight plate) — Black PETG pressure advance test — cancelled
- File: `pa_pattern_petg_black.gcode`
- Spool: 6, Keytek black PETG (sealed)
- Settings: first PETG print; glue stick
- What happened: cancelled during bed measuring at the owner's request (skip the test). PETG pressure advance set to 0.05, untested.

### 2026-11-20 about 01:53–06:18 — Overnight plate: 18-sided ashtray, gear fidget, ring spinner, spinner tower — OK
- File: `overnight_ashtray_fidgets.gcode`
- Spool: 6, black PETG
- Settings: 240 °C, bed 75 °C held, 0.16 mm "Clean Start Quality" profile, automatic brim, pressure advance 0.05 (untested), sliced from the command line
- What happened: watcher answered OK all night (02:42–06:19).
- Result: every part complete, none moved, no spaghetti. The spinner caps' holes came out about 0.2 mm too big and the caps fell off.
- What worked: black PETG at 240 °C / 75 °C for a long plate of mixed parts
- What did not: cap hole size
- Photos, recording, logs: `prints/records/overnight_finished_phone1.jpg`, `overnight_plate_preview.png`, `watch_20261120-0242.log`

### 2026-11-20 09:52–10:09 — Spinner caps v2 (four caps) — OK
- File: `spinner_caps_v2.gcode`
- Spool: 6, black PETG
- Settings: 240 °C, bed 75 °C, 0.16 mm "Clean Start Quality", 4 mm brim, 2-loop skirt, seam at the back, pressure advance 0.05, outer walls 60 mm/s, inner 120, fan from 30 %
- Changed since the last print with this spool: smaller cap holes (designs/caps_v2 has 8.0 and 7.9 mm versions; which one was printed was not recorded)
- What happened: phone 1's torch was off at the start (the previous recording's stop had switched it off; printcam was fixed so recordings switch the lights on). Phone 2 stopped answering at 09:51. The watcher raised false alarms during warm-up and near the end ("only two of four caps visible").
- Result: four black caps with a thin brim. Fit not recorded.
- Photos, recording, logs: `prints/records/caps_v2_finished_phone1.jpg`, `watch_20261120-0950.log`, `watch_20261120-0952.log`

### 2026-11-20 10:38–13:47 — Fractal fidget star — OK
- File: `fractal_star_silk.gcode`
- Spool: 4, Keytek silk PLA tri-colour (opened that day)
- Settings: 220 °C first layer, 215 °C after, bed 55 °C, 0.20 mm "Clean Start Silk", no brim, 3-loop skirt, seam at the back, pressure advance 0.04, outer walls 60 mm/s, inner walls 300, infill 20 % at 270, fan 100 %
- What happened: the first watcher read the empty plate during bed measuring as a missing print and paused it twice at 10:37; it was restarted and recorded from 10:38. The second watcher raised false PROBLEM answers late in the print but did not act.
- Result: finished star, colour shifting along the spool
- What worked: silk PLA at 220/215 °C; normal speeds were fine for one large part
- What did not: the watcher acting during the bed check (fixed: it stays quiet until plastic flows)
- Photos, recording, logs: `prints/records/fractal_star_finished_phone1.jpg`, `watch_20261120-1035.log`, `watch_20261120-1038.log`, recorder "Fractal Fidget Star"

### 2026-11-20 14:29–16:56 — Printables grinder, clear PETG — result not recorded
- File: not recorded
- Spool: 10, Slic3D PETG transparent
- What happened: the recording ran until its time limit and stopped itself, so the print's result was never marked. Nothing else was written down.
- Photos, recording, logs: recorder "Printables grinder fast - clear PETG" (auto-stop)

### 2026-11-20 17:27–18:19 — Crystal cluster (46 mm) — OK
- File: `crystal_cluster_clear.gcode`
- Spool: 10, Slic3D PETG transparent
- Settings: 250 °C, bed 75 °C, 0.16 mm clear solid profile, 100 % aligned infill, low fan; checklist skipped at the owner's request
- Changed since the last print with this spool: first print with it
- What happened: printed straight through. The camera watcher missed the finish because it had been told an empty-looking plate is normal.
- Result: all five crystals standing, frosted, no strings
- What worked: solid, aligned infill and low fan for clear PETG; 250 °C
- What did not: the watcher's finish detection (fixed: it now knows a clear print can look like an empty plate)
- Photos, recording, logs: `prints/records/crystal_cluster_finished_phone1.jpg`, recorder "Crystal cluster - clear PETG"

### 2026-11-20 19:02–19:34 — Glorious Baby Dragon (EndK7) at 1.2×, print-in-place — failed
- File: `glorious_dragon_1.2x_pla.gcode`
- Spool: 7, Elegoo PLA neon green (opened that evening)
- Settings: 205 °C, bed 55 °C set but rose to 60 °C (the preset had no Cool Plate temperature), 0.28 mm fast profile, no brim (designer's advice), 3 walls, 10 % infill; only the outer walls slowed, inner walls and infill at 270–300 mm/s, acceleration 10000; checklist skipped by the owner
- Changed since the last print with this spool: first print with it
- What happened: from layer 4 small parts were knocked loose and dragged by the fast nozzle. The watcher saw it but its answers began with "OK," and the script read only that word, so it never paused. The owner paused at layer 7 and cancelled.
- Result: failed, loose and dragged parts
- What worked: nothing to keep
- What did not: fast inner walls and infill on a plate of tiny parts; the watcher's answer parsing; the missing bed temperature
- Photos, recording, logs: `prints/records/glorious_dragon_failed_phone1.jpg`, `glorious_dragon_failed_timeline.jpg`, recorder "Glorious Baby Dragon 1.2x" (failed). Open issue 7.

### 2026-11-20 19:40–19:55 — Glorious Baby Dragon at 1.2×, slow reprint — cancelled
- File: `glorious_dragon_1.2x_pla_slow.gcode`
- Spool: 7, neon green PLA
- Settings: 205 °C, bed 55 °C on every plate type, every speed 100 mm/s or less, acceleration 4000, no skirt, no brim, plate washed
- Changed since the last print with this spool: all speeds slowed, bed temperature fixed, watcher parsing fixed, skirt removed
- What happened: hairs, nubs and lacy, see-through fill from the first layers. Taken at first for strings; the head was moved aside and looked at. Cancelled by the owner at layer 4.
- Result: cancelled, lacy fill
- What worked: slowed speeds kept every part in place
- What did not: the plastic was starving (under-extrusion), found later to be 205 °C being too cold for this spool (open issue 8)
- Photos, recording, logs: `prints/records/glorious_dragon_reprint_layer4_top.jpg`, `_side.jpg`, recorder "Glorious Baby Dragon 1.2x slow"

### 2026-11-20 19:56–19:57 — Spire garden stringing test — cancelled
- File: `spire_garden_temp_test.gcode`
- Spool: 7, neon green PLA
- Settings: temperature bands by height, to test stringing
- What happened: cancelled within a minute to go back to the dragon.
- Result: nothing printed
- Photos, recording, logs: recorder "Spire garden stringing test"

### 2026-11-20 19:58–20:10 — Glorious Baby Dragon at 1.2×, 0.20 mm, 205 °C — failed
- File: `glorious_dragon_1.2x_pla_020_205.gcode`
- Spool: 7, neon green PLA
- Settings: 205 °C, 0.20 mm layers, thin-wall detection on, slowed speeds
- Changed since the last print with this spool: 0.20 mm layers, thin-wall detection
- What happened: in the first layer the head piece came out as an outline only. Paused, then cancelled. The owner said the nozzle was blocked, which was right.
- Result: failed, starved first layer
- What did not: still 205 °C (open issue 8)
- Photos, recording, logs: `prints/records/glorious_dragon_underextrusion_head.jpg`

### 2026-11-20 20:16–20:17 — Glorious Baby Dragon, 0.20 mm, 205 °C, try 4 — failed
- File: `glorious_dragon_1.2x_pla_020_205.gcode`
- Spool: 7, neon green PLA
- What happened: started again after a flush; the head piece came out hollow again within the first minute. Cancelled.
- Photos, recording, logs: `prints/records/glorious_dragon_try4_starved_head.jpg`

### 2026-11-20 20:18–20:22 — Glorious Baby Dragon, flow capped at 2.5 mm³/s, 215 °C — failed
- File: `glorious_dragon_1.2x_lowflow.gcode`
- Spool: 7, neon green PLA
- Settings: 215 °C, maximum flow 2.5 mm³/s, fast watcher with automatic purge
- What happened: nothing came out of the nozzle at all; the head moved over an empty plate. Cancelled. A large purge tower was pushed out by hand afterwards.
- Result: failed, nothing extruded
- Photos, recording, logs: recorder (failed), `prints/records/watchfast_20261120-2020.log`, `-2021.log`

### 2026-11-20 20:29–20:40 — Flexi dragon (own design) with wings — failed
- File: `flexi_dragon_wings_pla.gcode`
- Spool: 7, neon green PLA
- Settings: 205 °C after a 245 °C purge, slowed flexi preset (0.20 mm Flexi In-Place), no brim
- What happened: the first wing printed solid, then a raised tangle formed at the head end. Cancelled at layer 3.
- Result: failed
- What did not: 205 °C (open issue 8)
- Photos, recording, logs: recorder (failed), `prints/records/watchfast_20261120-2029.log`

### 2026-11-20 21:20–21:27 — Small crystal cluster test (30 mm), back of the plate — failed
- File: `crystal_small_neon_test.gcode`
- Spool: 7, neon green PLA
- Settings: 205 °C, normal speeds (the profile that printed the fractal star well), park and purge moved to the back, bed measured only around the part
- What happened: only a loose tangle of thin strands where the crystal should be. Cancelled at layer 10. This ruled out the slowed speeds as the cause.
- Result: failed, starved
- Photos, recording, logs: `prints/records/crystal_test_neon_starved.jpg`, `prints/records/watchfast_20261120-2120.log`

### 2026-11-20 about 21:33–21:59 — "Dragon bubble" (the previous owner's file on the printer) — OK
- File: `obj_1_龙泡泡2.obj.3mf`, from the printer's own storage, started on the printer's screen by the owner
- Spool: 7, Elegoo PLA neon green
- Settings (from the printer's status): 220 °C, bed 55 °C, 255 layers, print speed 75 %, cooling fan 100 %
- What happened: printed right after five failures in a row with this spool at 205–215 °C. Not recorded by the recorder.
- Result: printed perfectly
- What worked: 220 °C for this spool. Comparing with our files showed 205 °C was too cold: it starved and jammed. FILAMENTS.md now says 220 °C (open issue 8).
- Photos, recording, logs: `prints/records/dragon_bubble_220C_finished.jpg`

### 2026-11-21 00:35–01:55 — Puck Low body — OK
- File: `puck_low_body.gcode`, sent from outside this project folder; the file is not here
- Spool: 6, black PETG
- Settings (from the printer's status): 235 °C, bed 75 °C, 134 layers, printer speed setting 156 %. Profiles not recorded.
- Result: finished OK. No photo.
- Photos, recording, logs: recorder "Puck-Low-body - black PETG"

### 2026-11-21 02:10 — Puck Low accents — cancelled at once
- File: `puck_low_accent.gcode`, sent straight to the printer by the owner's brother; not in this folder
- Spool: 9, Slic3D PETG orange
- What happened: cancelled within a minute; reason not recorded.
- Photos, recording, logs: recorder "Puck-Low-accents - orange PETG"

### 2026-11-21 02:35–02:43 — Puck Low accents — failed
- File: `puck_low_accent.gcode` (as above)
- Spool: 9, orange PETG
- What happened: stopped after 8 minutes and marked failed; what went wrong was not recorded.
- Photos, recording, logs: recorder "Puck-Low-accents - orange PETG" (failed)

### 2026-11-21 02:49–04:09 — Puck Low accents, third try — OK
- File: `puck_low_accent.gcode` (as above), 75 layers
- Spool: 9, orange PETG
- Settings: not recorded, so what changed from the failed try is unknown. This is why golden rule 7 now asks for every print, from anyone, to be written down.
- Result: finished in 1 h 16 min. No photo.
- Photos, recording, logs: recorder "Puck-Low-accents-3 - orange PETG"

### 2026-11-21 11:38–11:52 — Plain keycap for an MX switch (own design), top face down — cancelled
- File: `keycap_plain_orange_petg.gcode`
- Spool: 9, Slic3D PETG orange
- Settings: 245 °C first layer and rest, bed 75 °C, 0.20 mm, 4 mm outer brim with a 0.1 mm gap, seam at the back (plain), first layer 30 mm/s, outer walls 60, everything else 100 or less, acceleration 4000, fan 30–50 %; profiles "0.20mm Small Part Brim @AD5M" and a new "Orange PETG Slic3D (AD5M)" made from the clear PETG one
- Changed since the last print with this spool: settings not taken from the Puck Low prints the night before; temperature guessed from the clear PETG
- What happened: printed only the keycap, because "a regular single key" was read as the keycap alone. By 11:46 the owner had paused it from the printer at layer 2 and taken the plate off. The camera watcher paused it again at 11:48, reading the empty plate as a problem. Cancelled at 11:52.
- Result: one and a half layers: a PETG blob pulled off the nozzle and smeared onto the right side of the brim with a string trailing from it, a bump at the seam on the front edge, a thin string across the part
- What worked: purge and first-layer adhesion
- What did not: 245 °C (PETG gathered on the nozzle and dropped at the seam), the brim, the plain seam; printing only the keycap
- Photos, recording, logs: `prints/records/keycap_orange_petg_failed_closeup.jpg` (owner's photo), `prints/records/watch_20261121-1139.log`, recorder "Keycap plain orange PETG" (cancelled)

### 2026-11-21 11:54–12:17 — Full switch button: plain base and keycap together (own design) — OK
- File: `switch_button_plain_orange_petg.gcode`
- Spool: 9, Slic3D PETG orange
- Settings: 240 °C first layer and rest, bed 75 °C, 0.20 mm, no brim, seam at the back blended (scarf seam on outer walls) with a wipe at the end of each loop, same slowed speeds and fan as before; profiles "0.20mm Small Part PETG @AD5M" and "Orange PETG Slic3D (AD5M)"
- Changed since the last print with this spool: 245 → 240 °C, brim removed, blended seam and wipe added; base printed as well as the keycap
- What happened: purge, first layer and every layer clean on camera; halfway and finished phone notifications sent. Phone 2 was offline, so only phone 1 watched and recorded.
- Result: both parts square with smooth edges, no blobs or strings; 19 minutes, 6 g. Fit (owner, that evening): the keycap's + socket was a little too big, so the cap sat loose on the switch's stem. The print file shows it printed exactly as designed (4.15 × 1.35 mm), so the design was too generous; later designs use 4.10 × 1.30 mm.
- What worked: 240 °C, no brim on parts sitting on a whole flat face, blended seam with a wipe
- What did not: the + socket at 4.15 × 1.35 mm was a little loose on the stem
- Photos, recording, logs: `prints/records/switch_button_orange_finished_phone1.jpg`, `prints/records/watch_20261121-1154.log`, recorder "Switch button plain orange PETG"

### 2026-11-21 15:12–16:54 — Puck Low 2 test: seven-part puck (round case, body with lid and latch, toothed disc, flat parts), "fast" — OK
- File: `puck_low2_test.gcode` (sliced and sent from a computer or session outside this checklist; the file is not on the owner's computer)
- Spool: 9, Slic3D PETG orange
- Settings: from the printer and recorder only: 240 °C, bed 75 °C, 115 layers, about 137 mm/s shown mid-print, brims on the parts (seen on camera). Layer height, seam, fan and profiles not recorded.
- Changed since the last print with this spool: unknown (not sliced by this checklist); 240 °C and bed 75 °C match the clean switch button
- What happened: recording started 15:12 by whoever sent it, file sent straight to the printer (no 3D preview on the Home Assistant tab, no "Started" notification because the recorder did not send one yet). Halfway notification 16:13 at 51 %. Finished 16:54 after 1 h 36 min (estimate 2 h 03 min); the recording was stopped and marked OK at 16:54.
- Result: last camera frame shows all seven parts complete and standing, edges clean, brims attached; a few fine strings inside the body part. Not looked at by hand by this checklist.
- What worked: 240 °C / bed 75 °C on a large multi-part plate with this spool; no lifting
- What did not: fine strings inside the body (likely travel moves across the open cavity); the print bypassed the recorder, so no 3D preview. This led to the printer's address being taken over by the recorder (see CHANGELOG, 2026-11-21 "Automatic 3D preview for every print").
- Photos, recording, logs: `prints/records/puck_low2_test_end_phone1.jpg` (last frame of the recording), recorder "Puck-Low-2-test - orange PETG - fast"

### 2026-11-21 21:38–22:21 — Acorn clicker rev D, two round parts ("both.gcode") — OK (recording marked OK; result not seen)
- File: `both.gcode` (sliced and sent from another computer, 192.168.68.50, through the printer's usual address; first print through the recorder's stand-in at .52; the 3D preview was built automatically)
- Spool: 9, Slic3D PETG orange
- Settings: from the printer and the preview only: 240 °C, bed 75 °C, 0.20 mm layers, 102 layers, brim on, slicer supports on, estimate 37 min and 9.5 g. Seam, fan and speeds unknown (the recorder did not keep the file).
- Changed since the last print with this spool: brim and supports on (the clean switch button had neither); otherwise unknown
- What happened: recording started 21:30 ("Acorn clicker rev D - orange PETG"); sent 21:38 (one earlier attempt at 21:38:07 failed with "no route to host" between the recorder and the printer, the next went through); Started notification 21:39 with recording on and 3D preview; first layers clean on camera at 21:49; halfway 22:04; ended about 22:21. The finished screen was cleared before the recorder looked, so the last notification read "Print ended (ready) at 0 %" instead of "Finished" (fixed in the recorder the same evening). Recording stopped and marked OK 22:23.
- Result: not seen by this checklist; the plate had been taken off before the recording stopped.
- What worked: the automatic 3D preview and Started notification for a print sent from another computer
- What did not: the finished notification's wording; no finished photo before the parts came off (step 43)
- Photos, recording, logs: `prints/records/acorn_clicker_rev_d_midprint_phone1.jpg` (21:49), recorder "Acorn clicker rev D - orange PETG"

### 2026-11-21 22:40–22:57 — "checklist-tests-21nov" (sent from another computer) — cancelled
- File: `checklist-tests-21nov.gcode` (sent from 192.168.68.50; 35 layers, estimate about 37 min; 3D preview built automatically)
- Spool: 9, Slic3D PETG orange (bed target 75 °C)
- Settings: not recorded (sliced outside this session)
- What happened: recording started 22:40 by the sender, file sent 22:40, Started notification 22:41. The owner cancelled it at about 22:56 during the start (bed measuring / first moves) so the acorn could print; the recorder's "Print ended (canceling)" notification went out 22:57. Recording stopped and marked cancelled by this session.
- Result: nothing printed on the plate; a small curl of orange PETG was left hanging from the nozzle tip.
- Photos, recording, logs: recorder "Checklist-tests-21nov" (cancelled)

### 2026-11-21 22:59–23:46 — Acorn clicker: round-bottom nut, scaly cap with stalk (the keycap), MX fit tester — OK
- File: `acorn_clicker_orange_petg.gcode` (design `designs/acorn_clicker/acorn_clicker.py`, viewer https://claude.ai/artifact/QyMaDhigQAuG4eEttiwENS)
- Spool: 9, Slic3D PETG orange (on the printer since the morning, under 1 day)
- Settings: 240 °C first layer and rest, bed 75 °C, 0.20 mm, 3 walls, 15 % infill, no brim, no slicer supports (the cap has its own snap-off column under its hanging stem, 0.2 mm gap), seam at the back blended (scarf) with a wipe, first layer 30 mm/s, outer walls 60, everything else 100 or less, acceleration 4000, fan 30–50 %; profiles "0.20mm Small Part PETG @AD5M" and "Orange PETG Slic3D (AD5M)". Nut printed upside down (switch hole facing down), cap rim down. Switch plate exactly the switch button's (14.1 mm hole, 1.5 mm plate that prints 1.6); cap + socket 4.10 × 1.30 mm; fit tester sockets 4.00 × 1.20, 4.05 × 1.25, 4.10 × 1.30.
- Changed since the last print with this spool: same settings as the clean switch button; new socket size (4.10 × 1.30 instead of 4.15 × 1.35)
- What happened: tip checked on camera before the start (step 33): a small PETG curl from the cancelled print hung from it. A hands-free purge blob at 240 °C in the front-right corner was made; the owner then cleaned the tip and plate and asked to start without extra purge lines. Recording started, finished screen of the cancelled print cleared, sent 22:59 (preview stored, Started notification 22:59, recording on). Nozzle stayed at 140 °C through homing and bed measuring. The leftover curl went into the start of the purge line. First layer clean on all parts (cap rim ring with the support foot centred, nut collar with the square hole, fit tester). Halfway notification 23:25; finished 23:46 after 44 min (estimate 46), Finished notification sent. Camera watcher: first start stopped at once (its 00:30 time limit was read as already past at 23:00; fixed), restarted, about 160 OK answers, no alerts.
- Result: on camera, all three parts complete: the nut's dome round and smooth, the cap's scales crisp, the fit tester complete; nothing lifted. The plate was taken off within a minute of finishing, so the record photo is the watcher's frame a few seconds before the end. Owner, that night: came out pretty much perfect. Only fault: the switch sits a tiny bit loose in the nut; it stays in, but pulling the cap off pulls the switch out with it. The hole is the switch button's (14.1 mm), which clipped perfectly there; the new, snugger 4.10 × 1.30 socket now grips the stem harder than the clips hold. Next acorn: hole 14.0 mm.
- What worked: the clean orange PETG settings again; the nut upside down for a smooth round bottom with no supports; the cap rim down with its own snap-off column (no slicer supports); arranging all three on one plate; the automatic preview and all three notifications.
- What did not: the switch pulls out with the cap (hole 14.1 too loose against the snugger socket); the watcher's time limit across midnight (fixed in `watch_print.sh`); no photo on the plate after the end (the plate came off first)
- Photos, recording, logs: `prints/records/acorn_clicker_first_layer_phone1.jpg`, `prints/records/acorn_clicker_halfway_phone1.jpg`, `prints/records/acorn_clicker_finished_phone1.jpg`, `prints/records/watch_20261121-2301.log`, recorder "Acorn clicker - orange PETG"

### 2026-11-22 00:19–03:46 — Big plate: fidget cube (body + dial, 2 gears, slider, roller, keycap) and the big 4-switch acorn (nut + cap) — OK
- File: `fidget_cube_big_acorn_orange_petg.gcode` (designs `designs/fidget_cube/fidget_cube.py`, `designs/acorn_clicker/big_acorn.py`; viewers https://claude.ai/artifact/G2wQYyXoKpANTL5w9pKrQi and https://claude.ai/artifact/DKbNm33wogpC3s9HCV7LKK)
- Spool: 9, Slic3D PETG orange
- Settings: 240 °C, bed 75 °C, 0.20 mm, 3 walls, 15 % infill, no brim (the roller got its own 0.4 mm trim-off ring because it is taller than wide), no slicer supports (the big cap has four built-in snap-off columns), seam at the back blended with a wipe, small-part speeds, fan 30–50 %; profiles "0.20mm Small Part PETG @AD5M" and "Orange PETG Slic3D (AD5M)". Cube clicker face down, big nut holes down, big cap rim down. 204 layers, 68.3 g, estimate 3 h 41 min.
- Changed since the last print with this spool: same settings as the acorn; first multi-part plate this size
- What happened: tip checked on camera: a 2 mm ooze string from heating to 190 °C for brushing; the owner chose to start anyway, and it landed at the start of the purge line. Sent 00:19 through the printer's usual address (preview stored 12 s after the upload, Started notification 00:19). The Home Assistant tab showed "no preview" in those 12 s (card changed to say "Building the 3D preview" during the start). First layer clean on all parts. Halfway notification 02:04, finished 03:46 after 3 h 22 min, Finished notification sent. The session that started it ended overnight, so the recording was not stopped by hand: it stopped itself at 05:06 (marked OK the next evening) and the camera watcher ran on until its 05:30 limit, reporting a black camera after the recording switched the light off.
- Result: on camera at the end, every part complete and clean, nothing lifted (photo). Big acorn (owner, 2026-11-22): perfect for the switches on both sides: the four 14.0 mm holes in the nut and the four 4.10 × 1.30 mm + sockets in the cap were exactly the right size. Fidget cube fits (dial and gear snap pegs, slider gate and stops, roller fin, keycap in its well) not yet reported.
- What worked: the clean orange PETG settings on a 3.5 h plate of 9 parts; built-in snap-off columns instead of slicer supports; the trim-off ring for the tall roller
- What did not: the print was written down late (session ended); watcher did not stop at the finish
- Photos, recording, logs: `prints/records/fidget_cube_big_acorn_finished_phone1.jpg` (03:43), `prints/records/watch_20261122-0019.log`, recorder "Fidget cube + big acorn - orange PETG"

### 2026-11-22 20:39–23:39 — Airless honeycomb tennis ball, firm (one piece, 65 mm hollow honeycomb sphere on a printed cradle) — OK
- File: `tennis_ball_firm_orange_petg.gcode` (design `designs/handball/tennis_ball.py`, viewer https://claude.ai/artifact/UUamKX6NLGhqvW2izpFLK8)
- Spool: 9, Slic3D PETG orange
- Settings: 240 °C, bed 75 °C, 0.20 mm, the clean orange settings (no brim, blended seam with a wipe, fan 30–50 %) with a new profile "0.20mm PETG ball @AD5M": slow down for curled perimeters on, overhang speeds 30/15/8 mm/s. No slicer supports: slicer tree supports grew inside the ball through the holes, so the model brings its own cradle (36 radial fins and 3 rings up to 57°, 0.24 mm under the ball). Firm variant: 2.4 mm shell, 1.2 mm struts, 642 cells. 317 layers, 18.7 g, estimate 3 h 15 min.
- Changed since the last print with this spool: first sphere; new ball profile; designed cradle instead of supports
- What happened: sent 20:39 to .52; preview stored, Started notification 20:39. First layers clean on camera (fins and the centre patch). Halfway notification 22:19, ball at its widest point, every hexagon closed. The Haiku camera watcher paused the print twice by mistake: 22:56 at 74 % (its answer read "OK, PROBLEM: ... nothing is wrong", and the parser takes PROBLEM anywhere) and 23:04 at 79 % (it read the closing top as "printing in mid-air"). Each time the picture showed nothing wrong; resumed within about a minute; the nozzle dropped to about 228 °C on the second pause and reheated. Watcher fixed for the first case and turned off for the last 20 %; a false-alarm push went to the owner. Finished 23:39 (printcam: 2 h 54 min printing), Finished notification sent. The owner took the plate off within a minute, so the finish photo is the 23:39:28 zoomed shot.
- Result: the top closed perfectly, clean hexagons all the way over; one small string loop on the side and a few fine hairs inside holes (photo). Bounce, the cradle break-off and any marks from the two pauses not yet reported.
- What worked: one-piece honeycomb shell with no seams; designed cradle instead of slicer supports; slowed overhangs; predicted stringing was mild
- What did not: the camera watcher (two false pauses on a honeycomb part)
- Photos, recording, logs: `prints/records/tennis_ball_firm_finished_phone1.jpg` (brightened crop), `prints/records/tennis_ball_firm_finished_phone1_zoom.jpg`, `prints/records/watch_20261122-2039.log`, `watch_20261122-2256.log`, recorder "Honeycomb tennis ball firm - orange PETG"

### 2026-11-23 19:59–20:01 — C KIDS key clicker test (housing, keycap, five loose logo pieces) — cancelled
- File: `keyclicker_test_orange_petg.gcode` (sliced here)
- Spool: 9, Orange PETG (Slic3D)
- Settings: nozzle 240 / 240 °C, bed 75 °C, layer 0.20 mm, no brim, seam at the back blended with a wipe, small-part speeds (first layer 30, outer walls 60, rest 100 or less, acceleration 4000), fan 30–50 %; profiles "0.20mm Small Part PETG @AD5M" / "Orange PETG Slic3D (AD5M)". 111 layers, 9.4 g, estimate 29 min.
- Changed since the last print with this spool: first clicker keychain; the logo was five loose inlay pieces (C, K, I, D, S) to glue into pockets in the cap.
- What happened: before the start, the cold-nozzle camera check showed a thin orange string, about 4 cm, hanging from the tip. The owner said to start anyway (the purge line should take it). Recording started 19:59:01 (phone 1 only: phone 2 not answering), print sent 19:59:07. During heating and bed measuring the owner asked to stop: the logo should be part of the keycap, not separate pieces. Cancelled over the network at about 20:01, before any plastic came out.
- Result: nothing printed; plate clean on camera at 20:05.
- What worked: cancel over the network during bed measuring was clean; "clear platform" brought the printer back to READY.
- What did not: the design wasn't what the owner wanted (loose logo pieces). Phone 2 still unreachable.
- Photos, recording, logs: `/tmp/printcam/phone1-195820.jpg` (string on the tip), `/tmp/printcam/phone1-200535.jpg` (clean plate after cancel); recording 20261123-195900_C-KIDS-key-clicker-test-orange-PETG (cancelled).

### 2026-11-23 20:09–20:40 — C KIDS key clicker test v2 (housing + one-piece keycap with raised logo) — OK
- File: `keyclicker_test_orange_petg_v2.gcode` (sliced here; design `designs/keyclicker/clicker.py`, viewer https://claude.ai/artifact/JWPDUekhXYWe92pL2ZXK9E)
- Spool: 9, Orange PETG (Slic3D)
- Settings: nozzle 240 / 240 °C, bed 75 °C, layer 0.20 mm, no brim, seam at the back blended with a wipe, small-part speeds (first layer 30, outer walls 60, rest 100 or less, acceleration 4000), fan 30–50 %; profiles "0.20mm Small Part PETG @AD5M" / "Orange PETG Slic3D (AD5M)". 111 layers, 9.3 g, estimate 27 min 36 s. Housing upright on its floor; keycap upright, skirt and + post on the plate, the C KIDS logo standing 1.0 mm (5 layers) on its top. MX sizes as confirmed: 14.0 mm hole in a 1.5 mm plate, 4.10 × 1.30 mm + socket.
- Changed since the last print with this spool: first key clicker; the logo is now part of the keycap (the cancelled try had it as loose inlay pieces).
- What happened: a thin orange string was still looped from the nozzle tip on the cold check; the owner's standing instruction was to start anyway. Recording 20:09:14 (phone 1 only; phone 2 not answering), sent 20:09:17, Started push 20:09:41. Nozzle stayed at 140 °C or below through homing and bed measuring (20:09–20:13), then heated to 240. The string was dropped at the right end of the purge line; the tip was clean after. First layers flat and stuck. The camera watcher answered PROBLEM once at 20:15 about the purge line and its string (normal), so it was restarted with the purge line described as normal; no pause. PETG ooze curls were flicked onto the plate around the parts during the print and fine strings formed between the two parts. Halfway push 20:27:59. Finished 20:40 (28 min); Finished push 20:40:10.
- Result: both parts complete; housing walls straight and clean, well open; keycap top with the raised C KIDS logo visible on camera (letter detail to be checked in hand). A few fine strings between the parts and some loose curls on the plate.
- What worked: the clean orange settings again; a string on the nozzle was left behind on the purge line; the 1.0 mm logo printed on the cap without supports.
- What did not: stringing between parts and loose ooze curls on the plate (open issue 1/2 family); the watcher misread the purge line.
- Photos, recording, logs: `prints/records/keyclicker_test_v2_finished_phone1.jpg`, `prints/records/keyclicker_test_v2_finished_zoom.jpg`; recording 20261123-200914_C-KIDS-key-clicker-test-v2-orange-PETG (OK); watcher log `prints/records/watch_20261123-*.log`.

### 2026-11-23 21:10–21:45 — C KIDS key clicker v3 (closed floor, coned + post, less-string settings) — OK, stringy
- File: `keyclicker_test_orange_petg_v3.gcode` (sliced here)
- Spool: 9, Orange PETG (Slic3D), open on the printer since 2026-11-21
- Settings: nozzle 240 first layer / 235 rest, bed 75 °C, layer 0.20 mm, no brim, seam at the back blended with a wipe, small-part speeds, fan 30–50 %, retraction 1.0 mm (was 0.8), avoid crossing walls on; new profiles "0.20mm Small Part PETG less string @AD5M" / "Orange PETG Slic3D less string (AD5M)". 111 layers, 9.4 g, estimate 28 min.
- Changed since the last print with this spool: owner feedback on v2 — stringy inside, the + post broke off the keycap, didn't want the hole under the base. So: floor closed (no 9 mm push-out hole); a 45° cone joins the + post to the cap ceiling (5.5 → 8.3 mm, starts 0.4 mm above the switch top when pressed); 235 °C, 1.0 mm retraction, avoid crossing walls.
- What happened: a string hung from the cold nozzle again; started anyway per the owner's standing instruction, and the purge line took it. Recording 21:10:49, sent 21:10:50. Nozzle at or below 140 °C through homing and bed measuring, 240 for the first layer, 235 from layer 2. First layers good, solid closed floor. At 21:21 (layer 11) the owner paused it at the printer and resumed at 21:23 from the screen (Started push went out on the resume, 21:23:24). The owner then sent a photo of curly strings at the housing's back corner (keyring tab) and asked why it was failing now; chose to let it finish. More ooze curls were flicked onto the plate through the print. Halfway push 21:33:33. Finished 21:45 (34 min with the pause); Finished push 21:45:43.
- Result: both parts complete on camera; keycap with the raised C KIDS; strings at the housing's back corner and between the parts; curls on the plate. Fit and post strength not yet reported.
- What worked: closed floor and coned post printed with no supports; the purge line again took the nozzle string.
- What did not: stringing got no better at 235 °C with 1.0 mm retraction. The keycap came off with no + post at all, only strings where it should be, and strings over the top round KIDS. First blamed on a damp spool; the owner doubted it, and the G-code showed the real causes: (1) the + post stood on the plate as a single thin line-wide ring round the + (no foot), so it was knocked loose and turned to spaghetti (in v2 it "broke off"); the acorn's identical post stood on a snap-off column with an 8.4 mm foot; (2) both parts printed together, so every layer the nozzle hopped between them (strings at the keyring tab and between the parts) and over the top between the five logo islands. The spool printed the tennis ball almost string-free the day before.
- Photos, recording, logs: `prints/records/keyclicker_test_v3_finished_phone1.jpg`; owner's mid-print photo (strings at the tab); recording 20261123-211049_C-KIDS-key-clicker-v3-orange-PETG-less-string (OK).

### 2026-11-23 21:53–22:00 — C KIDS key clicker v4 (snap-off column, one part at a time) — failed
- File: `keyclicker_orange_petg_v4.gcode` (sliced here)
- Spool: 9, Orange PETG (Slic3D)
- Settings: the clean orange settings (240 °C, bed 75 °C, 0.20 mm, small-part speeds, retraction 0.8, blended seam with a wipe, fan 30–50 %), no brim, print sequence by object (keycap first at about X −53, then housing at about X +47); profiles "0.20mm Small Part PETG one at a time @AD5M" / "Orange PETG Slic3D (AD5M)". 159 layers, 9.6 g, estimate 30 min.
- Changed since the last print with this spool: snap-off column with an 8.4 mm foot under the + post (as on the acorn); one part at a time; back to 240 °C and 0.8 mm retraction.
- What happened: a short string on the cold nozzle; started per the owner's standing instruction. Recording 21:53:28, sent 21:53:29. Nozzle at or below about 142 °C through bed measuring. At 21:59 (layer 5) phone 1 showed a tangle at the keycap's place; paused at 21:59, then the full picture showed the plate empty there and the keycap's first layers stuck to the nozzle. Cancelled; recording marked failed.
- Result: nothing on the plate; the keycap's first layers stuck on the nozzle (to be removed by hand).
- What worked: the column and the one-at-a-time order sliced as intended (checked layer by layer).
- What did not: the keycap let go of the plate. Its footprint is only the 1.5 mm wall ring and the 8.4 mm foot, and it had no brim: checklist step 25 calls for a 4 mm brim on any footprint under 30 × 30 mm unless the PETG part sits on one whole solid face, which this ring does not. The "no brim" in the clean orange settings came from parts on a solid face and should not have been applied here. Printing one at a time also put it 5 cm left of the centre, likely outside the glue stick. In v2 and v3 the same ring held, but only just.
- Photos, recording, logs: `prints/records/keyclicker_v4_tangle_phone1.jpg`, `prints/records/keyclicker_v4_failed_phone1.jpg`; recording 20261123-215328_C-KIDS-key-clicker-v4-orange-PETG-one-at-a-time (failed).

### 2026-11-23 22:05–22:39 — C KIDS key clicker v5 (snap-off column, one part at a time, 4 mm brim) — OK
- File: `keyclicker_orange_petg_v5.gcode` (sliced here)
- Spool: 9, Orange PETG (Slic3D)
- Settings: 240 °C first layer and rest, bed 75 °C, 0.20 mm, small-part speeds, retraction 0.8, blended seam with a wipe, fan 30–50 %, 4 mm outer brim with a 0.1 mm gap, print sequence by object (keycap first at about X −53, housing second at about X +47); profiles "0.20mm Small Part PETG one at a time brim @AD5M" / "Orange PETG Slic3D (AD5M)". 159 layers, 9.9 g, estimate 30 min 48 s.
- Changed since the last print with this spool: 4 mm brim (v4 let go without one); glue stick on both part spots.
- What happened: the nozzle tip was clean on the cold check. Recording 22:05:03, sent 22:05:04, Started push 22:05:23. Nozzle about 140 °C through bed measuring. Keycap held on its brim through layer 5 (where v4 let go) and printed with no strings; housing followed. Halfway push 22:25:39. Finished 22:39 (31 min); Finished push 22:39:20.
- Result: both parts complete and clean on camera, no strings between the parts or on the plate, keycap with the raised C KIDS. Post, fit and logo detail to be checked in hand (pull the snap-off column out of the keycap first).
- What worked: printing one part at a time removed the strings that v2 and v3 had (same spool, same 240 °C), which confirms the hops between parts were the cause, not moisture; the 4 mm brim held the ring-footed keycap.
- What did not: nothing seen on camera.
- Photos, recording, logs: `prints/records/keyclicker_v5_finished_phone1.jpg`, `prints/records/keyclicker_v5_finished_zoom.jpg`; recording 20261123-220503_C-KIDS-key-clicker-v5-orange-PETG-brim-one-at-a-time (OK).

### 2026-11-24 20:36–20:48 — C KIDS 4-keycap colour-swap test (raised logo, white then orange) — cancelled
- File: `keycaps_ckids_test4_white_orange_petg.gcode` (built by `designs/keyclicker/plate_keycaps.py --cols 5 --rows 1`, checked by `check_plate.py`: all checks passed)
- Spool: 5, White PETG (Keytek), first use (opened today); 9, Orange PETG (Slic3D) planned for the logos after the pause (not reached)
- Settings: 240 °C first layer and rest, bed 75 °C, 0.20 mm, small-part speeds, retraction 0.8, blended seam with a wipe, fan 30–50 %, PA 0.05, 4 mm brim, bodies by layer then M25 pause (parked X −56.4 Y −108 Z 20), logos one keycap at a time; profiles "0.20mm Keycap plate bodies/logos @AD5M" / "White PETG Keytek (AD5M)". 4 keycaps + 20 mm purge block in a row; estimate 39 min, 10.1 g white + 0.5 g orange.
- Changed since the last print with this spool: first print with spool 5. The orange spool was about 5 h past the 3-day PETG limit; the owner chose to use it as it was.
- What happened: cold tip check at 20:34 showed a small white PETG curl on the nozzle (from heating to 190 °C for brushing); phone 2 refused connections. The owner chose to start anyway ("it should be okay after the purge lines") with phone 1 only. Recording 20:36:05, sent 20:36:07, preview stored, Started push 20:36:33. While it measured the bed the owner decided to redesign the keycap (face down, flush inlaid logo) and asked to cancel. Cancel sent over the network at 20:40:45 (during bed measuring, WAIT_ON_TOOL) and again at 20:42; a pause, M26 over 8899 and a cancel sent straight to 192.168.68.152 followed at 20:43–20:44: every one answered "Success" and was ignored. The printer purged and printed the first layers of all five parts. Owner pushed to press Stop on the screen; stopped about 20:48 (recorder: "Print ended" push 20:48:43). The recorder then logged a "cone-pair" job cancelled at 11 % (20:49) and a "print" job ended at 0 % (20:53), likely the screen being used; not investigated. Recording stopped and marked cancelled 20:58.
- Result: first 2–4 layers of four keycaps and the block, removed by the owner before the after-stop picture. Pause/swap not reached.
- What worked: the file built and checked cleanly; the start (140 °C through measuring, purge line) behaved as usual.
- What did not: the printer ignored every network cancel and pause during this print (open issue 11). The tip curl was not removed.
- Photos, recording, logs: `prints/records/keycaps_test4_tip_curl_phone1.jpg`, `prints/records/keycaps_test4_first_layers_phone1.jpg`, `prints/records/keycaps_test4_after_stop_phone1.jpg`; recording 20261124-203605_C-KIDS-4-keycap-colour-swap-test-white-orange-PETG (cancelled).

### 2026-11-24 21:08–23:02 — C KIDS face-down 4-keycap test (flush orange logo inlaid in white) — OK (face still to be judged in hand)
- File: `keycaps_ckids_facedown_test4_orange_white_petg.gcode` (built by `designs/keyclicker/plate_flush.py --cols 4 --rows 1`, checked by `designs/keyclicker/check_flush.py`: all checks passed; the checker caught the first-layer shrink still on and both mutation tests)
- Spool: 9, Orange PETG (Slic3D) for the letters (first layer only), then 5, White PETG (Keytek) for the bodies
- Settings: 240 °C both colours, bed 75 °C, 0.20 mm, keycaps face down (top on the plate), by layer, no brim, elefant_foot_compensation 0 (so the letters and the holes round them print at full size), seam back blended with wipe, PA 0.05, fan 30–50 %, small-part speeds; profile "0.20mm Keycap face-down @AD5M" / "White PETG Keytek (AD5M)". Logo = one 0.2 mm layer of letters; then M25 parked at X −100 Y −108 Z 20; after resume reheat, purge line at Y −106.5/−106.1, wipe, bodies. The first push-back of each colour was made 0.8 mm larger to undo the wipe retract (open issue 2), because that first line is on the visible face. 43 layers, 0.15 g orange + 7.4 g white, estimate 28 min plus the start.
- Changed since the last print with these spools: new design (face down, chamfered top edge, flush one-layer inlay, no snap-off column, no brim). The orange spool was past the 3-day PETG limit by the owner's choice (same as the test before).
- What happened: tip clean on the cold check (21:07). Recording 21:08:14, sent 21:08:16, Started push 21:08:37. Nozzle at 140 °C through homing and bed measuring (to 21:13:30), then 240. Purge line orange with a curl at its start. Letters 21:14–21:15: all four logos laid cleanly. M25 paused the printer at 21:15:27 (it switched the nozzle heater off; the bed stayed at 75 °C); the swap push went out 21:15:25, reminders 21:23 and 21:56. The owner swapped at about 22:34 (79 min paused); position held: the white faces went down centred round the letters. Network pause test at 22:36:48 worked within 3 s (issue 11); the print resumed by itself about 16 s later (probably the owner at the screen, not confirmed). The camera watcher, restarted after its 22:30 time limit, read the small parts at the back of the frame (and a hand in frame) as an empty plate and sent a PAUSED push at 22:39; the print kept printing (or was resumed at once); a false-alarm push followed and the watcher was not restarted; pictures checked by hand about every 90 s instead. A small white string tuft sat on the back-right corner of the left keycap from layer ~5 (likely the swap dribble or purge) and a fine string between the first two caps; neither caught. Finished 23:02 (Finished push 23:02:28). The recorder auto-stopped at 22:56 (estimate + 1 h did not allow for the 79 min pause), so the last 6 min are not recorded; marked OK afterwards. The plate was off within 90 s of finishing, before the finish picture.
- Result: four complete face-down keycaps, square, posts up, clean on camera. The face (orange in white) can only be judged in hand: edges, flatness, hold, colour.
- What worked: the M25 pause, the 79-minute wait without losing position, the reheat-and-purge after resume, centring of the white round the letters; the full-size first layer once the shrink setting was off.
- What did not: the watcher false alarm (issue 10); the recording's auto-stop; a small string tuft on one cap.
- Photos, recording, logs: `prints/records/keycaps_facedown_test4_letters_paused_phone1.jpg`, `keycaps_facedown_test4_string_left_cap_phone1.jpg`, `keycaps_facedown_test4_70pct_phone1.jpg`, `keycaps_facedown_test4_plate_removed_phone1.jpg`; recording 20261124-210814_C-KIDS-face-down-4-keycap-test-orange-letters-white-PETG (OK, ends 22:56); watcher logs `prints/records/watch_20261124-2108.log`, `watch_20261124-2236.log`.

### 2026-11-26 09:23–09:50 — C KIDS clicker housing, blue (first print with spool 13) — OK
- File: `keyclicker_housing_corner_blue_petg.gcode` (corner keyring lug, `clicker_housing_corner.stl` rebuilt from `designs/keyclicker/clicker.py`, sliced here, thumbnail added by hand)
- Spool: 13, Blue PETG Lite (Slic3D), first use (new spool, loaded by the owner)
- Settings: 240 °C first layer and rest, bed 75 °C, 0.20 mm, 3 walls, 15 % infill, small-part speeds (first layer 30, outer wall 60, travel 250, acceleration 4000), retraction 0.8, PA 0.05, fan 30–50 %, seam back with blended (scarf) seam and wipe on loops, no brim, no skirt (the housing stands on its whole solid floor); profiles "0.20mm Small Part PETG @AD5M" / "Blue PETG Slic3D (AD5M)" (a copy of the clean orange Slic3D settings). 111 layers, 7.69 g, estimate 20 min 53 s.
- Changed since the last print with this spool: first print with it. Compared with the v5 clicker (orange): housing alone, no brim.
- What happened: nozzle brushed by the owner (190 °C was set but the tip check came first), tip clean on camera at 09:23. Recording 09:23:18 (phone 1 only: phone 2 unreachable), sent 09:23:33, preview stored, Started push 09:23:37. Bed heated from 22 °C, nozzle held at 140 °C through homing and bed measuring (09:27:20–09:29:30), then 240. Purge line clean blue. First layer flat and solid; walls crisp and string-free on every check (layers 3, 4, 28, 30, 59, 92). Halfway push 09:43:18. Finished 09:50 (BUILDING_COMPLETED); Finished push 09:50:25. Recording stopped 09:50:34 (OK). Plate cleared over the network.
- Result: one complete blue housing, clean on camera. Fit of the switch and keycap still to be checked in hand. **Fit checked in hand by the owner (2026-11-26 22:20): fits well** (switch firm, keycap clicks and springs back, nothing loose), so the 25-housing plate went ahead. A thin pale vertical line on one corner at 78 % (seam or reflection), to check in hand.
- What worked: the Slic3D orange settings carried straight over to the blue PETG Lite; no brim needed on the solid 26 mm floor.
- What did not: the finish picture was dark and blurred (the lights switch off when the recording stops and the bed had been lowered), so the 78 % picture stands in. Phone 2 down the whole print.
- Photos, recording, logs: `prints/records/keyclicker_housing_blue_first_layers_phone1.jpg`, `keyclicker_housing_blue_78pct_phone1.jpg`, `keyclicker_housing_blue_finished_phone1.jpg`; recording 20261126-092318_C-KIDS-clicker-housing-blue-PETG (OK).

### 2026-11-26 09:54–10:17 — C KIDS raised-logo keycap test, one cap (white body, swap, red letters) — OK (owner: "that was perfect")
- File: `keycaps_ckids_raised_test1_white_red_slic3d_petg.gcode` (built by `designs/keyclicker/plate_keycaps.py --cols 2 --rows 1` with filament "White PETG Slic3D (AD5M)", checked by `check_plate.py`: all checks passed, thumbnail added). No prime pad (the pad was invented during this print).
- Spool: 11, White PETG Lite (Slic3D), first use, for the body and purge block; then 12, Red PETG Lite (Slic3D), first use, for the letters.
- Settings: 240 °C, bed 75 °C, 0.20 mm, keycap upright skirt down on its snap-off column with a 4 mm brim, 20 × 20 mm purge block beside it, profiles "0.20mm Keycap plate bodies/logos @AD5M"; bodies by layer, M25 parked at X −56.4 Y −108 Z 20, reheat, purge on the block, wipe, raised logo (1.0 mm) one cap at a time. 48 layers, about 13 min white + 1 min red, 4.18 g white + 0.17 g red.
- Changed since the last print with these spools: first prints with both. First raised-logo colour swap ever completed (the 2026-11-24 attempt was cancelled before the swap).
- What happened: the owner gave a timed green light ("start in about 5 minutes") while preparing the plate and loading white. My wait timer failed (zsh string comparison) and I homed the printer for the tip check at about 09:51:40, four minutes early, while the owner may have been at the printer: nobody hurt, but a mistake (the wait is now done in Python). Tip check at 09:54 showed a small white drop under the tip from loading; the owner chose to send anyway. Recording 09:54:52 (phone 1 only), sent 09:54:55, preview stored, Started push 09:55:02. Nozzle at 140 °C through homing and measuring, heating from 09:58:30. White purge line clean; first layer of both parts down flat with a small white curl near the nozzle at 10:00 (probably the drop from the tip), gone by layer 4. Walls clean and string-free through layer 33. Halfway push 10:06:31. Paused at 10:12 for the swap (no recorder push for the pause; I sent one with ./alert.sh). Owner loaded red and said "green light" at 10:15; still paused, so I resumed over the network at 10:16 (`jobCtl_cmd` continue, worked at once). Reheat, red purge on the block (a red string trailed from the nozzle), red letters on the cap 10:17, BUILDING_COMPLETED 10:17:44. The owner took the parts off within seconds, before the finish picture. Recording stopped (OK), plate cleared, heater off.
- Result: one white keycap with raised red C KIDS and the purge block, clean on camera. Owner's verdict in hand (10:20): "that was perfect".
- What worked: the purge block (it took the dirty start of the red); the network resume; the swap itself (position held). The owner liked the purge block and proposed a prime pad for every print (added the same morning, step 19).
- What did not: my early homing; the recorder treated the resume as a new print (second Started push and a Halfway push at 10:16, no Finished push; sent one myself); the finish picture missed the parts.
- Photos, recording, logs: `prints/records/keycaps_raised_test1_first_layer_phone1.jpg`, `_white_layer33_phone1.jpg`, `_paused_for_red_phone1.jpg`, `_red_purge_phone1.jpg`, `_red_letters_phone1.jpg`, `_red_letters_crop.jpg`, `_plate_cleared_phone1.jpg`; recording 20261126-095452_C-KIDS-raised-keycap-test-white-then-red-PETG (OK).

### 2026-11-26 10:23–10:48 — C KIDS clicker housing, red (first print with a prime pad) — OK
- File: `keyclicker_housing_corner_red_petg.gcode` (same housing and settings as the blue one, filament "Red PETG Slic3D (AD5M)", prime pad added by `prime_pad.py`: 12 × 6 mm, 3 layers, centre X −4.5 Y 22.3, 4.2 mm behind the housing's first line, with the start's missing 0.8 mm pushed on its first layer; thumbnail added)
- Spool: 12, Red PETG Lite (Slic3D), loaded since the raised keycap test
- Settings: 240 °C, bed 75 °C, 0.20 mm, small-part speeds, retraction 0.8, PA 0.05, fan 30–50 %, scarf seam at the back, no brim; profile "0.20mm Small Part PETG @AD5M". 111 layers, 7.7 g, estimate 20 min 53 s. Old start code (1.5 mm pull-back, no dab).
- Changed since the last print with this spool: first housing in red; first prime pad on any print.
- What happened: green light 10:22 (owner pulled off the red string); tip clean on camera at 10:22:54, no brushing. Recording 10:23:03 (phone 1), sent 10:23:05, Started push 10:23:08. 140 °C through measuring. At 10:28 a red ooze curl hung from the nozzle while it drew the purge line (owner: the heat-up ooze still rides on the nozzle and sometimes reaches the print; start code changed afterwards, open issue 2). At 10:28:42 red bits round the nozzle at the start of the first layer; by 10:29 the housing's first layer was a clean solid square. Walls clean on every check (layers 19, 52). Halfway push 10:41:15. Finished 10:48:27 (22 min); Finished push 10:48:22. Finish picture taken before the recording stopped (zoom 150 %): clean red housing, thin red string on the nozzle. Recording stopped (OK), plate cleared, heater off.
- Result: one clean red housing. The pad sits behind it, out of the camera's view; owner to check whether the curl ended up in the pad and the housing's first line is full.
- What worked: the pad file came through every check, and the first layer of the housing was clean despite the curl at the purge.
- What did not: the heat-up curl on the nozzle (open issue 2).
- Photos, recording, logs: `prints/records/keyclicker_housing_red_purge_curl_crop.jpg`, `_first_layer_crop.jpg`, `_47pct_crop.jpg`, `_finished_phone1.jpg`; recording 20261126-102303_C-KIDS-clicker-housing-red-PETG-prime-pad (OK).

### 2026-11-26 10:55–11:18 — C KIDS raised-logo keycap, one cap, white body with BLUE letters (first print with the new start code) — OK on camera
- File: `keycaps_ckids_raised_test1_white_BLUE_petg.gcode` (the one-cap raised test file, given the new start code: 2.5 mm pull-back before heating and a 2 mm dab at the purge start; prime pad 12 × 6 mm, 3 layers, centre X −0.6 Y −19, in front of the cap and block; blue thumbnail; `check_plate.py` all checks passed, pads checked)
- Spool: 11, White PETG Lite (Slic3D), then 13, Blue PETG Lite (Slic3D) for the letters
- Settings: as the red-letter test (240 °C, bed 75, brim, bodies by layer, M25, purge on the block, raised letters 1.0 mm).
- Changed since the last print with these spools: new start code (first use) and a prime pad; blue letters instead of red.
- What happened: owner loaded white and said start. Plate empty on camera; a small white drop under the tip after loading; the owner wiped it with a cloth (seen on camera 10:54:50). Recording 10:55:21, sent 10:55:22, Started push 10:55:30. 140 °C through measuring, heating from about 10:59:40. While heating a string still oozed from the nozzle; the dab printed at the purge start (visible at the right end of the purge line) but a small curl still hung on the nozzle during the purge (11:00:36). The nozzle then laid the pad first (11:00:45, a small white bit beside it) and the cap and block first layers came out clean with nothing on them (11:01:52). Paused at 11:13:45; recorder sent "Print ended (pause)"; I sent the swap push with a picture. Owner loaded blue and resumed at 11:16:57 (on the screen). Blue purged on the block (a thin blue string draped off the block's side), letters printed, BUILDING_COMPLETED 11:18:41. Finish picture before the recording stopped (zoom 200 %): white cap with raised blue C KIDS, block with a blue top and a blue string. Recorder again sent Started and Halfway after the resume and no Finished push; sent one myself (open issue 14).
- Result: one white keycap with raised blue C KIDS, clean on camera. Verdict in hand pending.
- What worked: the prime pad caught the heat-up curl that the dab did not; no defect on the cap. The swap and resume.
- What did not: the dab alone did not hold the curl (a curl still rode on the nozzle through the purge); the bigger pull-back did not stop the ooze while heating. The recorder's resume bug.
- Photos, recording, logs: `prints/records/keycap_blue_purge_dab_curl_crop.jpg`, `keycap_blue_pad_crop.jpg`, `keycap_blue_first_layer_crop.jpg`, `keycap_blue_paused_for_blue_phone1.jpg`, `keycap_blue_letters_crop.jpg`, `keycap_blue_finished_zoom_phone1.jpg`; recording 20261126-105521_C-KIDS-raised-keycap-white-with-BLUE-letters (OK).

### 2026-11-26 12:15–19:55 — C KIDS keycap plate 1: 41 raised-logo caps, white with RED letters — complete, 3 caps lost, tangles
- File: `keycaps_ckids_raised_41_white_RED_petg.gcode` (`plate_keycaps.py --cols 7 --rows 6`, 41 caps + purge block at 28.2 mm pitch out to X ±98, 4 mm brims, by layer; new start code (2.5 mm pull-back + dab); prime pad front centre; `check_plate.py` all checks passed)
- Spool: 11, White PETG Lite (Slic3D) for the bodies; 12, Red PETG Lite (Slic3D) for the letters
- Settings: 240 °C, bed 75 °C, 0.20 mm, small-part speeds, retraction 0.8 (process) / 1.2 (filament override not set for white), Auto Lift 0.4 mm, travel acceleration 10 000 mm/s², 3 × 3 bed measurement, M25 swap, letters one cap at a time. Estimate 5 h 48 min, 82.5 g white + 4.3 g red.
- What happened: the owner sent with a small white drop on the tip after loading (owner's choice). Recording 12:15:12, sent 12:15:16, Started push 12:15:41. First layer flat across the plate. Camera watcher started in a new alert-only mode (NO_PAUSE=1; also waits quietly through pauses). About 13:00 one cap in the left (outer) column lifted; the owner removed it about 13:15 (recording: intact at 13:13:42, gone at 13:15:42; the lift itself is too small to see in the video). The printer kept printing that cap in the air, which grew into a nest at that spot from about 13:30. At about 13:30 the owner's photo showed a second cap (front row, middle) had lost its snap-off column and + post; without the post its ceiling had nothing under it and collapsed into strands on top of the cap at about 15:15. 13:34 paused at the owner's choice to pull the first tangle out; resumed later by the owner. The watcher pushed 7 alerts from about 15:40 about the two nests. About 16:33 the owner paused again because it looked bad, cleared it, and resumed at about 18:55 (I wrongly took that pause for the colour-change stop). The colour stop came by itself at 19:16:27 (83 %; I had a backup network pause ready at 86 %). Swap push sent by hand (recorder issue 14). Owner loaded red, resumed 19:20:24. Red letters clean on camera; a red squiggle where letters printed over empty spots. BUILDING_COMPLETED 19:54:56. Finish pictures before the recording stopped; recording stopped (OK), plate cleared, Finished push sent by hand.
- Result: 39 caps on the plate with red C KIDS letters, clean letters on camera; two positions empty (owner removed them), nests and squiggles at those spots. Count of good caps to be confirmed in hand. **Confirmed in hand by the owner (2026-11-26 22:45): 35 of the 41 caps turned out perfect.**
- Root causes (open issue 15): (1) one cap lost its grip on the plate (outer column near the plate edge; 3 × 3 bed measurement; 4 mm brim on a ring footprint); (2) one cap's slim post was knocked off by the nozzle crossing the plate at only 0.4 mm lift with fast travel; both then turned into tangles only because the printer cannot skip a failed part (single-part cancel not available on the stock firmware over the network, tested 19:56).
- What worked: the colour stop, the swap and the letters; the prime pad; the alert-only watcher.
- What did not: adhesion of one edge cap, a knocked post, and no way to stop printing a failed part.
- Photos, recording, logs: `prints/records/keycaps41_plate1_*.jpg`; recording 20261126-121512_C-KIDS-41-keycaps-plate-1-white-raised-letters (OK); watcher logs `prints/records/watch_20261126-1226.log`.

### 2026-11-26 22:36 – 2026-11-27 07:24 — C KIDS clicker housings, 25 blue (v2 plate) — OK (one column rough-walled, to check in hand)
- File: `keyclicker_housings_25_blue_petg_v2.gcode` (25 housings, 5 × 5, corner keyring lug, part labels in the file, prime pad on layers 0.2/0.4/0.6, thumbnail present)
- Spool: 13, Blue PETG Lite (Slic3D), on the printer since 2026-11-26
- Settings: 240 °C first layer and rest, bed 75 °C, 0.20 mm, 3 walls, 15 % infill, no brim (solid floor), no skirt, seam back with scarf and wipe on loops, PA 0.05, fan 30–50 %, speeds ≤ 100 mm/s, acceleration 4000, travel 250 with 0.8 mm lift, 5 × 5 bed measurement; profiles "0.20mm Small Part PETG @AD5M" / "Blue PETG Slic3D (AD5M)". 111 layers, 190.6 g, estimate 9 h 07 min.
- Changed since the last print with this spool: 25 parts instead of one; first plate with the v2 fixes from open issue 15 (lift 0.8 mm, travel acceleration 4000, 5 × 5 measurement).
- What happened: the owner gave the green light after the single housing fitted well. Phone 2 was offline, and the owner chose to start with phone 1 only. A red string and a blue speck were at the nozzle check. Recording 22:36:10, Started push 22:37:18. The start was clean: 140 °C through measuring, then 240; clean purge; first layer flat and solid on all 25. Camera watcher in alert-only mode (NO_PAUSE=1). At 00:33 (layer 16) it pushed one alert ("blob and blue strands" at the right-hand column), taken while the head was moving over that column. Checked by hand within 2 minutes: all 25 in place, no spaghetti. A false-alarm follow-up push went to the owner at 00:35. Another single odd answer at 01:25 was checked by hand too and was fine. Halfway push 04:22:55. Finished 07:24 (8 h 41 min, 26 min under the estimate); Finished push 07:24:04. The watcher did not see the finish: it kept answering until its 08:30 time limit, so the recording ran to 08:31 and was then stopped by hand (OK). Plate cleared over the network at 08:31; heaters off.
- Result: 25 complete housings standing in their grid, none moved or lifted. The 20 in four columns have smooth, glossy walls. **The 5 in the column nearest the printer's black vent panel (the right-hand column from phone 1) have rough, speckled walls**, visible from about layer 16 to the top. Light hairs between a few parts. A blue string hangs from the nozzle (remove before the next print). Fit and the rough walls still to be checked in hand.
- What worked: the v2 fixes: nothing knocked over or lifted across 25 parts and 8.7 hours; no brim needed; the 5 × 5 measurement; finishing early.
- What did not: one column's wall finish (open issue 16); the watcher's false alarm at the moving head and its missed finish; phone 2 down for the whole print.
- Photos, recording, logs: `prints/records/photos/20261127_blue_housings_v2_plate.jpg`, `20261127_blue_housings_v2_rough_column.jpg`; recording 20261126-223610_25-blue-clicker-housings-v2 (OK, phone 1 only); watcher log `prints/records/watch_20261126-2236.log` (about 2,700 answers, 25 PROBLEM, 1 alert sent).

### 2026-11-27 08:51–17:38 — C KIDS clicker housings, 25 blue (v2 plate 2, identical reprint) — OK (rough column again)
- File: `keyclicker_housings_25_blue_petg_v2.gcode`, byte-for-byte the same file as the night before (owner: "literally identical print")
- Spool: 13, Blue PETG Lite (Slic3D), on the printer since 2026-11-26; about 610 g left after this plate (estimate, not weighed)
- Settings: same as plate 1: 240 °C, bed 75 °C, 0.20 mm, lift 0.8 mm, travel acceleration 4000, 5 × 5 measurement, prime pad, 190.7 g (counted from the file's extrusion including purge and pad), estimate 9 h 07 min.
- Changed since the last print with this spool: nothing in the file. Before sending, the G-code of a rough-column housing (h19) was compared with a middle-column one (h01): identical move types, speeds and fan for layers 16–30, so issue 16 is not a slicer difference.
- What happened: tip check 08:49: clean metal but a 3–4 cm blue string hanging below it; first green light came with the string still visible on camera, so the start was held; the owner removed it and gave a second green light; tip clean on camera 08:50:51. Recording 08:51:02, sent 08:51:16, Started push 08:51:34. Phone 2 offline (No route to host) for the whole print; phone 1 only. Nozzle held 140 °C while homing/measuring, 240 °C at 08:59; purge line clean with the dab curl at its right end; first layer flat and solid on camera. Watcher alert-only (NO_PAUSE=1), 2,600 answers, 57 single PROBLEM answers (mostly the moving head over the right-hand column and the purge-line curl), no two in a row during the print. Halfway push 14:37:59. Finished 17:38 (8 h 41 min, 26 min under the estimate), Finished push 17:38:51. The watcher missed the finish again: after a finish the printer reports PAUSED, so it waited as if for a colour swap; when the owner then took the parts off it pushed a false "plate is empty" alert at 17:53. The owner took the plate off before the photo step; the finish photo is the watcher's picture from 17:38:20. Recording stopped 17:55 (OK).
- Result: 25 complete housings, none moved or lifted. **The 5 in the column nearest the vent panel (right-hand column from phone 1, X ≈ +70) have the rough, ribbed walls again**; the other 20 are smooth. **Owner, in hand afterwards: all 25 have the same streaky walls; that column only looks rougher because it is nearest the phone's light. Not a defect (issue 16 closed).**
- What worked: the v2 plate twice in a row with nothing lifted or knocked loose; the tip check catching the string.
- What did not: the right-hand column's walls (open issue 16); the watcher's finish detection (fixed in `watch_print.sh`: it now stops when the 8898 status is completed/cancelled/ready or the printer leaves BUILDING, and only BUILDING + PAUSED counts as a pause); no photo before the plate was emptied; phone 2 down.
- Photos, recording, logs: `prints/records/photos/20261127_blue_housings_v2_plate2_finished.jpg`, `20261127_blue_housings_v2_plate2_rough_column.jpg`; recording 20261127-085102_25-blue-housings-v2-plate-2---blue-PETG-13 (OK, phone 1 only); watcher log `prints/records/watch_20261127-0851.log`.

### 2026-11-28 21:15–23:44 — Front-door doorbell v8 prototype body + 2 board clamp plates, black — OK (prototype, fit to be checked in hand)
- File: `doorbell_v8_prototype_body_black_petg.gcode` (from `designs/door_box/plate_doorbell.py`: pill body face down turned 45°, the two ESP32 board clamp plates in the free corners; mic tab, button halo and bracket left off, so the plate needed no small-part slowdown; prime pad added by `prime_pad.py`; thumbnail drawn from the G-code by the new `render_gcode.py`)
- Spool: 6, Black PETG (Keytek). **Out of storage 7 days, past the 3-day PETG limit; the owner chose to print it anyway ("just print").**
- Settings: 240 °C first layer and rest, bed 75 °C, **0.28 mm layers (0.20 first)**, **2 walls, 8 % crosshatch infill, 3 top / 3 bottom layers**, no brim, no skirt, scarf seam at the back with wipe on loops, part fan off on layer 1 then 30–50 %, first layer 30 mm/s, outer walls 120, inner walls and infill 250, top surfaces 120, acceleration 8000 (outer walls 4000, first layer 500), travel 250 at 4000, lift 0.8 mm, retraction 1.2 mm @ 45 mm/s with 3 mm wipe, flow cap 13 mm³/s, PA 0.05, 5 × 5 bed measurement. Profiles "0.28mm Doorbell prototype @AD5M" (new, from "0.20mm Housing plate v2") and "Black PETG Keytek plate v2 (AD5M)" (new: the black spool with the blue plate-v2 retraction/lift/wipe). 143 layers, estimate 2 h 25 min, 86 g.
- Changed since the last print with this spool (Puck Low body, 2026-11-21): the plate-v2 retraction, lift and wipe; a fast prototype profile with thicker layers and fewer walls (the owner asked for about 2 hours; a prototype, not the final part).
- What happened: the owner gave the go ("just print! its ready"). Tip checked on camera at 21:15 (phone 1 was upside down at the time): bare brass, clean. Recording 21:15:25 (phone 1; phone 2 offline), sent 21:15:41, preview stored 21:15:44, Started push 21:16:06 **without its picture** (recorder: permission denied writing the picture into Home Assistant's folder). Nozzle held at 140 °C through homing and the bed measurement, heated to 240 only after 21:23. A fork of this session had started its own camera watcher at the same moment; the duplicate was stopped and one watcher kept (alert-only). Phone 1 had been moved to plate level: the first layer and purge colour could not be judged (the owner chose to leave it); black flat shapes were seen on the plate from layer 3. **False watcher alerts at 21:40 ("printing in mid-air") and 21:57 ("grey part off the plate")**: both the plate's own grey front lip/handle seen edge-on; follow-up pushes sent, the watcher restarted at 21:58 with the view described, and it answered OK from then on. Layers 10–13 (many small islands: posts, frames, clamp tops) ran about 3× slower than the slicer's per-layer plan; the walls above caught up and the total matched the estimate. The owner raised phone 1 to look down on the plate at about 22:30. Halfway push 22:46:04. Finished 23:43:57 (2 h 21 min printing; Finished push 23:43:57). **The plate was lifted off within about 30 s**, before the finish picture; the watcher's 23:43:26 picture stands in. Recording stopped 23:44:40 (OK). Plate cleared over the network, heater off.
- Result: one complete doorbell body (40 mm walls, smooth and glossy on camera) and two clamp plates. Fit of the real parts (reader on its standoffs, speaker on its ear bosses, amp, mic ring, both ESP32 boards under their clamps, inserts and screws) still to be checked in hand.
- What worked: the black spool printed cleanly despite the 7 days out (no stringing or rough walls seen on camera); the fast prototype profile hit its estimate (2 h 21 vs 2 h 25); the 140 °C start; a watcher description that names the plate's grey edge stopped the false alarms.
- What did not: false watcher alerts from the plate-level camera (open issue 10); no first-layer or purge check on camera; the Started push picture (open issue 18); the finish picture (plate lifted first); phone 2 offline.
- Photos, recording, logs: `prints/records/doorbell_v8_prototype_bed.png` (the file drawn on the bed), `prints/records/doorbell_v8_prototype_finished_phone1.jpg`; recording 20261128-211525_Doorbell-v8-prototype-black-PETG (OK); watcher logs `prints/records/watch_20261128-2116.log`, `watch_20261128-2157.log`.

### 2026-11-29 15:31–21:10 — C KIDS keycap plate 2: 35 raised-logo caps, red letters (first `_v2` keycap plate) — OK
- File: `keycaps_ckids_raised_35_v2_RED_letters.gcode` (35 caps, 6 × 6 grid at 30.2 mm pitch, by layer, M25 stop at 89 % for the letter colour)
- Spool: 11, White PETG Lite (Slic3D), off the printer since 2026-11-26 evening (about 3 days, unbagged as far as known); letters 12, Red PETG Lite (Slic3D)
- Settings: nozzle 240 / 240 °C, bed 75, layer 0.2 mm, **5 mm brims**, seam back + scarf, inner walls and infill 100, outer 60, travel 250 at 4000, lift 0.8 mm, retraction 1.2 + 3 mm wipe, PA 0.05, fan 30–50 %, 5 × 5 bed measurement, prime pad; profiles "0.20mm Keycap plate bodies v2 @AD5M" / "White PETG Slic3D plate v2 (AD5M)". Estimate 5 h 41 min, 71.8 g white + about 3.6 g red.
- Changed since the last print with this spool: 35 caps instead of 41, 5 mm brims instead of 4, lift 0.8 instead of 0.4, travel acceleration 4000, avoid crossing walls, 5 × 5 instead of 3 × 3 measurement (all from open issue 15).
- What happened: green light 15:30 (the camera could not see the nozzle tip from phone 1's low position, so the tip check was in the green light); sent 15:31; nozzle held 140 °C through homing and measuring, rose after 15:38. Purge line clean white (spool dry), but a short loop of it near the start stood up off the plate. First layer of all 35 caps flat with brims down. 15:58 the camera watcher paused the print (two "PROBLEM" answers about the purge loop and "parts shifted"; nothing was wrong); resumed over the network 16:00, paused about 1.5 minutes, nozzle stayed above 216 °C. The watcher was changed to never pause (open issue 10). Phone 1 dropped off Wi-Fi about 16:06–16:32 (no camera, recording gap); the owner then raised it, giving a much better view from above (open issue 19). 20:31 M25 stop: all 35 white bodies complete, none lifted, including the outside columns. Owner loaded red and resumed 20:36. Finished 21:10 (5 h 27 min of printing, 5 h 39 min total). The owner cleared the plate before the finish photo; the watcher's 21:09:53 picture is used.
- Result: 35 complete caps with red C KIDS letters on camera, plus the red purge block. In-hand count still to come from the owner.
- What worked: the 5 mm brims and the v2 plate settings: no cap lifted, not even in the outer columns (plate 1 lost one); white 11 after about 3 days out printed cleanly; the swap and resume.
- What did not: the purge line loop at its start (minor, front edge, away from parts); the watcher's false pause; phone 1 dropping off Wi-Fi for about 26 minutes; a thin red string on the nozzle after the letters.
- Photos, recording, logs: `prints/records/photos/20261129_keycaps35_v2_plate2_white_before_swap.jpg`, `prints/records/photos/20261129_keycaps35_v2_plate2_finished.jpg`; recording 20261129-153057_C-KIDS-keycaps-35-v2-plate-2 (marked OK); watcher logs `prints/records/watch_20261129-1531.log`, `watch_20261129-1600.log`, `watch_20261129-1607.log`

### 2026-11-29 21:17 – 2026-11-30 06:04 — C KIDS clicker housings, 25 blue v2 plate 3 (identical reprint) — OK
- File: `keyclicker_housings_25_blue_petg_v2.gcode` (25 housings, 5 × 5, estimate 9 h 07 min, 190.6 g)
- Spool: 13, Blue PETG Lite (Slic3D), about 610 g before this plate
- Settings: same as plates 1 and 2: nozzle 240 / 240 °C, bed 75, layer 0.2 mm, no brim (solid floor), scarf seam, lift 0.8 mm, travel acceleration 4000, PA 0.05, fan 30–50 %, 5 × 5 bed measurement, prime pad
- Changed since the last print with this spool: nothing (third identical plate)
- What happened: green light 21:16 (blue already loaded after keycap plate 2), sent 21:17; nozzle held 140 °C through homing and measuring, 240 °C at 21:25, blue purge and first layer clean; layer 6 at 21:30 flat. Phone 1 dropped off Wi-Fi briefly at 01:20 (50 s) and 01:26 (30 s), then 02:21–02:32, then from 04:11 to the end (by 06:04 it was back on Wi-Fi but IP Webcam had stopped: port refused). Each drop sent a camera push; the first one also stopped the watcher at 35 % because a failed status read ("? / ?") counted as "print ended". Both fixed in `watch_print.sh` overnight (see What did not). Halfway push 03:03 (Home Assistant). One hedged watcher PROBLEM at 03:07, not repeated. Watcher stopped at 04:49 because it was blind and only pushing camera alerts; printer status watched instead. Finished 06:04 (printer: 8 h 41 min), Finished push 06:04:48 without a picture (phone 1 off).
- Result: last pictures (03:50, 62 %; 04:11) show all 25 housings standing, clean square walls, none lifted. Finish not seen on camera; in-hand count to come from the owner.
- What worked: the same v2 housing file a third time; the alert-only watcher (no false pause all night); Home Assistant pushes (Halfway, Finished, camera).
- What did not: phone 1 kept dropping off Wi-Fi (open issue 20), so the end of the print and the finish photo were not seen; phone 2 still offline. The watcher took a failed status read as "print ended" (fixed: unknown reads are ignored and two real non-printing reads are needed) and sent a camera push on every short drop (fixed: only after 5 minutes down, at most every 30 minutes); new switch `QUIET_START=1` restarts it mid-print without a push.
- Photos, recording, logs: `prints/records/photos/20261130_blue_housings_v2_plate3_at62pct_last_picture.jpg` (03:50); recording "C KIDS housings 25 blue v2 plate 3 - Blue PETG Lite 13" (marked OK; camera gaps); watcher logs `prints/records/watch_20261129-2118.log`, `watch_20261130-0122.log`, `watch_20261130-0127.log`

### 2026-11-30 10:54–19:41 — C KIDS clicker housings, 25 blue v2 plate 4 (identical reprint, started from the printer's screen) — OK
- File: `keyclicker_housings_25_blue_petg_v2.gcode` (already on the printer; 25 housings, estimate 9 h 07 min, 190.6 g)
- Spool: 13, Blue PETG Lite (Slic3D), about 420 g before this plate
- Settings: same as plates 1–3 (240 / 240 °C, bed 75, 0.2 mm, no brim, scarf seam, lift 0.8, travel acceleration 4000, PA 0.05, fan 30–50 %, 5 × 5 measurement, prime pad)
- Changed since the last print with this spool: nothing
- What happened: the owner started it from the printer's own screen at about 10:54 after taking plate 3 off (asked afterwards whether it was the right file: yes). Recording started by me at 10:55, so the first Started push said "NOT recording" and a second one 30 s later said "recording on". Both phones were off (phone 1 on Wi-Fi but IP Webcam stopped since about 04:11; the owner chose not to restart it), so the whole print was followed only by printer status: 140 °C held through measuring, 240 °C by about 11:16, layer 3 at 11:22. Halfway push 16:40, Finished push 19:41 (printer: 8 h 41 min), both without pictures.
- Result: complete according to the printer; nothing seen on camera. In-hand count to come from the owner.
- What worked: the file a fourth time; starting from the screen works with printcam (pushes, recording).
- What did not: no camera at all (open issue 20), so no first layer check, no watcher and no finish photo (checklist steps skipped by the owner's choice).
- Photos, recording, logs: none (no camera); recording "C KIDS housings 25 blue v2 plate 4 - Blue PETG Lite 13" (marked OK, no video)

### 2026-11-30 19:44 – 2026-12-01 03:09 — C KIDS clicker housings, 25 blue v2 plate 5 (identical reprint from the printer's screen, low spool, speed 150 %) — FAILED: spool ran out, printer carried on without plastic
- File: `keyclicker_housings_25_blue_petg_v2.gcode` (already on the printer; 25 housings, estimate 9 h 07 min, 190.6 g)
- Spool: 13, Blue PETG Lite (Slic3D), about 230 g before this plate (not weighed): only just enough
- Settings: same file as plates 1–4, but the printer's speed setting was **150 %** (`printSpeedAdjust` 150 read from the printer after the finish; plates 1–4 ran at 100 %)
- Changed since the last print with this spool: speed 150 % on the printer's screen (not in the file)
- What happened: the owner started it from the printer's screen at about 19:44 and asked how they would know if the spool ran out. Answer: the AD5M's runout sensor pauses the print; printcam does not push on a pause, so a small background alert (BUILDING + PAUSED twice → push) ran all night. It never fired. Started pushes 19:44 ("NOT recording") and 19:46 ("recording on"), Halfway 00:56, Finished 03:09 (printer: 7 h 22 min), all through Home Assistant, no pictures. No camera all print (phone 1 IP Webcam stopped, phone 2 off the network), so no watcher.
- Result: **failed.** The owner found the plate in the morning: the spool had run out "ages ago" and the printer just carried on to the end with no plastic, then reported the print as complete (111/111 layers, status completed, no pause). All 25 housings unfinished; the owner counts the batch as waste. My first record (this entry, marked OK at 03:10) was wrong: it was based only on the printer saying "completed".
- What worked: nothing usable. (150 % cut the printer's time from 8 h 41 to 7 h 22, but that time includes printing with no plastic.)
- What did not: **the printer does not stop when a spool runs out.** I told the owner it would pause on runout and set an alert for a pause that never came. Likely reason: the filament end is fixed to the spool's core, so it never leaves the runout sensor; the extruder just stops pulling it through and the printer cannot tell. The spool's remaining weight (about 230 g) was an estimate from file weights, never weighed, against a 191 g job: no margin. With no camera (open issue 20) nobody could see the extrusion stop. The printer's "completed" status says nothing about whether plastic came out. New open issue 21.
- Photos, recording, logs: none (no camera); recording "C KIDS housings 25 blue v2 plate 5 - Blue PETG Lite 13 (low spool)" (marked OK, no video)

### 2026-12-02 09:22–15:22 — C KIDS keycap plate 3: 35 raised caps, red letters — complete per the printer (not seen; owner's count to come)
- File: `keycaps_ckids_raised_35_v2_RED_letters.gcode` (35 caps, estimate 5 h 41 min, 71.8 g, M25 stop for the letter colour)
- Spool: 11, White PETG Lite (Slic3D), and 12, Red PETG Lite (Slic3D) for the letters; both off the printer since 2026-11-29 evening (about 3 days, storage not given: the limit for PETG)
- Settings: same as keycap plate 2 (240 / 240 °C, bed 75, 0.2 mm, 5 mm brims, lift 0.8, travel acceleration 4000, avoid crossing walls, 5 × 5 measurement, PA 0.05, fan 30–50 %, prime pad)
- Changed since the last print with these spools: nothing
- What happened: the owner said "just print" when asked how the spools were stored, then gave the green light (white loaded, plate cleaned with glue stick, nozzle tip cleared, nothing blowing). Sent 09:22. Both cameras off (phone 1 IP Webcam stopped, phone 2 off the network), so no first layer check: the owner was asked to look. Nozzle 240 / bed 75 at layer 2 by 09:31. Halfway push 11:40. M25 stop 13:28 (84 %): my swap alert pushed at 13:29; the owner loaded red and resumed 14:53 (85 min wait). Finished 15:22 (printer: 4 h 29 min printing). The owner took the plate off before 16:33. Recording auto-stopped 16:35 (estimate too short for the swap wait).
- Result: complete according to the printer; not seen on camera. In-hand count to come.
- What worked: the v2 keycap file again; the swap push from a small status script.
- What did not: no camera again (issue 20). printcam reported the M25 pause as "Print ended (pause)" and the resume as a new "Started" plus a "Halfway at 84 %" (new open issue 22).
- Photos, recording, logs: none (no camera); recording "C KIDS keycap plate 3 - 35 caps red letters - White PETG Lite 11 + Red 12" (auto-stopped, no video)

### 2026-12-02 16:42–21:19 — C KIDS keycap plate 4: 35 raised caps, red letters — FAILED: filament tangled, cancelled at 80 %
- File: `keycaps_ckids_raised_35_v2_RED_letters.gcode` (35 caps, 5 h 41 min, 71.8 g, M25 stop for the letters)
- Spool: 11, White PETG Lite (Slic3D); red 12 waiting for the letters
- Settings: same as keycap plates 2 and 3
- Changed since the last print with these spools: nothing
- What happened: the owner gave the full green light; sent 16:42. No camera (issue 20). Halfway push 19:22. The white filament tangled on the spool; the owner found the plate ruined and cancelled from the printer's screen at 21:19 (80 %, a few layers before the M25 swap). The owner restarted the same file at once (21:21, plate 4b).
- Result: failed, all 35 caps lost (owner).
- What worked: nothing on this plate.
- What did not: a tangle on spool 11, not seen because there was no camera; the green light's "turns freely with no tangles or snags" check does not catch a tangle that forms further in. Open issue 23.
- Photos, recording, logs: none (no camera); recording "C KIDS keycap plate 4 - 35 caps red letters - White PETG Lite 11 + Red 12" (marked cancelled)

### 2026-12-02 21:21 and 23:14 — keycap plate 4 reruns from the network that never printed
- 21:21: sent by me after the tangled plate 4; the printer sat in HOMING for about two hours without heating. I did not check that it got past homing (now always checked: status read every 15 s until the nozzle is at 240 °C and layers are counting, plus a 25-minute stall push). The owner restarted the printer at about 23:12.
- 23:14: sent again; bed heated and it reached the bed measurement, then the owner cancelled it at 23:20 and started the same file from the printer's screen at 23:22 (next entry).
- Nothing printed either time; recordings marked cancelled.

### 2026-12-02 23:22 – 2026-12-03 09:33 — C KIDS keycap plate 4c: 35 raised caps, red letters (started from the screen) — complete per the printer
- File: `keycaps_ckids_raised_35_v2_RED_letters.gcode` (already on the printer)
- Spool: 11, White PETG Lite; letters 12, Red PETG Lite
- Settings: same as keycap plates 2–4
- Changed since the last print with these spools: nothing (spool 11 untangled by the owner after plate 4)
- What happened: started by the owner from the printer's screen at 23:22 (no recording: "NOT recording" push). Halfway push 02:00. M25 swap stop 04:20 (printcam pushed "Print ended (pause)", issue 22); the owner loaded red and resumed at 09:00 (4 h 40 min wait overnight). Finished 09:33 (printer: 5 h 27 min printing). No camera. Not written down at the time: recorded on 2026-12-04 from printcam's pushes.
- Result: complete according to the printer; owner's count to come.
- What worked: the keycap file again; the long overnight wait at the swap stop did not spoil the letters as far as the printer can tell.
- What did not: no recording, no camera (issue 20).
- Photos, recording, logs: none

### 2026-12-03 23:22 – 2026-12-04 01:36 — C KIDS clicker housings, 25 blue v2 (started from the screen) — cancelled at 19 %
- File: `keyclicker_housings_25_blue_petg_v2.gcode`; spool: a new blue PETG spool (the owner bought one; blue 13 was used up), details to add to FILAMENTS.md
- What happened: started from the printer's screen 23:22, no recording; cancelled at 19 % at 01:36. Reason not known (not written down at the time; recorded on 2026-12-04 from printcam's pushes). Three "Print ended (ready)" pushes 01:41–01:45 while the printer was reset.
- Result: cancelled; plate lost.

### 2026-12-04 01:47–10:32 — C KIDS clicker housings, 25 blue v2 plate 6 (started from the screen) — complete per the printer
- File: `keyclicker_housings_25_blue_petg_v2.gcode`; spool: the new blue spool
- Settings: same as blue housing plates 1–4 (100 % speed: it took the usual 8 h 41 min)
- What happened: restarted from the screen at 01:47 after the cancelled run; Halfway push 07:32, Finished 10:32 (8 h 41 min). No camera, no recording. Recorded on 2026-12-04 from printcam's pushes.
- Result: complete according to the printer; owner's count to come.
- Photos, recording, logs: none

### 2026-12-05 22:31 – ~23:55 — Strike electronics box v1 (box + L-shaped lid) — FAILED, cancelled by Claude at 27 % (layer 13/159)
- File: `prints/strike_box_v1_white_petg11.gcode` (box 70 × 56 × 32 on its back + L-shaped lid; 1 h 33 min estimate, 31.2 g)
- Spool: 11, White PETG Lite (Slic3D); off the printer about 2 days (the blue housing plates ran in between), so printed as-is
- Settings: "0.20mm Housing plate v2 @AD5M" + "White PETG Slic3D plate v2 (AD5M)": 240 °C / bed 75, PA 0.05, 0.20 mm layers, 3 walls, 15 % infill, retraction 1.2 mm @ 45 with 3 mm wipe, lift 0.8, travel accel 4000, scarf seam at the back, no brim, no skirt, prime pad (prime_pad.py), thumbnail added
- Changed since the last print with this spool: first non-keycap print on it
- What happened: the owner chose to print with **no cameras** (both phones off: phone 1 IP Webcam stopped, phone 2 off Wi-Fi), so the nozzle, purge line and first layer were not checked on camera; nozzle brushed by the owner at 190 °C before the green light. Sent 22:31. The owner reported it failing: the lid's front panel was printing in mid-air. Claude cancelled over the network at 27 % (status went to "cancel").
- Cause: **design error by Claude.** The lid's top flange ran 1.8 mm past the lid's front face, so after flipping the lid for printing only the flange's thin edge touched the bed and the whole 70 × 55 mm panel started 1.8 mm above it. Neither the STL check nor the plate render was used to look for parts not sitting on the bed; the 3D render showed the flange standing up and the problem was missed.
- Result: failed; plate scrapped.
- What worked: the box itself (on its back) was printing normally per the owner.
- What did not: lid floating; no cameras for the whole print.
- Fix: redesigned as v3 (`designs/door_box/wall_box.py`): closed 5-sided box + one flat 2 mm front panel printed flat beside it; the top-wall strip that would have bridged in the air removed; a check that the panel is one flat plate on the bed, and a scan for downward faces above the bed (only the 1.2 mm groove ledges remain). New file `prints/strike_box_v3_white_petg11.gcode` (1 h 26 min, 36.9 g). Open issue 24.
- Photos, recording, logs: recording "Strike box v1 - white PETG Lite 11" (no video, phones off), marked failed

### 2026-12-04 10:57–19:44 — C KIDS clicker housings, 25 v2 (colour as loaded, likely blue) plate 7 — complete per the printer
- File: `keyclicker_housings_25_blue_petg_v2.gcode` (the red and blue files have identical moves; only the colour label differs). Sent by me over the network after the owner asked for "another bases print".
- What happened: sent 10:57; homing, bed to 75 °C, measuring at 140 °C, 240 °C and layer 2 at 11:05 (checked with the new stall alarm). Halfway 16:42, Finished 19:44 (8 h 41 min). No camera.
- Result: complete according to the printer; colour and count to come from the owner.

### 2026-12-04 23:42 – 2026-12-05 08:29 — C KIDS clicker housings, 25 v2 plate 8 (from the screen) — complete per the printer
- File: `keyclicker_housings_25_blue_petg_v2.gcode`; started from the printer's screen, no recording. Halfway 05:27, Finished 08:29 (8 h 41 min). Recorded on 2026-12-06 from printcam's pushes.
- Result: complete according to the printer; colour and count to come.

### 2026-12-05 12:15–18:00 — C KIDS keycap plate 5: 35 raised caps (from the screen) — complete per the printer
- File: `keycaps_ckids_raised_35_v2_RED_letters.gcode` (same moves as the BLUE letters file; the letter colour is whatever was loaded at the stop). An earlier start at 12:12 ended at once.
- What happened: M25 swap stop 17:15, resumed 17:28, Finished 18:00 (5 h 27 min printing). No camera, no recording. Recorded on 2026-12-06 from printcam's pushes.
- Result: complete according to the printer; letter colour and count to come.

### 2026-12-05 20:31–21:33 — C KIDS keycap plate (from the screen) — cancelled at 12 %
- Started from the screen 20:31, cancelled 21:33 at 12 %. Reason not recorded. The printer then went to the strike box prints (another session).

### 2026-12-05 23:45 – 2026-12-06 01:17 — Strike electronics box v3 (white PETG 11) — complete per the printer (another session's print)
- Sent by the door-lock session (recording "Strike box v3 - white PETG Lite 11"). Halfway 00:44, Finished 01:17 (1 h 27 min). Details and result belong to that session's record; noted here so the run is not missing.

### 2026-12-06 01:22 / 02:15 – 11:49 — C KIDS keycap plate 6: 35 raised caps — complete per the printer
- File: `keycaps_ckids_raised_35_v2_RED_letters.gcode`. Started 01:22, started again from the screen at 02:15 (no recording of its own). Halfway 04:00, M25 swap stop 06:20, resumed 11:16 (about 5 h wait at the stop), Finished 11:49 (5 h 27 min printing). No camera. Recorded on 2026-12-06 from printcam's pushes.
- Result: complete according to the printer; letter colour and count to come.

### 2026-12-06 12:50 — C KIDS keycap plate 7: 35 raised caps — complete per the printer
- Sent by me over the network after the owner asked for "another keycap print" (an attempt from the screen at 12:40 had ended at once). The upload took about 5 minutes (slow network to the printer). 240 / 75 °C and layer 2 at 12:57.
- Halfway push 15:29. M25 colour-swap stop at 84 % at 17:49 (swap push sent 17:50); resumed 19:27 (about 1 h 38 min wait); finished 20:01, 5 h 27 min printing. Letter colour not reported to me.
- Recording auto-stopped at 21:19 (time limit, before I marked it); marked ok afterwards. Both cameras still off (issue 20), so nothing seen: result is the printer's word only, owner's count pending.
- At 23:12 the printer was busy at 220 °C nozzle, bed off, no file: someone using the screen (filament load/unload likely); left alone, platform not cleared by me.
- My swap watcher only noticed the end at 23:12, not at 20:01: after a finish the state stayed BUILDING-like for it until the screen was used. Lesson: also check 8898 `/detail` status `completed` in that watcher (watch_print.sh already does).

### 2026-12-06 23:13 – 2026-12-07 07:22 — C KIDS keycap plate 8: 35 raised caps (from the screen) — complete per the printer
- Found afterwards in the recorder's push log (nobody wrote it down at the time). File `keycaps_ckids_raised_35_v2_RED_letters.gcode`, started from the printer's screen (the first "Started" push at 23:13 had no file name and no 3D preview, the next at 23:14 named the file). Not recorded (no recording was started; both cameras off, issue 20).
- Halfway push 01:54. Colour-swap stop at 84 % at 04:14; resumed 06:48 (about 2 h 34 min wait); finished 07:22, 5 h 27 min printing. Spool and letter colour not reported; settings are the file's (same as keycap plates 2–7).
- Result: the printer's word only; nothing seen, count pending from the owner.

### 2026-12-07 23:26 – 2026-12-08 10:28 — C KIDS keycap plate 9: 35 raised caps (from the screen) — complete per the printer
- Found afterwards in the recorder's push log. A start at 23:26 ended at 0 % within a minute (state back to ready, reason unknown); the same file started again at 23:27 from the screen. Not recorded; cameras off.
- Halfway push 02:07. Colour-swap stop at 84 % at 04:27; resumed 09:55 (about 5 h 28 min wait); finished 10:28, 5 h 27 min printing. Blue (13) was on the printer afterwards (found at the next print's green light).
- Result: the printer's word only; nothing seen, count pending. The "completed" screen was still up at 17:00 and was cleared over the network before the next print.

### 2026-12-08 17:17–17:32 — Doorbell v9 camera check disc (blue PETG 13) — complete per the printer, fit not yet tried
- File: `prints/doorbell_v9_camera_check_blue_petg13.gcode` from `designs/door_box/stl/camera_check_disc.stl`: a Ø30 × 6.4 mm disc cut from the v9 doorbell body round the lens (the 2.4 mm face with the Ø8.6 lens hole + the new 3-walled camera socket, open on the ribbon side), printed face down. Tests the v9 socket before the full body.
- Spool: 13, Blue PETG Lite (Slic3D). I chose 12 (red, believed loaded after the keycap letters); the owner's green light said blue was loaded, so the file was sliced again for 13. On the printer for the last print, so dry enough by the Moisture Table.
- Settings: profiles "0.20mm Housing plate v2 @AD5M" + "Blue PETG Slic3D plate v2 (AD5M)": 240 °C, bed 75 °C both layers, 0.20 mm layers, PA 0.05, fan off layer 1 then 30–50 %, retraction 1.2 mm @ 45 with 3 mm wipe, lift 0.8, travel 250 / accel 4000, first layer 30 mm/s, outer walls 60, inner 100; no brim (small PETG part on one whole flat face), no skirt, prime pad by `prime_pad.py`, scarf seam at the back, 5 × 5 measurement, thumbnail added. Estimate 6 min 12 s, 1.88 g.
- What happened: both camera phones off the network (issue 20), so the tip could not be checked: nozzle heated to 190 °C and brushing asked for in the green light; owner: "blue but yes green light". Heater off, cooled to 132 °C, "completed" screen of keycap plate 9 cleared. Recording started 17:17:15 (no camera files). **First upload at 17:17:17 refused by the printer ("Send file error")**, retried 17:17:50: accepted. Started push 17:17:55. Nozzle held 140 °C through homing and the bed measurement, rose to 240 at 17:25 after it; layer 4 at 17:27, halfway push 17:29 (no picture), complete 17:32 (14½ min in all). Recording stopped and marked ok 17:32:34. **The Finished push was never sent by the recorder** (I cleared the completed screen about 30 s after the finish, before its next poll); sent by hand with `alert.sh` (no picture).
- Result: complete per the printer. Nothing seen (no cameras); the owner tries the camera module in it next.
- What worked: the 140 °C start; re-slicing straight away for the spool actually loaded.
- What did not: no cameras again (issue 20); first upload refused right after clearing; Finished push lost by clearing early (issue 25). Many `ff.py status` reads failed during the print (blank or broken pipe, the recorder holds the same 8899 session): treated as unknown.
- Photos, recording, logs: none from cameras; status log in the session scratchpad only; recording 20261208-171715 (ok, empty).

### 2026-12-08 18:01–21:14 — Doorbell v9.2 body (66 mm) + 2 board clamps (black PETG 6) — complete per the printer, not yet seen
- File: `prints/doorbell_v9_body_plate_black_petg6.gcode` from `designs/door_box/stl/pill_body.stl` (v9.2: 66 × 230 × 40 mm, face down, turned 45°) + `pill_board_clamp_x2.stl` twice (spring-finger clamps). The mic backplate was left off this plate: it is a small part, and step 22 would have slowed the whole body to 100 mm/s; it goes on the bracket plate.
- Spool: 6, Black PETG Keytek. Left out about 10 days since its last use; the owner chose to print it without drying ("JUST FUCKING PRINT, green light").
- Settings: new profile "0.24mm Doorbell final @AD5M" (halfway between the 0.28 prototype and full quality, the owner's choice) + "Black PETG Keytek plate v2 (AD5M)": 240 °C, bed 75 °C, 0.24 mm layers (0.2 first), 3 walls, 12 % infill, top 4 / bottom 3 layers; outer walls 90, top 100, inner/infill/solid 170, gap 75; acceleration 6000 (outer 3000, top 2500); flow capped 13 mm³/s; retraction 1.2 mm @ 45, 3 mm wipe, lift 0.8; no brim, no skirt, prime pad, 5 × 5 measurement, thumbnail. Estimate 3 h 11 min, 107 g.
- What happened: both camera phones off the network (issue 20), no tip check and no pictures. Upload 18:01:37 accepted first time; recording started 18:01:26 (no camera files); Started push 18:02 with 3D preview (167 layers). Status read every minute: steady 240 / 75 the whole way. Halfway push 19:49 (51 %, no picture). Finished 21:14 (3 h 7 min); Finished push sent 21:14:11 before anything was cleared (issue 25 avoided). The completed screen was cleared at the printer by 21:17 (not by me). Recording stopped and marked ok 21:17. No photo before the parts came off (no cameras; the owner went straight on to the next print).
- Result: complete per the printer, on time. Not seen by me; quality, fit of the camera socket, mic seat and clamps still to be checked by the owner.
- What worked: the 0.24 doorbell profile came in 4 min under its estimate; waiting for the Finished push before clearing.
- What did not: no cameras (issue 20), so no first-layer check, no watcher and no photo.
- Photos, recording, logs: none from cameras; recording 20261208-180126 (ok, empty).

### 2026-12-08 21:19–22:46 — Doorbell v9.2 wall bracket + mic backplate (black PETG 6) — complete per the printer, not yet seen
- File: `prints/doorbell_v9_bracket_micplate_black_petg6.gcode` from `designs/door_box/stl/pill_bracket.stl` (4 mm plate, 2 screw blocks 14 mm tall with M3 insert holes, slots for the old box's 2 wall screws, cable notch over the old wall hole) + `pill_mic_backplate.stl` (1.6 mm strap with 2 feet).
- Spool: 6, Black PETG Keytek, on the printer for the previous print (body plate, finished 21:14).
- Settings: "0.20mm Housing plate v2 @AD5M" (small-part speeds, step 22: outer 60, inner/infill 100, top 80, gap 50, accel 4000 / outer 2000) + "Black PETG Keytek plate v2 (AD5M)": 240/75, retraction 1.2 @ 45, 3 mm wipe, lift 0.8 (the filament values override the process's 0.8 / 2 / 0.4, checked in the file), no brim, no skirt, prime pad, thumbnail. Estimate 1 h 24 min, 33 g.
- What happened: green light from the owner straight after the body ("green light start next print asap!!!"), no photo of the body first. Cameras offline (issue 20). Upload 21:19:22 accepted first time; preview stored (70 layers); Started push 21:19:50; halfway push 22:04; at 22:30 the owner asked whether it could stop early (plate and mic strap were done at layer 20/70): no, layers 21–70 are the two screw blocks that hold the body's M3 inserts. Finished 22:46 (1 h 23 min); Finished push 22:46:28, then recording stopped (ok) and the completed screen cleared.
- Result: complete per the printer. Not seen; the owner checks the old-screw slots against the wall and the backplate against the mic board.
- What worked: Housing plate v2 profile for a plate mixing a big flat part and a small part; waiting for the Finished push before clearing.
- What did not: no cameras, no photos.
- Photos, recording, logs: recording 20261208-211919 (ok, empty).

### 2026-12-10 00:43–08:56 — Triceratops head 94 % (marble PLA 8) — complete per the printer, not recorded by its session
- File: `prints/triceratops_head_94pct_q018_marble_pla8.gcode`, sent through .52 (preview stored, recording on) by another session; a screen start at 00:39 came first and ended at once. Printing 8 h 10 min.
- Result: complete per the printer (Finished push 08:56). Not seen; no cameras (issue 20). Settings and outcome to be filled in from that session or the owner.

### 2026-12-10 12:26–13:20 — Unknown print `20261210092436_4317a51b.3mf` (slicer direct to the printer) — complete per the printer
- Sent straight to the printer (no .52 preview, no recording), 50 min. Model, spool and result unknown; found later in printcam's pushes.

### 2026-12-10 23:55 – 2026-12-11 00:15 — Unknown print `20261210205103_2ac7a2d6.3mf` (slicer direct) — complete per the printer
- Same as above: 19 min, no preview, no recording. Model, spool and result unknown.

### 2026-12-13 12:05–12:38 — Unknown print `20261213090405_52bdf906.3mf` (slicer direct) — complete per the printer
- 29 min, no preview, no recording (two screen starts at 11:54 and 11:57 ended at once first). Model, spool and result unknown.

### 2026-12-13 22:51–05:21 — Airless honeycomb ball 75 mm, green TPU 95A (spool 14) — complete per the printer, very stringy
- File: `prints/airless_ball_75mm_green_tpu14.gcode` from `designs/handball/tennis_ball_tpu.py 1.16` (the Nov 22 tennis ball scaled 1.16: 75.4 mm, shell 2.78 mm, struts 1.39 mm, 642 cells; cradle gap 0.30 mm for TPU, bottom flat 1.0 mm). 372 layers, 27.7 g, estimate 6 h 57 min.
- Spool: 14, Elegoo TPU 95A green, new. Owner asked for it "as big as possible" by 7 am, then asked for research first; settings in FILAMENTS.md (spool 14 note). Sizes tried: 65 mm 5 h 14 min, 73 mm 6 h 33 min, 78 mm 8 h 11 min.
- Green light 22:51 (TPU loaded, plate washed with glue stick). Sent 22:51:45 to .52, preview stored (372 layers). Recording failed: recorder disk I/O error (issue 26). Cameras off (issue 20). 
- 01:24, layer 104/372 (32 %), 230/45 °C: owner reports it is printing very stringy and said not to stop it. The file does about 70 retractions per layer (20,585 in all), each a 0.8 mm retract at 25 mm/s with a 0.2 mm z-hop, so each of the ~26,000 travels over an open cell can leave a hair. Likely causes, most likely first: the shape itself (a hole-covered ball is a stringing torture test); z-hop left on (the LulzBot airless-ball thread says turn it off for TPU); 230 °C at the hot end of the range; short retraction; possibly damp filament (listen for popping at the nozzle). Live option offered: lower the nozzle to ~222 °C; no answer, so it stayed at 230 °C to the end.
- 05:21: printer says complete, 372/372 layers, 6 h 26 min printing (estimate 6 h 57 min). printcam Finished push sent 05:21:35 (HA). Plate state cleared 05:22. No picture before removal (cameras off). Not yet checked in hand: whether it came off the cradle, roundness, how much stringing, whether any cell tore. Entry to be completed with the owner's report.
- Next TPU print: z-hop off, nozzle about 222 °C, retraction a little longer (1.0–1.2 mm), dry the spool first, consider fewer and larger cells. Clean strings with a quick moving heat-gun pass.

### 2026-12-15 22:38–2026-12-16 15:59 — One-piece TPU clog (CrocsL1.stl at 107 %, about men's US 10½), green TPU 95A (spool 14) — OK, hairy patches on unsupported overhangs
- File: `prints/croc_clog_107_green_tpu14.gcode` from `designs/shoe/slice_clog.py` (owner's `designs/shoe/CrocsL1.stl`, scaled 1.07 and turned to lean into the bed's corner: 210.2 × 206.1 × 217.0 mm; 303 mm long outside, about 283 mm inside, fits a foot up to about 275 mm). `cut_heel.py` cuts 4 mm off the heel tip so it stands on a flat 462 mm² patch instead of a 5 mm spot. 761 layers, estimate 17 h 29 min, 251.8 g. Viewer: artifact "One-piece TPU clog".
- Owner asked for "the biggest shoe we can print in one print, as fast as you would go safely". A true size 12 (about 316 mm) cannot fit in one piece.
- Spool: 14, Elegoo TPU 95A green, opened 2026-12-13, left out on the printer since the ball (about 1.5 days), not dried (owner chose to print now). About 970 g left (estimate from the ball, not weighed; job 252 g).
- Settings: nozzle 225 / 225 °C, bed 45 °C whole print, layers 0.28 mm (first 0.24), 2 walls, 3 top / 3 bottom, 8 % gyroid, organic tree supports at 30°, 0.3 mm top and bottom gap, 0.6 mm side gap, supports allowed everywhere, outer brim 5 mm, seam at the back, no skirt, prime pad (prime_pad.py, X 41.6 Y −26.7), thumbnail added. Speeds: first layer 20 (infill 25), outer 40, inner 60, sparse 80, solid 60, top 35, support 80, interface 40, travel 250, travel acceleration 4000, outer wall and top acceleration 2000, first layer 500. Flow capped at 4 mm³/s (what the ball proved). Fan 50–80 %, 100 on overhangs, off on layer 1. Retraction 1.1 mm at 25 mm/s with a 2 mm wipe, z-hop 0 (against step 21's 0.8 mm lift: one large part, and z-hop was named as a cause of the ball's strings), avoid crossing walls on. Start code exact, purge lines slowed to about 3 mm³/s for TPU (F900). Profiles "0.28mm TPU clog one piece @AD5M" + "Green TPU 95A Elegoo clog (AD5M)".
- Changed since the last print with this spool: z-hop 0.2 → 0, nozzle 230 → 225 °C, retraction 0.8 → 1.1 mm, layers 0.20 → 0.28, organic tree supports (first on this printer), brim.
- Step 28 checks on the file: first nozzle command 140 °C, `BED_MESH_CALIBRATE PROBE_COUNT=5,5` after homing, 225 °C only after the park, wipe over the purge line present, bed 45 °C throughout, nothing past ±110 mm, retraction moves E-1.1 and no Z lifts on travel (layers 20–22 sampled), thumbnail present.
- Faster options looked at first (owner asked "can we print faster?"): the first tree-support slice was 2 d 4 h 20 min and 513 g; thinner supports, 0.28 mm layers and 2 walls brought it to 18 h 51 min. 7 mm³/s flow would save about 3.7 h more, but only 4 mm³/s is proven with this TPU.
- Green light 22:37 from the owner, "no cameras": both phones off the network (issue 20) and the recorder's disk still failing (issue 26), so no recording, no nozzle-tip check on camera, no first-layer watch and no camera watcher. Owner checks the first layer by eye.
- 22:38:24 sent to .52, printer answered Success; 22:39:17 printcam stored the preview (761 layers).
- 22:39:44 printcam Started push sent (HA). Step 36: bed reached 45 °C by 22:40:30; nozzle held at 140 °C through homing and bed measuring (22:41–22:44); target went to 225 °C only at 22:44:11, after the measuring, and the nozzle reached 225 °C by about 22:45.
- 08:26 halfway push (layer 398/761), 15:59 printcam Finished push: 17 h 13 min (estimate 17 h 29 min). The owner cleared the plate before 19:08; no picture before removal (no cameras).
- Result (owner, 2026-12-16 with two photos): "printed great" apart from hairy, drooped patches: along the outside where the upper meets the sole edge, and on the inside of the heel collar near the vents. Strings much better than the ball.
- Cause (overhang map of the print orientation, `prints/records/photos/20261216_tpu_clog1_overhang_map.png`): the patches are walls that face down at 30–50° from flat while printing (about 200 cm²; supports start only below 30°, which covered about 50 cm²). At 0.28 mm layers each layer steps out about 0.4 mm there, a whole line width in the air, and the TPU droops into whiskers.
- What worked: one piece at 303 mm, 4 mm heel cut gave a stable stand, organic trees came off, z-hop off with 1.1 mm retraction and 225 °C cut the stringing, 4 mm³/s fed with no trouble for 17 h, glue stick released.
- What did not: the unsupported 30–50° overhangs (issue 28). Not dried; no cameras or recording.
- Photos: `prints/records/photos/20261216_tpu_clog1_hairy_outer_edge.jpg`, `..._hairy_inside_heel.jpg` (owner's). No recording (issue 26).

### 2026-12-16 19:14– — One-piece TPU clog, shoe 2 (mirror of shoe 1), green TPU 95A (spool 14) — printing
- File: `prints/croc_clog_107_mirror_green_tpu14.gcode` from `designs/shoe/slice_clog.py --mirror --name croc_clog_107_mirror_green_tpu14` (shoe 1 mirrored left-right in the print's X, same 210.2 × 206.1 × 217.0 mm box, same 4 mm heel cut). Estimate 17 h 34 min, 249.4 g; shoe 1 ran 16 min under its estimate.
- Spool: 14, left out on the printer since 2026-12-13 (3 days), not dried. About 715 g left by estimate (1 kg − ball 27.7 g − shoe 1 about 252 g − purges), not weighed; job 249 g.
- Settings: as shoe 1 except: nozzle 220 °C (was 225); overhang walls reversed on odd layers (`overhang_reverse`), extra loops on overhangs (`extra_perimeters_on_overhangs`), full fan from 10 % overhang (was 25 %), fully-hanging walls 6 mm/s and ¾-hanging 10 mm/s (were 8 and 12). Prime pad, thumbnail, start code with TPU-slowed purge as before.
- Why: issue 28 (hairy patches on unsupported 30–50° overhangs). Supporting them would cost 10–17 h (support to 35°: 27.7 h; 40°: 30.7 h; 50°: 34.7 h; 0.24 mm layers: 24.5 h); the owner asked for a fix only if it kept the same print time.
- Step 28 checks: 140 °C until after the 5 × 5 bed measurement, 220 °C after the park, purge slowed, wipe present, bed 45 °C throughout, nothing past ±110 mm, retraction 1.1 mm, no travel Z lifts (layers 20–22), overhang settings present in the file, thumbnail present.
- Green light 19:13 from the owner, "no cameras" (both phones still off the network, issue 20; recorder disk still failing, issue 26). 19:14:40 sent to .52, printer answered Success. 19:15:38 preview stored (761 layers); 19:15:59 Started push (HA, "done about 12:49 pm"). Step 36: nozzle held at 140 °C through homing and bed measuring (one reading of 143 °C, heater overshoot at the 140 °C hold); target went to 220 °C at 19:20:22, after the measuring.

### 2026-12-20 01:04– — Smart board pen ×2, one-piece, standing tip-up (black PETG 6) — printing
- File: `prints/smart_pen_x2_0.12mm_black_petg6.gcode` (from `designs/smart_pen/smart_pen.stl` via `designs/smart_pen/slice_pen.py`; viewer artifact "Smart board pen 3D"). Two copies at X −20 / +20, Y 0.
- Spool: 6, Black PETG Keytek. Last used 2026-12-08, about 12 days out with no record of sealing: past the 3-day PETG limit; **the owner chose to print it as-is**. The owner purged it themselves before the green light.
- Settings: process "Pen smooth upright @AD5M" (new, from "0.20mm Housing plate v2"): **0.12 mm layers (0.20 first)**, **5 walls, 80 % gyroid**, 5 top / 4 bottom, **8 mm outer brim**, no skirt, prime pad (prime_pad.py, pad at X 0 Y 18.4), seam at the back with scarf on the outer wall, **arc fitting on**, outer wall **40 mm/s at 1500 mm/s²**, inner/infill 100, first layer 30, travel 250 at 4000, avoid crossing walls. Filament "Black PETG Keytek plate v2 (AD5M)": 240 °C, bed 75 °C, PA 0.05, retraction 1.2 mm @ 45 with 3 mm wipe, lift 0.8 (checked in the moves: retract E-1.2, lift 4.88 → 5.68), fan off layer 1 then 30–50 %, min layer time 8 s, flow cap 13 mm³/s. 1249 layers. Estimate **7 h 37 min, 67.8 g** (≈ 34 g per pen).
- Changed since the last print with this spool: first upright, tall-and-thin part (150 mm tall on a 17 mm base, 9:1); first 0.12 mm layers, 80 % gyroid and 5 walls on this spool; first use of arc fitting.
- Step 28 checks: first nozzle command 140 °C, `BED_MESH_CALIBRATE PROBE_COUNT=5,5` after G28, nothing above 140 °C before measuring, wipe back over the purge line present, bed 75 °C throughout, brim present, no skirt, everything inside X −55…110 / Y −110…21, thumbnail added (render_gcode.py --thumb + add_thumbnail.py; prime_pad/render needed /usr/bin/python3 without -I for numpy).
- What happened: both phones off the network (issue 20) and recorder disk still failing (issue 26): **owner chose to print without cameras and without a recording**; owner said "ready to print, just print it" as the green light (no brushing; tip not seen on camera). A heater command to 190 °C for brushing had been sent and was cancelled: heater switched off and the nozzle confirmed at 116 °C (target 0) before sending. 01:04 sent to .52, Success; 01:04:17 preview stored (1249 layers); 01:04:38 Started push (HA, "done about 8:41 am"). Step 36: nozzle held at 140 °C (141.5 overshoot once) through homing and bed measuring; target went to 240 °C at 01:11:34, after measuring. Layer 3 at 01:12. A status-only watcher (alerts on pause/error/no answer) runs to the end.
- Result: (to fill in)
- Photos, recording, logs: none (no cameras, no recording).
