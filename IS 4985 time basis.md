# IS 4985 automation: time basis for sequencing

Source read: IS 4985:2021 (Fourth Revision) + Amendment No. 1 (March 2023), PDFs in ~/Downloads.
Every number below is tagged with where it comes from. Nothing is assumed.

- **IS 4985** = stated in IS 4985:2021 itself (clause given)
- **Inference** = worked out from an IS 4985 clause (reasoning shown)
- **IS 12235-x** = IS 4985 sends the method there; that part is not on this Mac yet
- **Lab / Robot** = not in any IS; must be measured with a stopwatch (manual) or taken from the robot design

## 1. Steps every specimen goes through

None of these times are in IS 4985 or IS 12235. They are **Lab / Robot** for every test.

| Step | What it covers |
|---|---|
| Pick | Take pipe from rack / sample store |
| Travel | Move to the next station (each move is its own entry) |
| Cut / mark | Cut test piece to length; mark lines (impact) |
| Load | Put specimen into the oven / bath / machine |
| Wait for machine | Machine busy with the previous specimen (comes out of the plan, not measured) |
| Unload | Take specimen out |
| Measure / record | Read result, enter into LIMS |
| Waste | Drop used specimen |
| Machine reset | Cool down, oil swap, refill, zero gauges before next specimen |

## 2. Per test: what IS 4985 states

| Test (clause) | Specimen prep stated in IS 4985 | Times stated in IS 4985 | Not in IS 4985, still needed |
|---|---|---|---|
| Visual + dimensions (10.1, 7) | Whole pipes, random selection (D-1.4.2) | None | Method and any conditioning: IS 12235-1. Measuring time per pipe: Lab/Robot |
| Reversion (10.4) | Piece 200 ± 20 mm; socket pipes cut ≥ 100 mm from socket root | None | Temperature hold, cooling, measuring: IS 12235-5 |
| Vicat (10.5) | None stated | None (result ≥ 80 °C) | Specimen size, start temp, load settling, heating rate: IS 12235-2. Time to 1 mm: depends on the pipe's own result, so measured per test |
| Density (10.6) | None stated | None | Conditioning and weighing: IS 12235-14 |
| Sulphated ash (10.7, Annex B) | 2–5 g sample in crucible (B-4.2) | Crucible pre-fired to constant mass, then cooled ≥ 1 h (B-4.1). Calcine 30 min at 850 °C (B-4.5). Cool in desiccator ≥ 1 h (B-4.6). Repeat until constant mass; total furnace time ≤ 3 h (B-4.7). 2 determinations, repeated if they differ > 10 % (B-5) | Burning on burner and acid fuming: "until smoke/fumes cease", no time given: Lab |
| Impact at 0 °C (11.2, Annex C) | Pieces 200 ± 10 mm, ends square (C-5). Lines marked: 3–16 by diameter (Table 10) | Conditioning at 0 ± 1 °C (Table 12): wall ≤ 8.6 mm 15 min liquid / 60 min air; 8.6–14.1 mm 30 / 120; > 14.1 mm 60 / 240. **Blow within 10 s (air) or 20 s (liquid) of removal for wall ≤ 8.6 mm; 20 s / 30 s above** (C-7.2, C-7.3). If missed: back in for ≥ 10 min (C-7.4) | Time per blow and per rotation: Lab/Robot |
| Hydrostatic, acceptance (11.1, Table 6) | Not earlier than 24 h after manufacture | 1 h hold at 27 °C, 4.19 × PN (plumbing pipes: 3.6 MPa, 1 h, 11.1.1). Sockets: 1 h (Table 7) | Filling, conditioning, pressurising: IS 12235-8/1 |
| Type tests (D-2): opacity (10.2), effect on water (10.3), hydrostatic 1000 h at 60 °C (Table 6) | Opacity: thinnest wall sample | 1000 h hydrostatic | IS 12235-3, -4, -10, -8. Scope decision: lab |

## 3. Inferences from IS 4985 (checked against the clause text)

- **Ash takes at least about 3 h of stated time.** Constant mass needs two consecutive weighings (B-4.7), so at least 2 calcine + cool cycles: 30 min + ≥ 1 h + 30 min + ≥ 1 h. Crucible pre-firing (B-4.1) and burning are extra. The two determinations can share one furnace.
- **Impact has a hard travel limit.** Bath-to-blow must be ≤ 10–30 s (C-7.2/C-7.3). So the 0 °C bath must sit at the impact machine, or every blow risks ≥ 10 min reconditioning. This is a layout rule for the robot cell.
- **Impact needs many blows.** At least 25 blows per test (Table 11 note 1), more if 1–3 failures. Lot ≤ 3 000: test done 3 times (Table 16; its note says these are "times the test is carried out"). Example: dn 110 has 6 lines per piece (Table 10), so ≥ 5 pieces for 25 blows.
- **Order is set by Annex D.** Visual + dimensions first (D-1.4) → reversion, Vicat, density, ash (D-1.5 to D-1.8) → impact (D-1.9.1) → hydrostatic (D-1.10.1). Whether the lab follows this strictly or runs tests side by side and judges in order: lab decision.
- **Work per lot varies.** Sample sizes depend on lot size and dn (Tables 13–17); a borderline first sample triggers a second one. Plan normal case and worst case.

## 4. Still needed

1. ~~IS 12235 Parts 1, 2, 3, 5, 8/Sec 1, 14~~ received and used (2026-12-07). Parts 4, 10, 8/Sec 4 only if type tests are in scope.
2. Stopwatch times from the lab for the section 1 steps, for one real sample.
3. Machine capacity (specimens at once) and count of each machine.
4. Target lots per day, usual sizes and lot sizes, shifts, unattended running.
5. Lab decision on Annex D order; whether type tests are included.
6. For any test unticked as "not available in this lab": where it is done instead, and how long its result takes to come back.

## 5. Tests with no facility in the lab

Each test has a "Test facility in this lab" tick box (LIMS Test Time Planner and the robot model's time-basis panel). An unticked test adds no time, uses no machine and asks for no numbers; machines only it uses drop out, and shared ones (cutter, robot) lose its share. It stays on screen, greyed, because IS 4985 Annex D still needs its result before a lot is passed: the lot time shown then excludes getting that result from elsewhere.
