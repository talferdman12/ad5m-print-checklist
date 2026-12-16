# Filament on hand

Every spool available for this printer. The agent uses it to choose the material and colour for each print (stage 2, steps 7 and 8, from "Choose the filament for this print"), and to judge how the spool has been stored.

This list is only what is on the shelf. It never replaces the green light, which confirms the chosen spool is the one actually loaded: golden rule 2 still applies.

Printing temperatures come from the Material Table at the bottom of README.md, using the row in the "Material Table row" column. The "Box temp" column is only the maker's range printed on the box.

**Keep it current:** whoever buys, opens or uses up a spool updates this list the same day, and records the change in CHANGELOG.md.

| # | Material Table row | Product | Colour | Brand | Weight | Box temp | Box drying | Status |
|---|---|---|---|---|---|---|---|---|
| 1 | PLA (basic) | PLA Basic | Cyan | Unknown (cardboard spool) | ~1 kg | See label | — | Opened |
| 2 | PLA (basic) | PLA Basic | Red | Unknown (cardboard spool) | ~1 kg | See label | — | Opened, sealed with desiccant |
| 3 | Silk PLA | Silk PLA | Azure | Keytek | 1 kg | 210–230 °C | — | Boxed |
| 4 | Silk PLA | Silk PLA tri-colour | Blue / green / purple | Keytek | 1 kg | 210–230 °C | — | Opened 2026-11-20 |
| 5 | PETG | PETG | White | Keytek | 1 kg | 230–250 °C | — | Opened 2026-11-24; left on the printer since |
| 6 | PETG | PETG | Black | Keytek | 1 kg | 230–250 °C | — | Opened |
| 7 | PLA (basic) | PLA | Neon green | Elegoo | 1 kg | 190–230 °C | 55 °C, 8 h | Opened 2026-11-20; prints at 220 °C, not 205 |
| 8 | PLA (basic) | PLA Marble | Grey speckled stone | Elegoo | 1 kg | 190–230 °C | 55 °C, 8 h | Boxed (bought 2026-11-20) |
| 9 | PETG | PETG | Orange | Slic3D (Jaycar) | 1 kg | 230–260 °C | 65 °C, 8 h | Opened 2026-11-21 (first used for the Puck Low accents); left on the printer since |
| 10 | PETG | PETG | Transparent | Slic3D (Jaycar) | 1 kg | 230–260 °C | 65 °C, 8 h | Opened 2026-11-20 |
| 11 | PETG | PETG Lite (TL6447) | White | Slic3D (Jaycar) | 1 kg | 230–260 °C | 65 °C, 8 h | Opened 2026-11-26 (raised keycap test) |
| 12 | PETG | PETG Lite (TL6448) | Red | Slic3D (Jaycar) | 1 kg | 230–260 °C | 65 °C, 8 h | Opened 2026-11-26 (raised keycap letters); on the printer since |
| 13 | PETG | PETG Lite | Blue | Slic3D (Jaycar) | 1 kg | 230–260 °C | 65 °C, 8 h | Opened 2026-11-26 (first print: clicker housing); used again for raised keycap letters 2026-11-26 11:17; on the printer since |
| 14 | TPU 95A | TPU 95A (Jaycar TL6529) | Green | Elegoo | 1 kg | 220–240 °C | 70 °C, 8 h | New 2026-12-13, vacuum-sealed; first print: 75 mm airless ball |

## Notes on particular spools

- **Green TPU 95A Elegoo (14):** first TPU on this printer (2026-12-13). Starting settings from research (Flashforge TPU 95A datasheet tested on the AD5M at 230 °C, bed 40 °C, retraction 0.3–1 mm; Elegoo 220–240 °C, bed 30–50 °C, 20–30 mm/s, up to 60 with direct drive; Prusa: flexible supports need about 0.3 mm gap; airless balls are retraction torture tests, keep z-hop low): profiles "Green TPU 95A Elegoo (AD5M)" + "0.20mm TPU ball @AD5M": 230 °C, bed 45 °C, fan 50–80 % (100 on overhangs, off on layer 1), flow cap 4 mm³/s, outer wall 35 mm/s, inner 40, first layer 20, retraction 0.8 mm at 25 mm/s (push back 20), 2 mm wipe, z-hop 0.2, avoid crossing walls on, pressure advance off (untested). Start code purge lines slowed to about 3 mm³/s (F900). Glue stick as a release layer. Load gently; loosen the extruder spring if it clicks or kinks. Result 2026-12-14: printed all 372 layers (6 h 26 min) with no feed trouble, but very stringy (owner, at 32 %). Caused by: z-hop 0.2 on every travel, 230 °C, 0.8 mm retraction, over ~26,000 travels across open cells. Next time: z-hop off, about 222 °C, 1.0–1.2 mm retraction, dry first. 2026-12-15: one-piece clog (17 h 29 min, 252 g) with z-hop off, 225 °C, 1.1 mm retraction at 25 mm/s, 0.28 mm layers, organic tree supports (0.3 mm gaps), 5 mm brim, 4 mm³/s; not dried (left out about 1.5 days). Result: printed well, strings much better than the ball; hairy drooped patches only where walls face down at 30–50° unsupported (issue 28). Left out on the printer since 2026-12-13.
- **Silk PLA tri-colour (4):** the colour shifts along the spool, so a print changes colour by itself. Shinier when the outer walls are printed slowly.
- **Neon green PLA (7):** starved and jammed at 205 °C; a file from the previous owner printed it perfectly at 220 °C. Use 220 °C until a temperature test says otherwise (open issue 8).
- **Orange PETG (9):** use the settings that printed clean. Only the first three rows changed between the failed try and the clean one; everything else was the same.

  | Setting | Failed try (keycap, 2026-11-21) | Clean (switch button, 2026-11-21) |
  |---|---|---|
  | Nozzle, first layer and rest | 245 °C | **240 °C** |
  | Brim | 4 mm, 0.1 mm gap | **none** (part sits on a whole flat face) |
  | Seam | at the back, plain | at the back, **blended (scarf) seam, wipe at the end of each loop** |
  | Bed | 75 °C | 75 °C |
  | Fan | 30–50 % | 30–50 % |
  | Speeds | first layer 30 mm/s, outer walls 60, everything else 100 or less, acceleration 4000 | same |
  | Layer height, walls | 0.20 mm, 3 walls | same |

  Fit of small holes with these settings: holes print at their designed size (checked in the G-code of the switch button). An MX keycap's + socket at 4.15 × 1.35 mm was a little loose on the switch's stem; use 4.10 × 1.30 mm (a fit tester with 4.00, 4.05 and 4.10 rides along on the acorn print to confirm). With that snugger socket, an MX switch in a 14.1 mm hole (1.5 mm plate, prints 1.6) pulls out when the cap is pulled; use a 14.0 mm hole where a cap grips the stem. **Confirmed on the big acorn (2026-11-22): 14.0 mm holes (1.5 mm plate) and 4.10 × 1.30 mm + sockets were perfect on both sides. Use these two sizes for every MX switch part in this spool.**

  Overhangs and honeycomb (tennis ball, 2026-11-22): the clean settings plus slow overhangs (30/15/8 mm/s) and slow-down for curled perimeters printed a 65 mm honeycomb sphere (1.2 mm struts) with every hexagon closed and only one small string loop. Don't use slicer tree supports inside open shapes: they grow in through the holes; build a cradle into the model instead.

  Also printed well at 240 °C / bed 75 °C: the seven-part Puck Low 2 test plate (2026-11-21, 1 h 36 min, with brims), with only a few fine strings inside a hollow part.

  Also printed clean with these exact settings: the acorn clicker (2026-11-21, 44 min, 13 g): a 30 mm round dome printed upside down with no supports, and a scaly cap printed rim down with its own snap-off column under a hanging stem.

  Also clean with these settings on a big 9-part plate (fidget cube + 52 mm acorn, 2026-11-22, 3 h 22 min, 68 g).

  Key clicker test (2026-11-23, 28 min, 9.3 g): housing and keycap clean, a 1.0 mm raised logo with 1.2 mm letter strokes printed on the cap top. With two small parts side by side these settings left fine strings between them and flicked small ooze curls onto the plate; the parts themselves were clean. The next try (v3) at 235 °C with 1.0 mm retraction and avoid crossing walls was no better: strings at the keyring tab and between the parts. The cause was the plate, not the spool (it printed the tennis ball almost string-free the day before): the two parts printed at the same time, so the nozzle hopped between them every layer, and the keycap's + post stood alone on the plate as one thin ring and got knocked loose. Fix: print small parts one at a time ("0.20mm Small Part PETG one at a time @AD5M", print sequence by object) and stand a lone post on a snap-off column with a wide foot, as on the acorn. The "no brim" row above is only for parts that sit on one whole solid face; a hollow part standing on a thin wall ring (like the keycap printed skirt down) still needs the 4 mm brim from checklist step 25, or it lets go (v4, 2026-11-23). Confirmed by v5 (2026-11-23, 31 min): one part at a time plus a 4 mm brim, at the clean 240 °C settings, printed the keycap and housing with no strings at all.

  Flush logo layer (2026-11-24, face-down keycap test): one 0.2 mm layer of C KIDS letters at 240 °C laid cleanly on the plate, 0.15 g for four logos; white PETG bonded round it after an M25 swap.

  What the failed try looked like: a blob of PETG pulled off the nozzle and smeared onto the right side of the brim, with a string trailing from it; a bump where the seam started at the front; a thin string across the part. These are signs of PETG gathering on a too-hot nozzle and being dropped at the seam, which is what the three changes fix.
- **White PETG (5):** first used 2026-11-24 (4-keycap test, cancelled at layer ~4 for a redesign) with the clean orange settings (240 °C, bed 75, PA 0.05, fan 30–50 %, 4 mm brim): purge line and first layers looked normal on camera. Heating to 190 °C for brushing left a small curl on the tip, as the orange does. Face-down keycap test (same evening): four keycaps printed clean at 240 °C, bed 75, no brim, after an orange first layer; one small string tuft on one cap and a fine string between two.
- **Marble PLA (8):** small specks mixed in give a stone look, and the matte, speckled surface hides layer lines. With fine layers (0.12 mm or less) it can look and feel like one carved piece. Prints like basic PLA.
- **White PETG Lite (11):** first used 2026-11-26 (raised keycap test body) with the Keytek white settings (240 °C, bed 75, PA 0.05, fan 30–50 %, 4 mm brim): clean purge line and walls, no strings. Loading it left a small drop on the tip.
  2026-11-29 keycap plate 2 (35 caps, `_v2` file, 5 mm brims, 0.8 lift, retraction 1.2 + 3 mm wipe) after about 3 days off the printer: clean white purge line, flat first layer, no cap lifted, 71.8 g used. **Use the `_v2` keycap file as is.** About 760 g left (estimate, not weighed). 2026-12-02 keycap plate 4: **the spool tangled** around 80 % and ruined the plate; check it unwinds freely (no crossed loops) before each print. 2026-12-05 strike box v1 (housing plate v2 settings, 240/75): box walls printing normally per the owner; cancelled at 27 % for a design error (lid in the air, issue 24), not the spool. Off the printer about 2 days before it.
- **Black PETG Keytek (6):** 2026-11-28 doorbell prototype after 7 days out of storage (owner's choice): printed cleanly at 240/75 with the plate-v2 retraction 1.2 mm @ 45, 3 mm wipe, 0.8 mm lift (profile "Black PETG Keytek plate v2 (AD5M)"), also at fast prototype speeds (inner walls 250, flow capped 13 mm³/s): smooth glossy 40 mm walls on camera, no stringing seen. Purge line not seen (camera angle), so dryness was not confirmed on the purge. 2026-12-08 doorbell v9.2 body after about 10 days out, not dried (owner's choice): completed 3 h 7 min at 240/75 with the same retraction, on the faster 0.24 doorbell profile (inner walls 170, accel 6000); no cameras, so stringing and surface not yet seen.
- **Red PETG Lite (12):** first used 2026-11-26 for raised letters after an M25 swap at 240 °C: purged cleanly on the purge block; a red string trailed from the nozzle after the purge. Housing 2026-11-26 (same settings as blue): clean walls, no strings on the part; an ooze curl at the nozzle during the purge line after heating. 2026-11-29 letters on keycap plate 2 after the M25 swap: clean letters on all 35 caps; a thin red string hung from the nozzle at the end. 2026-12-02 letters on keycap plate 3: complete per the printer (not seen). About 940 g left (not weighed).
  For the 25-housing plates use exactly the blue (13) settings that printed two perfect plates (README, "PETG settings that printed perfect plates"); same brand and type, file `keyclicker_housings_25_red_petg_v2.gcode`.
- **Blue PETG Lite (13):** first used 2026-11-26 (clicker housing, 21 min, 7.7 g) with the clean Slic3D orange settings (240 °C, bed 75, PA 0.05, fan 30–50 %, retraction 0.8, scarf seam, no brim on a solid floor): clean purge line, flat first layer, no strings on camera.
  Blue (13) as raised keycap letters after an M25 swap (2026-11-26, 240 °C): purged on the block with a thin string draped off it; letters clean on camera.
  Blue (13), 25-housing plate (2026-11-26/27, same settings plus lift 0.8, travel acceleration 4000, 5 × 5 measurement): 8 h 41 min, 190.6 g, all 25 stood, no lifting, no brim needed. 20 had smooth glossy walls; the 5 in the column by the vent panel came out rough-walled (open issue 16), cause not known yet. Light hairs between parts.
  Blue (13), same 25-housing file again (2026-11-27 08:51–17:38): identical result, all 25 stood, 8 h 41 min, 190.7 g; the 'rough column' turned out to be lighting: in hand all 25 look the same. About 610 g left after this plate (not weighed).
  Blue (13), doorbell v9 camera check disc (2026-12-08, Housing plate v2 + 'Blue PETG Slic3D plate v2', 240/75, retraction 1.2 @ 45, 3 mm wipe, lift 0.8, no brim): complete in 14½ min per the printer, not seen (no cameras). Was on the printer after keycap plate 9 (8 Dec).
  Blue (13), same file a third time (2026-11-29 21:17 – 2026-11-30 06:04): same again, all 25 standing and clean on camera up to 04:11, 8 h 41 min, 190.6 g. About 420 g left (not weighed): enough for 2 more housing plates, not 3 (another blue spool needed for the last plates).
  Blue (13), plate 4 (2026-11-30 10:54–19:41): complete per the printer, 8 h 41 min, 190.6 g; no camera. About 230 g left (not weighed): one more 25-housing plate (191 g) only.
  Blue (13), plate 5 (2026-11-30 19:44 – 2026-12-01 03:09): **ran out partway through**; the printer carried on without plastic and did not pause (open issue 21). The "about 230 g left" was an unweighed estimate and was wrong. Spool 13 is **used up**. A new blue spool is needed for the last 50 blue housings.
- **Transparent PETG (10):** only looks clear when printed solid (100% infill, every line the same direction), a little hotter and with low fan; any infill pattern shows through. Straight off the printer it is frosted, like sea glass; a clear gloss coat (for example clear nail polish) makes it glassy. Thinner layers make the grooves smaller. A single thin wall (vase mode) is the clearest it gets.
- **Cardboard spools (1, 2):** can shed a little dust; wipe the rims if any shows.
