# Site Grade – Cut/Fill

Mobile web app for checking dirt grades with a rotating laser and a grade rod.
Hosted on GitHub Pages; works offline after the first load.

**Current version: v1.9.1** – Survey point list: 🗑 on each row (tap, then tap "Delete?" within 3 s). Previous (v1.9.0): – Drone ground control in Survey: GCP and CHK codes (30 s average, Fixed warning, auto-labels GCP-1… – a note overrides the label); Export → Drone mapping: WebODM GCP CSV (GCP Label,Northing,Easting,Elevation; EPSG 2240/2239), RealityScan CSV (Name,X,Y,Alt), WGS84 lat/long + ellipsoid height, check-point CSV. Previous (v1.8.3): – Sync fix: writes the server rejects (e.g. before rules were published) are re-sent instead of being marked as sent; Survey does a one-time full re-send of every site on this device. Previous (v1.8.2): – Map follows you: the blue dot stays centred on the plan and the Survey map (pinch-zoom keeps it centred); dragging pauses follow, "Re-center on me" or 15 s idle resumes. Survey SAT layer is now Esri World Imagery (sharp to zoom 19; USGS kept as a second layer). firestore.rules allows matt@mattsshop.com. Previous (v1.8.1): – ▾ on the GPS grade panel shrinks it to a slim bar (fix, CUT/FILL, Record shot); remembered per device. Previous (v1.8.0): – Shot sets (history): every shot is tagged with a set (one per day by default, or "Start new set"); Log tab can show all / current / one set or compare the current set to an older one (change in ground ▲/▼ vs the nearest older shot within 5 ft, on pins, log and CSV); per-set CSV, delete set, bulk delete sets older than 7/30/60/90 days. Previous (v1.7.1): – PDF / CAD / PDF+CAD layer button on the plan (Home 2 and WoodSpring): engineer DXF linework drawn to the plan as `plans/*-cad.png`, set by `cad` in projects.json. Previous (v1.7.0): – Survey / As-built mode (`survey.html` + `survey.js`): create a site with no plan, shoot coded RTK points (5 s average, Fixed guard) on USGS imagery / OpenStreetMap (Leaflet), auto-lines for TC/BC/EP/SW/DITCH/FENCE, benchmark calibration (known or assumed 100.00), measure distance/slope, export Civil 3D PNEZD CSV, DXF, KML, full CSV; syncs to Firestore `sites/{id}/pts` (add the `sites` rule from `firestore.rules`). Previous (v1.6.0): – Cloud sync (Firebase project `site-grade`): sign in with Google in Setup → Cloud sync; shots, target points and GPS control points sync per project across devices (offline-first, localStorage stays the working copy; calibration/laser/settings stay per device). Rules in `firestore.rules`. Previous (v1.5.5): – GPS shots are averaged over 5 s (spread shown + in CSV); red FLOAT/NO RTK badge and a warning before recording a non-Fixed shot. Previous (v1.5.4): – "Home test (yard)" project: Google Earth image + USGS 1 m lidar ground surface (2018), benchmark = lidar at corner 1 pin; – ◉ button on the plan shows/hides the orange spot points

## How it works
1. **Setup** – shoot the benchmark (e.g. slab F.F.E.). App computes laser HI = BM elevation + rod reading.
2. **Plan** – tap where you're standing (or tap an orange target point), enter the plan elevation,
   pick the offset (how far dirt sits below the plan elevation, e.g. 12" under top of curb), and the rod reading.
3. App shows **CUT / FILL / ON GRADE** and drops a color-coded pin on the plan.

Math: target dirt = plan elev − offset; actual dirt = HI − rod; cut(+)/fill(−) = actual − target.

Spot elevations can be typed short (`14.33` → `1014.33`) using the project's elevation prefix.

## Design surface + state plane (v1.5)
- **v1.5.1:** WoodSpring Douglasville has Harper's PROPOSED surface (`surfaces/woodspring-fg.json`), tied to state plane
  using the plan's spot grades (median difference 0.05 ft).
- Home 2 Douglasville has HRC's Civil 3D **FG (finished grade) surface** (`surfaces/home2-fg.json`, from the LandXML)
  and the plan is tied to **NAD83 Georgia West state plane** (`georef` in projects.json).
- **GPS dot works with no control points.** GPS lat/long → state plane → plan. Capturing 1+ control point only removes
  the GPS datum shift (often 2–4 ft); capture one building corner for best results.
- **GPS target = design surface** at the spot you're standing (finished grade). Set a depth for dirt with
  Set target → offset chip → *Use design surface instead*. A typed target overrides it until you switch back.
- **Laser shots:** tapping the plan fills in the finished grade from the surface automatically.

## Projects (v1.4)
- **Home 2 Suites Douglasville** – GP1 grading plan, slab F.F.E. 1015.50.
- **WoodSpring Suites Douglasville** (690 McPherson Rd, HE-2325) – C-2 grading plan, F.F.E. 941.00, elevation prefix 900.
  65 target points pre-loaded from the stamped PDF: 55 curb/pavement spot grades, 7 inlet/structure tops, 3 retaining-wall bottoms.
  Points were read off a scanned PDF – positions are within a few feet; check any that matter against the plan.
- Projects live in `projects.json`; pick one in Setup → Project. Shots, captures and calibration stay on each device.

## GPS elevation (v1.3) – RTK rover
- Rover (LG290P + GNSS Master mock location) feeds position **and elevation** to the tablet.
- Setup → **Calibrate on benchmark** (or the panel's *Calibrate on slab*): pole on the slab F.F.E., 5 s average.
  Offset = benchmark − GPS height, so pole height and ellipsoid/geoid difference cancel. Keep pole height fixed afterward.
- Plan tab (Shoot mode, GPS on): live **Ground** elevation and **CUT/FILL** vs. the target.
- Target = nearest orange target point within 10 ft (automatic) or one you type (*Set target*: plan elevation + offset).
- **Record shot** saves a GPS shot (pin, log, CSV with lat/long and accuracy). Warns when not RTK Fixed.

## GPS on the plan (v1.2)
- Control points (purple crosshairs, **📍 Cal** mode) tie the plan to GPS. Defaults: the 4 building corners.
- Tap a crosshair, stand on that spot, **Capture GPS here** (averages ~20 s). Need 2+, 3–4 is better.
- Move / rename / add / delete control points any time; you can also type lat/long.
- **📍** button: tap once = GPS on + follow, tap again after panning = re-center, tap while following = off.
- "Lock to plan scale" uses the plan's 1"=30' (`planFtPerPx` in projects.json) so only position + rotation come from GPS.
- Phone GPS is typically ±10–15 ft. Feed an RTK receiver into the phone's location (Android mock location) for inch-level.

## Adding a project
1. Export the grading plan sheet as a JPG (~4000 px wide) into `plans/`.
2. Add an entry to `projects.json` (name, plan path, image size, planFtPerPx, benchmark, elevPrefix, control, points).
3. Add the plan path to the `SHELL` list in `sw.js` and bump `CACHE` + `VERSION` in `index.html`.

## Target points
Add them in the app with **+ Point**, then *Setup → Export points*. Paste the exported `points`
array into the project in `projects.json` so every phone gets them.

## Releasing an update
Bump `VERSION` in `index.html` and `CACHE` in `sw.js` together so phones pick up the new build.
