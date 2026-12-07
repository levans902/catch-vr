# Backstop MR ⚾ — Catcher Receiving Trainer for Meta Quest 3

Backstop MR is a mixed-reality practice game for baseball and softball catchers. It runs in the **Meta Quest 3 browser** using WebXR passthrough. A virtual pitcher throws real-physics pitches over a virtual home plate on your floor, and you catch them with a controller or your bare hand.

There's nothing to install. The whole game is one `index.html` file.

---

## Features

- **Mixed reality (passthrough).** You stay in your real room. Only the pitcher, home plate and the ball are drawn, plus the menu.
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
- **Catch with a controller or your bare hand** (hand tracking).
- **Blocking practice:** pitches in the dirt bounce for real. Catching one after the bounce counts as a "pick".
- **Stats:** caught, picked, missed, catch %, current streak and best streak, plus a session summary with your catch rate for each pitch type.
- **3-2-1 countdown** above the pitcher before you start (optional).

---

## Quick start

1. Host `index.html` on any HTTPS site. **GitHub Pages** works well:
   - Create a repository, add `index.html` and commit it.
   - Go to **Settings → Pages**, choose your branch and save.
   - Your game will be at `https://<your-username>.github.io/<repo-name>/`.
2. Open that URL in the **Meta Quest browser**.
3. Tap **ENTER MIXED REALITY** and allow the permission prompts.
4. The menu appears off to your right. Get into your catcher's stance, face the direction you want the pitcher to be, and press **RECENTER**.
5. Press **START**. After the 3-2-1 countdown the pitcher starts his windup.

> WebXR needs HTTPS. Opening the file straight from the headset's storage (`file://`) won't work.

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

**Desktop preview** (for checking the page on a computer): click the menu with the mouse. **Space** starts or pauses, and **N** throws the next pitch in *On demand* mode. You can't catch on desktop.

---

## Menu

The menu has four pages.

**Main page**

- **Status chip:** READY, GET READY, ● LIVE or PAUSED.
- **Big readout:** pitches caught out of pitches thrown. Under it are pills for your streak and best streak, the last pitch's speed and type, and your catch %.
- **RESET · START / PAUSE · RECENTER.** RESET opens the session summary.
- **Pitch options:**

| Option | Choices | Notes |
|---|---|---|
| Distance | MLB 60'6", Little League 46' | Measured from the rubber to the back point of the plate |
| Level | MLB, College, High School, U15, U13, U11 (◀ ▶) | Sets velocity, release height, extension and spin |
| Pitcher | Right, Left, Mix both | *Mix* picks a hand at random for each pitch |
| Pitches | Opens the **Pitch types** page | Shows which pitches are on |
| Location | Strikes only, Game mix, Blocking drill | *Blocking drill* puts about 60% of pitches in the dirt |
| Pace | Every 5 s, Every 8 s, On demand | |

**Pitch types page:** tap any of the nine pitch cards to turn it on or off. Each card shows the pitch's MLB speed, spin rate and movement. The presets are ALL, FASTBALLS, BREAKING and OFF-SPEED. At least one pitch always stays on.

**Settings page** (gear button):

| Setting | Choices | Default |
|---|---|---|
| Mitt hand | Left, Right, Either (only this hand can catch) | Left |
| Catch size | Small 10 cm, Medium 14 cm, Large 18 cm | Medium |
| Strike zone | On / Off (outline at the front of the plate) | Off |
| Catch zone | On / Off (faint sphere showing your catch area) | Off |
| Pitch info | On / Off (speed and break above the pitcher) | On |
| Theme | Dark / Light | Dark |
| Sound | On / Off | On |
| Controller haptics | On / Off | On |
| Menu auto-fade | On / Off (dims the menu while you catch) | On |
| Start countdown | On / Off (3-2-1 above the pitcher) | On |

**Session summary** (from RESET) shows your total, catch %, best streak, clean catches vs picks vs misses, and a card for each pitch type you saw with its catch rate. **DONE** clears the stats and **KEEP GOING** goes back to the session.

Your settings and the menu's position are saved in the browser and kept for next time.

**Pitch info** puts a banner above the pitcher after every pitch. It shows the result, the pitch type, the release speed, the speed at the plate and how much the pitch broke (for example, `IVB +16", 8" arm-side`).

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

- **Youth levels** throw slower with less spin, so their pitches break less.
- **Knuckleballs** get a random, changing flutter force on every pitch. They usually end up about 5" off line and sometimes close to a foot.
- **Variation:** velocity, release point and spin direction change slightly from pitch to pitch, the way a real pitcher's do.
- **Balls in the dirt** bounce with energy loss and a small random kick sideways.

---

## Tips

- **Clear a little floor space.** You only need room around your crouch. The pitcher appears "through" your walls, and that's expected.
- **Recenter any time** the plate isn't where you want it.
- **Start on Large catch size** with *Strikes only*, then move to *Game mix* and smaller catch sizes as you get better.
- **For receiving work,** turn on *Pitch info* and watch how each pitch type moves late.
- **For blocking work,** pick *Blocking drill* and turn on curveballs and splitters.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| The button says mixed reality isn't supported | Use the Quest 3 browser and make sure the page loads over HTTPS. |
| The pitcher is off to the side | Face the way you want him and press **Recenter**. |
| The plate is floating or sunk into the floor | Redo your Quest boundary / floor height, then restart the game. |
| Catches feel early, late or missed | Try a larger **Catch size**, check that **Mitt hand** in Settings matches the hand you're catching with, and turn on **Catch zone** to see your catch area. |
| I lost the menu | Press **MENU HOME** if you can see it. If you can't, exit and re-enter mixed reality, then press **RECENTER**. The menu follows the plate. |
| The menu is in the way | Drag it by its background to wherever you like. It remembers the spot. |
| Hands aren't detected | Turn on hand tracking in the Quest settings, and put the controllers down for a few seconds. |
| No sound | Tap a menu button once. Browsers only allow audio after you interact with the page. |

---

## Technical notes

- **Single file:** `index.html`, with no build step.
- **Library:** [Three.js](https://threejs.org/) r160, loaded from the jsDelivr CDN through an import map, so the headset needs internet access.
- **WebXR session:** `immersive-ar`, which requires `local-floor`. `hand-tracking` is optional. The game asks for 90 Hz where the headset supports it.
- **Physics:** midpoint (RK2) integration with 1 ms steps, which also gives frame-accurate catch detection. Catch hits are tested along the ball's path between frames, so fast pitches can't skip through your hand.
- **Menu:** drawn on a canvas texture at 1.5× resolution for sharp text. It is only redrawn when something changes, to keep the frame rate up.
- **Coordinate system:** the origin is the back point of home plate. +Z points from the pitcher toward the catcher.

---

## License

Add your preferred license here (for example, MIT).
