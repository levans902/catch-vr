# Backstop MR ⚾ Catcher Receiving Trainer for Meta Quest 3

Backstop MR is a mixed-reality practice game for baseball and softball catchers. It runs in the **Meta Quest 3 browser** using WebXR passthrough. A virtual pitcher throws real-physics pitches over a virtual home plate on your floor, and you catch them with a controller or your bare hand.

There's nothing to install. The whole game is one `index.html` file, plus a few small icon files.

---

## What it helps catchers train

- **Receiving:** getting your hand to the ball cleanly, pitch after pitch.
- **Reading pitches:** picking up fastballs, sliders, curves, changeups and knuckleballs, and tracking their late break.
- **Game-speed reactions:** real velocities at 60'6" or Little League 46'.
- **Blocking:** picking and smothering balls in the dirt with the blocking drill.
- **Righties and lefties:** getting used to the ball breaking from both sides.

---

## Features

- **Mixed reality (passthrough).** You stay in your real room. Only the pitcher, pitcher's mound, home plate, ball, menu, and optional field lane / batter's eye are drawn.
- **Regulation pitcher's mound & optional ball-tracking lane** with pitching rubber, automatically switching between MLB (10" high, 18' diameter, 24" × 6" rubber) and Little League (6" high, 10' diameter, 18" × 4" rubber) dimensions. Includes a Classic Diamond-style floor lane (home-plate dirt circle with chalk batter's/catcher's boxes & foul stubs connected to the mound) in 4 styles (**Keyhole**, **All Dirt**, **Dark Grass**, **Bullpen Turf**, or **Off**) plus an optional dark-green **Batter's Eye** backdrop behind the mound for sharp ball contrast in mixed reality.
- **Biomechanical pitching delivery & Statcast arm slots.** The pitcher uses a multi-phase delivery with hip–shoulder separation, shoulder layback (max external rotation), contralateral trunk tilt, glove tuck, braced lead leg, and eye-locked head tracking. Choose from **Overhand (~58°)**, **3/4 (~38°)**, **Low 3/4 (~22°)**, **Sidearm (~5°)**, or **Mix** right from the main menu—updating both the pitcher's mechanics and the ball's release point and spin-axis break.
- **Start screen** that explains what the game trains. The in-game menu only appears after you enter mixed reality.
- **Floating glass menu** in the same style as SickMitts VR. You can drag it anywhere and it remembers where you put it. It sits off to your right by default so it never blocks a pitch, and it dims while you catch.
- **Two plate distances:** MLB (60'6") and Little League (46').
- **Six pitcher levels**, each with realistic velocity, release height, extension (how far the pitcher strides toward you) and spin:

  | Level       | Typical fastball (release) |
  |-------------|----------------------------|
  | MLB         | 94 mph                     |
  | College     | 88 mph                     |
  | High School | 80 mph                     |
  | U15         | 72 mph                     |
  | U13         | 63 mph                     |
  | U11         | 52 mph                     |

- **Right-handed, left-handed or mixed pitchers.** Lefties are a true mirror image, with the release point and break reversed.
- **Nine pitch types:** 4-seam fastball, sinker, cutter, slider, sweeper, curveball, changeup, splitter and knuckleball.
- **Real ball flight:** gravity, air drag and spin (Magnus) forces are simulated every millisecond.
- **Catch with a controller or your bare hand** (hand tracking), with a sculpted 3D leather **catcher's mitt** that tracks your palm orientation, scales to your catch size, and pops/squeezes on catches. If you prefer catching with your bare real hand, turning **Catcher mitt** off automatically makes the field lane and Batter's Eye semi-transparent so your real hand remains visible through them.
- **Blocking practice:** pitches in the dirt bounce for real. Catching one after the bounce counts as a "pick".
- **Stats:** caught, picked, missed, catch %, current streak and best streak, plus a session summary with your catch rate for each pitch type.
- **3-2-1 countdown** above the pitcher before you start (optional).
- **Dark and light menu themes**, click sounds, and controller haptics.

---

## Quick start

1. Host the files on any HTTPS site. **GitHub Pages** works well:
   - Create a repository, upload every file from the list below, and commit.
   - Go to **Settings → Pages**, choose your branch and save.
   - Your game will be at `https://<your-username>.github.io/<repo-name>/`.
2. Open that URL in the **Meta Quest browser**.
3. Read the start screen, then tap **ENTER MIXED REALITY** and allow the permission prompts.
4. The menu appears off to your right. Get into your catcher's stance, face the direction you want the pitcher to be, and press **RECENTER**.
5. Press **START**. After the 3-2-1 countdown the pitcher starts his windup.

> WebXR needs HTTPS. Opening the file straight from the headset's storage (`file://`) won't work.

### Files to upload

Keep all of these in the same folder:

| File | What it is |
|---|---|
| `index.html` | The game |
| `manifest.webmanifest` | Web app info (name, colours, icons) |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | App icons |
| `apple-touch-icon.png`, `favicon.png` | Shortcut and tab icons |
| `README.md` | This file (optional) |

---

## Controls

| Action | Controllers | Hand tracking |
|---|---|---|
| Catch the ball | Get the controller (your palm) in front of the pitch | Get your open palm in front of the pitch |
| Press a menu button | Point and pull the trigger | Point and pinch |
| Start / pause | Any face button (A / B / X / Y), or the big START / PAUSE button | Point at START / PAUSE and pinch |
| Move the menu | Point at the panel background, hold the trigger and move | Point at the panel background, pinch and hold, then move |
| Put the menu back in its default spot | **MENU HOME** | **MENU HOME** |
| Next pitch (On demand pace) | Trigger while pointing away from the menu | Pinch while pointing away from the menu |

When you catch a pitch you'll hear a mitt pop and, with controllers, feel a vibration. The pointer ray only appears when you point at the menu, so it doesn't distract you while you're receiving.

**On a computer** you'll only see the start screen. The menu and the game appear once you enter mixed reality on the headset.

---

## Menu

The menu has four pages.

### Main page

- **Status chip:** READY, GET READY, ● LIVE or PAUSED.
- **Big readout:** pitches caught out of pitches thrown. Under it are pills for your streak and best streak, the last pitch's speed and type, and your catch %.
- **RESET · START / PAUSE · RECENTER.** RESET opens the session summary.

| Option | Choices | Notes |
|---|---|---|
| Distance | MLB 60'6", Little League 46' | Measured from the rubber to the back point of the plate |
| Level | MLB, College, High School, U15, U13, U11 (◀ ▶) | Sets velocity, release height, extension, spin and strike zone |
| Pitcher | Right, Left, Mix both | *Mix* picks a hand at random for each pitch |
| Arm slot | Overhand, 3/4, Low 3/4, Sidearm, Mix | Sets the pitcher's biomechanical arm angle, release point and spin-axis tilt |
| Pitches | Opens the **Pitch types** page | Shows which pitches are on |
| Location | Strikes only, Game mix, Blocking drill | *Blocking drill* puts about 60% of pitches in the dirt |
| Pace | Every 5 s, Every 8 s, On demand | |

### Pitch types page

Tap any of the nine pitch cards to turn it on or off. Each card shows the pitch's MLB speed, spin rate and movement. The presets are ALL, FASTBALLS, BREAKING and OFF-SPEED. At least one pitch always stays on.

### Settings page (gear button)

| Setting | Choices | Default |
|---|---|---|
| Mitt hand | Left, Right, Either (only this hand can catch) | Left |
| Catcher mitt | On / Off (3D leather mitt; Off fades lane & Batter's Eye so your real hand shows through) | On |
| Catch size | Small 10 cm, Medium 14 cm, Large 18 cm | Medium |
| Field lane | Keyhole, All Dirt, Dark Grass, Bullpen Turf, Off | Keyhole |
| Batter's eye | On / Off (dark green stadium backdrop behind the mound) | On |
| Strike zone | On / Off (outline at the front of the plate) | Off |
| Catch zone | On / Off (faint sphere showing your catch area) | Off |
| Pitch info | On / Off (speed and break above the pitcher) | On |
| Theme | Dark / Light | Dark |
| Sound | On / Off | On |
| Controller haptics | On / Off | On |
| Menu auto-fade | On / Off (dims the menu while you catch) | On |
| Start countdown | On / Off (3-2-1 above the pitcher) | On |

### Session summary (from RESET)

Shows your total, catch %, best streak, clean catches vs picks vs misses, and a card for each pitch type you saw with its catch rate. **DONE** clears the stats and **KEEP GOING** goes back to the session.

Your settings and the menu's position are saved in the browser and kept for next time.

**Pitch info** puts a banner above the pitcher after every pitch. It shows the result, the pitch type, the release speed, handedness & arm slot, the speed at the plate and how much the pitch broke (for example, `RHP 3/4 · IVB +16", 8" arm-side · 86 at plate`).

---

## The strike zone

The zone depends on the **Level** setting. Each level has its own top and bottom, sized for a typical batter at that age (heights are inches above the floor):

| Level | Bottom | Top | Height |
|---|---|---|---|
| MLB | 19" | 41" | 22" |
| College | 18.5" | 40" | 21.5" |
| High School | 17.5" | 38.5" | 21" |
| U15 | 16.5" | 36" | 19.5" |
| U13 | 15" | 33" | 18" |
| U11 | 13" | 29" | 16" |

- The zone is always as wide as home plate (17"), measured at the front edge of the plate.
- Changing the distance doesn't change the zone.
- It's fixed within a level. There's no batter, so it doesn't change with stance.
- **Strikes only** aims every pitch inside the zone. **Game mix** adds pitches up to about 7" off each edge and a few in the dirt. Breaking balls, changeups, splitters and sinkers are aimed toward the bottom half.
- Turn on **Strike zone** in Settings to see the outline.

---

## How realistic is it?

Each pitch is a physics simulation, not a canned animation:

- **Drag** slows the ball on its way in. A 94 mph MLB fastball crosses the plate at about 86 mph after roughly 0.40 seconds.
- **Spin (Magnus force)** creates the movement. At MLB level, each pitch's spin is tuned so its break matches typical big-league averages (measured the Statcast way):

  | Pitch | Speed vs fastball | Vertical (IVB) | Horizontal |
  |---|---|---|---|
  | 4-Seam Fastball | 100% | +16" | 8" arm-side |
  | Sinker | 98.5% | +8" | 15" arm-side |
  | Cutter | 95% | +8" | 3" glove-side |
  | Slider | 90.5% | +2" | 6" glove-side |
  | Sweeper | 87.5% | +1" | 15" glove-side |
  | Curveball | 84.5% | −10" | 9" glove-side |
  | Changeup | 90.5% | +6" | 14" arm-side |
  | Splitter | 91.5% | +3" | 10" arm-side |
  | Knuckleball | 78% | random flutter | random flutter |

  *IVB (induced vertical break) is how much the spin holds the ball up compared with a pitch thrown with no spin. A negative number means extra drop.*

- **Arm slots:** the table above shows the **3/4 (~38°)** baseline. Selecting **Overhand (~58°)** gives a higher release with more vertical ride/drop; **Low 3/4 (~22°)** and **Sidearm (~5°)** lower and widen the release while tilting the spin axis toward heavier arm-side run and wider glove-side sweep.
- **Youth levels** throw slower with less spin, so their pitches break less.
- **Knuckleballs** get a random, changing flutter force on every pitch. They usually end up about 5" off line and sometimes close to a foot.
- **Variation:** velocity, release point and spin direction change slightly from pitch to pitch, the way a real pitcher's do.
- **Balls in the dirt** bounce with energy loss and a small random kick sideways.

---

## Tips

- **Clear a little floor space.** You only need room around your crouch. The pitcher appears "through" your walls, and that's expected.
- **Recenter any time** the plate isn't where you want it.
- **Start on Large catch size** with *Strikes only*, then move to *Game mix* and smaller catch sizes as you get better.
- **For better ball visibility in bright rooms,** keep **Batter's eye** on and try **Dark Grass** or **Bullpen Turf** under **Settings → Field lane** (or set **Field lane** to **Off** for maximum passthrough).
- **For receiving work,** turn on *Pitch info* and watch how each pitch type moves late.
- **For blocking work,** pick *Blocking drill* and turn on curveballs and splitters.

---

## Changing the app icon on your Quest

The Quest uses the icons from `manifest.webmanifest`. After uploading the icon files:

1. Delete the old Backstop shortcut from your Library. Shortcuts keep the icon they were created with.
2. Open the game in the Quest browser and reload the page (clear the browser cache if the old icon still shows).
3. Open the browser menu and choose **Add this page to your library**.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| The button says mixed reality isn't supported | Use the Quest 3 browser and make sure the page loads over HTTPS. |
| The pitcher is off to the side | Face the way you want him and press **RECENTER**. |
| The plate is floating or sunk into the floor | Redo your Quest boundary / floor height, then restart the game. |
| Ball is hard to track against bright walls or floors | Turn on **Batter's eye** and switch **Field lane** in Settings to **Dark Grass** or **Bullpen Turf** for maximum contrast. |
| Catches feel early, late or missed | Try a larger **Catch size**, check that **Mitt hand** in Settings matches the hand you're catching with, and turn on **Catch zone** to see your catch area. |
| I lost the menu | Press **MENU HOME** if you can see it. If you can't, exit and re-enter mixed reality, then press **RECENTER**. The menu follows the plate. |
| The menu is in the way | Drag it by its background to wherever you like. It remembers the spot. |
| Hands aren't detected | Turn on hand tracking in the Quest settings, and put the controllers down for a few seconds. |
| No sound | Tap a menu button once. Browsers only allow audio after you interact with the page. |
| Old icon still showing | Remove the old shortcut, reload the page, and add it to your Library again. |

---

## Technical notes

- **Single file game:** `index.html`, with no build step.
- **Library:** [Three.js](https://threejs.org/) r160, loaded from the jsDelivr CDN through an import map, so the headset needs internet access.
- **WebXR session:** `immersive-ar`, which requires `local-floor`. `hand-tracking` is optional. The game asks for 90 Hz where the headset supports it.
- **Physics:** midpoint (RK2) integration with 1 ms steps, which also gives frame-accurate catch detection. Catch hits are tested along the path your hand travels between frames, so fast pitches can't skip through your hand.
- **Rendering & procedural graphics:** ACES Filmic tone mapping, 3-point stadium lighting with a mound-scoped 1024×1024 `PCFSoftShadowMap`, a procedural PMREM environment map, a sculpted `LatheGeometry` pitcher rig with set-stance breathing and stride dirt puffs, and procedural canvas textures for fabric, leather, clay, grass, and chalk—all generated at boot with zero external assets.
- **Menu:** drawn on a canvas texture at 1.5× resolution for sharp text. It is only redrawn when something changes, to keep the frame rate up.
- **Coordinate system:** the origin is the back point of home plate. +Z points from the pitcher toward the catcher.

---

## License

Add your preferred license here (for example, MIT).
