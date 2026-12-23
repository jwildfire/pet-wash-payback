# Pet Wash Payback

More silly animals, and now they all chase you with squirt guns, sprinklers and more!

Play: https://jwildfire.github.io/pet-wash-payback/

Kiki's version, with Leo the Lion: https://jwildfire.github.io/pet-wash-payback/kiki/

Made by Jeremy. Leo and the school places in Kiki's version are by Kiki. Part of the [GameOn arcade](https://jwildfire.github.io/gameon/).

## How to play

Nine pets, two rounds each.

**Round 1: Wash!** A muddy pet hops in the tub. Every mud spot needs three things, in order:

1. **Soap** (`1`): scrub the mud into bubbles.
2. **Rinse** (`2`): spray the bubbles off.
3. **Towel** (`3`): rub the wet patch dry.

Get every spot sparkling before the clock runs out. The faster you finish, the more stars. The pet won't hold still: Biscuit the dog does a big shake, Mittens the cat jumps away if you rinse too long, the ten squirrels of the Nutty Gang scurry everywhere, Clover the bunny hops, Pickles the parrot has to be caught first, Truffle the pig rolls in the mud again, Bubbles the hippo sinks under the water and Inky the octopus grabs your tools. The last pet is a surprise.

**Round 2: Payback!** Every animal you've washed so far chases you around the backyard, each with its own way to get you wet. Hide behind the shed, the trampoline, the laundry and the bushes until the timer runs out. The wetter you get, the fewer stars; at 100% you're **SOAKED**.

| Pet | How it gets you wet | Watch for |
|---|---|---|
| Biscuit | the hose (the only one!) | the **!**, then a long spray |
| Mittens | squirt gun | a rustling bush with glowing eyes |
| The Nutty Gang | bucket dump | the bucket's shadow over you |
| Clover | sprinkler | she hops close, then swishes it |
| Pickles | his own rain cloud | little shadows where drops will land |
| Truffle | mud puddle cannonball | he charges at the puddle next to you |
| Bubbles | belly-flop wave | she jumps, then a ring of water rolls out |
| Inky | eight squirt guns | he stops and spins up |
| The surprise pet | water balloons | the shadow shows where it will splash |

**Survival** has no timer. Biscuit starts alone, a new animal joins every few seconds, and the run ends when you're soaked. Beat your best time.

### Controls

| | Touch or mouse | Keyboard |
|---|---|---|
| Wash | drag to scrub, tap a tool to switch, tap the parrot to catch him | arrows or WASD move the brush, hold Space to scrub, `1` `2` `3` pick a tool, Space or Enter catches the parrot |
| Run | drag anywhere | arrows or WASD |

`P` or Esc pauses, `R` restarts the round, `M` turns the sound on and off. Enter or Space starts the game.

## Kiki's version

In the `kiki/` folder, a full game of its own. Leo the Lion is the 10th pet: his muddy mane takes extra soaping, and his silly roar blows the bubbles off a soapy spot, so rinse before he roars. In payback he shakes his mane and two rings of drops fly out. After three rounds in the backyard, the chase moves to a school hallway, a classroom and a playground. This version has no Survival mode, and its wash round is played with touch or a mouse.

## Notes for builders

- Plain HTML and JavaScript. Each version is two files: `index.html` (screens and styles) and `game.js` (everything else). No build step, no libraries, nothing loaded from the internet. Open `index.html` to play.
- All the art is drawn on a canvas in code, and the sounds and music are made with WebAudio.
- Saves are in `localStorage` under `gameon.pet-wash-payback.`. Don't rename these keys: players have progress saved under them.
  - The main game writes `jeremy.v3.best`, `jeremy.v3.reached` and `jeremy.v3.survival`.
  - Kiki's version writes `kiki.v1.best` and `kiki.v1.reached`.
  - Both share the sound setting (`muted`), and both read, but never change, saves from the two older versions of the game (`best`, `reached`, `jeremy.v2.best`, `jeremy.v2.reached`).
- `window.__pwp` is a small test hook: it can freeze the clock, step the game and seed the dice.
- `share.png` in each folder is the picture shown when the link is shared.
