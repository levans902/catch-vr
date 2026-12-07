# Backstop MR ⚾ — Catcher Receiving Trainer for Meta Quest 3

Backstop MR is a mixed-reality practice game for baseball and softball catchers. It runs in the **Meta Quest 3 browser** using WebXR passthrough. A virtual pitcher throws real-physics pitches over a virtual home plate on your floor, and you catch them with a controller or your bare hand.

There's nothing to install. The whole game is one `index.html` file.

---

## Features

- **Mixed reality (passthrough).** You stay in your real room. Only the pitcher, home plate and the ball are drawn.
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
- **Stats:** caught, picked, missed, catch %, current streak and best streak.

---

## Quick start

1. Host `index.html` on any HTTPS site. **GitHub Pages** works well:
   - Create a repository, add `index.html` and commit it.
   - Go to **Settings → Pages**, choose your branch and save.
   - Your game will be at `https://<your-username>.github.io/<repo-name>/`.
2. Open that URL in the **Meta Quest browser**.
3. Tap **ENTER MIXED REALITY** and allow the permission prompts.
4. Get into your catcher's stance, face the direction you want the pitcher to be, and press **Recenter** in the menu.
5. Press **START**.

> WebXR needs HTTPS. Opening the file straight from the headset's storage (`file://`) won't work.

---

## Controls

| Action | Controllers | Hand tracking |
|---|---|---|
| Catch the ball | Get the controller (your palm) in front of the pitch | Get your open palm in front of the pitch |
| Press a menu button | Point and pull the trigger | Point and pinch |
| Open / close the menu | Any face button (A / B / X / Y) | Point at the small **MENU** tile by your right knee and pinch |
| Next pitch (On demand pace) | Trigger | Pinch |

When you catch a pitch you'll hear a mitt pop and, with controllers, feel a vibration.

**Desktop preview** (for checking the page on a computer): click the menu with the mouse. **M** toggles the menu and **Space** throws the next pitch in *On demand* mode. You can't catch on desktop.

---

## Menu options

| Option | Choices | Notes |
|---|---|---|
| Plate distance | MLB 60'6", Little League 46' | Measured from the rubber to the back point of the plate |
| Pitcher level | MLB, College, HS, U15, U13, U11 | Sets velocity, release height, extension and spin |
| Pitcher | Right-handed, Left-handed, Mix both | *Mix* picks a hand at random for each pitch |
| Pitch types | Any combination of the 9 pitches, or ALL | At least one pitch always stays on |
| Location | Strikes only, Game mix, Blocking drill | *Blocking drill* puts about 60% of pitches in the dirt |
| Pace | Every 5 s, Every 8 s, On demand | |
| Mitt hand | Left, Right, Either | Only your chosen hand can catch |
| Catch size | Small, Medium, Large | Size of the catch area around your palm (10 / 14 / 18 cm) |
| Training aids | Strike zone, Catch zone, Pitch info | Strike zone and Catch zone are **off** by default |

Your settings are saved in the browser and kept for next time.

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
| Catches feel early, late or missed | Try a larger **Catch size**, and check that **Mitt hand** matches the hand you're catching with. |
| Hands aren't detected | Turn on hand tracking in the Quest settings, and put the controllers down for a few seconds. |
| No sound | Tap a menu button once. Browsers only allow audio after you interact with the page. |

---

## Technical notes

- **Single file:** `index.html`, with no build step.
- **Library:** [Three.js](https://threejs.org/) r160, loaded from the jsDelivr CDN through an import map, so the headset needs internet access.
- **WebXR session:** `immersive-ar`, which requires `local-floor`. `hand-tracking` is optional. The game asks for 90 Hz where the headset supports it.
- **Physics:** midpoint (RK2) integration with 1 ms steps, which also gives frame-accurate catch detection. Catch hits are tested along the ball's path between frames, so fast pitches can't skip through your hand.
- **Coordinate system:** the origin is the back point of home plate. +Z points from the pitcher toward the catcher.

---

## License

Add your preferred license here (for example, MIT).
