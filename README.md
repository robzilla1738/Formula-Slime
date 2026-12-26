# Formula Slime

**Slime Grand Prix**: a single-seater racing game in five cities, written
entirely in [Slime](https://github.com/robzilla1738/slime). Seen from above,
the circuits spell **S L I M E**: Singapore at night, London, Istanbul at
sunset, Monaco at noon and Edinburgh in autumn.

[![Istanbul at sunset](media/istanbul.jpg)](media/formula-slime.mp4)

*Click the picture for the 15-second film.*

About 14,100 lines of Slime in 31 packages. No pictures, no 3D models, no sound
files and no font files: the game builds its cities, cars, letters, textures,
engine notes and music from code. It ships as one HTML file of 0.9 MB
(about 300 kB to download, compressed).

## Play

**[formula-slime.vercel.app](https://formula-slime.vercel.app)**

It needs a browser with WebGPU: Chrome, Edge, Safari 26, Firefox 141 and newer.
You can also download [`play/index.html`](play/index.html) and open it from the
disk, without a server.

| | Keyboard | Gamepad |
|---|---|---|
| Steer, throttle, brake | arrows or WASD | left stick, triggers |
| Boost within a second of a rival | Space | A |
| Open the wings on a straight | Shift | X |
| Gears, with automatic gears off | E, Q | bumpers |
| Camera, look back | C, B | Y, press the right stick |
| Hide the display | H | |
| Back to the track | R | |
| Driving line, pause, fullscreen | L, Escape, F | Start |

On a phone or tablet the car keeps its foot down by itself:

- **Steer** by sliding the left thumb. It works from wherever the thumb comes
  down, and keeps working if the thumb strays over anything else.
- **Brake** and **boost** are under the right thumb. A touch beside a pedal
  counts for the nearest one. At a standstill, holding the brake backs up.
- The button at the top pauses. Time picks up speed gently afterwards.
- Settings can put the gas on a pedal of its own and swap the thumbs.

Settings has three levels of help. **Full**: the car follows the road and you
decide where on it and how fast. **Some**: you steer, and the car stops you from
asking more than the tyres can give. **Off**: just you and the car. A car that
is stuck, and still trying, is put back on the track.

| | |
|---|---|
| ![London in the rain](media/london.jpg) | ![Monaco](media/monaco.jpg) |
| ![Singapore at night](media/singapore.jpg) | ![Edinburgh](media/edinburgh.jpg) |

## Build it yourself

The game uses Slime's *stage* target for the browser, which for now lives on a
branch of the Slime repository:

```bash
git clone --branch claude/eloquent-ride-aw74md https://github.com/robzilla1738/slime
(cd slime && cargo build --locked -p slime-cli --release)

git clone https://github.com/robzilla1738/Formula-Slime
cd Formula-Slime/packages
../../slime/target/release/slime build game --lib --target web --release --bundle-html --out ../dist
```

Then open `dist/slime_gp.html`.

## What is in it

- **Physics** at 480 steps a second (`phys`): four tyres with combined slip,
  load sensitivity, temperature and wear; wings, ground effect and dirty air;
  springs, roll bars and weight transfer; an engine with eight gears, a
  battery, fuel burn and brakes that heat up. Flat out it passes 300 km/h and
  brakes at close to 5 g.
- **Nineteen rivals** (`pilot`, `race`) drive that same car with the same
  pedals. They follow a racing line solved for each circuit, look for gaps,
  defend, make mistakes and use their boost.
- **Renderer** (`render`, `surf`, `air`, `optics`, `ink`): physically based
  materials, reversed depth, cascaded shadows, image-based light from a sky
  that is computed, not painted, volumetric clouds, screen-space reflections
  and occlusion, clustered lamps, motion blur, bloom, film response, temporal
  anti-aliasing, spray, sparks, smoke, skid marks and rain. The shaders are
  Slime functions, checked together with the code that calls them.
- **Cities** (`track`, `land`, `town`, `marks`, `trackside`, `yard`): streets,
  water and hills around each letter, with landmarks modelled in code.
- **Sound** (`synth`, `ear`): engines, tyres, wind, rain, crowd and music are
  synthesised sample by sample in an audio worklet running the same module. No
  two bangs of an engine are alike, the turbo sighs when you lift, and walls,
  streets and bridges send the sound back.
- **Modes**: a race, a season of five, and time trials against your own ghost.

## How it is put together

`packages/game` exports the functions of the stage interface: how much memory it
needs, one frame, one block of sound, load and save. A browser can only start
WebAssembly from JavaScript, so a small loader comes with the Slime toolchain
and is built into the page. It knows nothing about racing: it hands over input
and plays back a list of drawing commands that `wire` and `render` write into a
buffer. After the start nothing is allocated: the frame functions are
`@no_alloc`, and the compiler checks it.

## Tests

```bash
cd packages
for p in math wire mesh font track phys pilot race synth hud menu; do
  ../../slime/target/release/slime test $p --backend jit
done
```

They check among other things that the outlines read S, L, I, M, E, that a
driver laps every circuit without touching a wall, that two keys are enough to
do the same with steering help, that braking and
acceleration stay within what such cars do, that cars that touch keep their
momentum and come apart, that a thumb on the glass is never lost and no touch
falls between two pedals, that twenty drivers finish a race,
and that no combination of sounds overloads the speaker.

## Licence

MIT, see [LICENSE](LICENSE). This is a fan project: it is not affiliated with or
endorsed by Formula 1, any team or any city. Teams, sponsors and drivers are
made up.
