# San Andreas Exterior — fixed map (Astra's build)

Source: `SanAndreas_Exterior.rar` sent 2026-12-02 (32 MB, 49,575 items, 5,326 road decks, 1,753 buildings).
Fixed file: `SanAndreas_Exterior_Fixed.rbxlx` — 56,376 items, 6,801 new parts. Original file untouched.

## What was wrong

Checked every road in the file, not just eyeballed it:

- Roads are 229 separate polylines. Inside each road the segments join perfectly, but at the ends they don't meet the next road.
- Only 17 of 458 road ends actually touched another road. 181 ends missed their junction by 1–20 studs, and 38 more by 20–35 studs with a clear, aligned target.
- The other 218 ends are genuine dead ends (map edge, beach, mountain, airfield) — they had nothing to join to, so a car just drove off the end.
- Buildings: every one of the 1,753 shells already had a fascia, ground-floor glazing, roof plant and mostly a balcony canopy — but zero doors, zero entrance steps, zero upper-floor windows. The shell also sinks 2.6–6.9 studs into the ground as a foundation, so the ground floor is at the bottom of the glazing, not at the shell base.

## What was added

Roads (206 connectors + 218 pads):
- 206 `Connector road` segments, same width / colour / material as the road they leave, with a centre `Connector divider` on each. 17 join two road ends together, 189 join a road end into the side of another road (T-junction), overlapping 3 studs back into the old road and 10 studs past the other road's centreline so there is no gap left.
- 218 `Turnaround pad` squares at the dead ends, so they read as cul-de-sacs instead of a drop-off.
- Longest connector is 47.6 studs, shortest 10.6. Steepest joins (e.g. East/West Galileo Ave, ~5 studs of height) are ramps, not flat plates.

Buildings (6,377 parts):
- `Door` — 1,753, one per building, on the street-facing side (the side facing the nearest road), bottom sitting exactly on the ground-floor level (bottom of its glazing).
- `Entrance steps` — 1,826 (1,753 + 73 towers), a concrete step slab in front of each door.
- `Door canopy` — 1,826, a small awning over each door.
- `Upper glazing` — 693, a glass strip on the upper floor, but only where the building is actually tall enough for a window above the ground-floor glazing (that glazing is 3.1–5.3 studs tall, so short buildings get none — correct, they are one storey).
- `Tower entrance` — 73, doors for the downtown towers (podium front, facing the nearest road), plus their steps and canopies.

## Verified in the file (re-parsed after the edit)

- XML well-formed, 56,376 items, all referents unique (R1–R56376, no duplicates).
- Doors: 0 of 1,753 misplaced (bottom = glazing bottom on every building).
- Upper glazing: 0 of 693 overlapping the ground-floor glazing.
- Connectors: every one overlaps the road deck it leaves (centreline offset ≤ ~3 studs, inside the 11.2/18.9-wide deck).
- All 458 original road ends are now either joined by a connector (206 connectors cover 223 ends), already touching (17), or capped with a turnaround pad (218).

## How to use

1. Unzip, open `SanAndreas_Exterior_Fixed.rbxlx` in Roblox Studio (File → Open). It opens as a normal place — no scripts to paste, the fixes are already in the map.
2. Press Play and drive these three test routes first:
   - Eclipse Blvd ↔ Vinewood Blvd (was an 8-stud gap, now joined)
   - Grapeseed Main St ↔ Seaview Rd (was a 6-stud gap at the north end)
   - Vespucci Blvd ↔ Conquistador St (was a 19-stud gap)
3. Walk up to any house in Los Santos / Sandy Shores / Grapeseed and check the door, steps, canopy and upper windows on the street side.
4. If a connector looks wrong anywhere (a ramp too steep, a pad floating over water), tell me the road name and I will fix just that spot — the connectors are all named `Connector road` under their road's model, so they are easy to find in Explorer.

## Not done (honest limits)

- I can't run Roblox Studio here, so this was verified by measuring the file, not by a playtest. Drive the three routes above and tell me if any junction still bumps or drops.
- No interiors, no police / traffic / missions — that is still Stage 2/3 from the earlier GTA 5 plan. This fix is only the exterior map Astra built: roads joined, buildings detailed.
- 260-ish dead ends got pads rather than new roads — I did not invent streets where Astra never drew one.

## Graphics pass (v2, 2026-12-03)

Same file, same name — this is now the high-render version (59,473 items, +3,049 on top of v1).

Lighting (kept Astra's 15:40 afternoon, just renders it properly):
- Technology set to Future (was unset/Voxel), so shadows, reflections and glass actually render.
- Bloom (0.35), SunRays (0.12) and a light ColorCorrection (+contrast/saturation, warm tint) added under Lighting, plus a Sky with stars/moon/sun.
- Atmosphere thinned out: Density 0.18 → 0.12, Haze 0.9 → 0.55, Glare 0.25 — distant mountains and the skyline are clearer now.
- ShadowSoftness 0.2, Exposure +0.15, EnvironmentSpecular 1.25 so glass and water shine more. No DepthOfField on purpose — it would blur the view while driving.

Details (3,045 new parts, no actual PointLights — Neon + Bloom does the glow, so it stays fast):
- Door frame (1,753) and Window frame (693): a dark frame behind every door and upper window, so entrances and windows actually read instead of floating on a flat wall.
- Roof antenna + red Neon beacon (73 each) on top of every downtown tower — the skyline reads from across the map.
- Street lamps (135 junctions around Legion Square / central Los Santos): pole, arm and a warm Neon head. No PointLight, so no lag.
- Street signs (24, nearest junctions to the Legion Square spawn): green GTA-style boards showing both crossing road names, e.g. "Lindsay Circus / Calais Ave". Text copied from the Vinewood sign's own font setup.

Verified by re-parsing: 59,473 items, all referents unique, Lighting Technology=3, all 4 effects + Sky present, frames sit 0.09 studs behind their doors/windows, signs carry real road names.

Studio tip: in Studio go to File → Studio Settings → Rendering → Quality Level 21 (or Auto) to actually see Future lighting at full quality. In the Roblox app, set Graphics Quality to max / Automatic.
