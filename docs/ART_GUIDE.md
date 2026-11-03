# Bad Burger art guide

Thanks for helping with the art! Bad Burger started as a game jam game, so its art was made fast by different people and never fit together. This guide explains the new look we want, the rules every sprite follows, and exactly what to draw.

![All the current sprites on the 32 pixel grid, 4 times bigger](art/lineup.png)

*The current art, drawn on the game grid and shown 4 times bigger. Almost all of it gets replaced.*

## The idea in one sentence

You are a **burger** running around a kitchen, collecting **burger ingredients**, while **chefs** with tall white hats try to catch you. You freeze them with ice.

## The camera: 75 degrees

The camera is above the kitchen and tilted a little towards you, about 75 degrees. That gives a slightly 3D look:

- You see the **top** of things almost completely.
- You see a **thin strip of the front** of things: about a quarter of their height.
- You do not see their back or sides.

In pixels, for a block one cell big (32 pixels):

```
  +--------------------+
  |                    |
  |   top: 32 x 32     |   <- seen from above, almost square
  |                    |
  +--------------------+
  |  front: 32 x 8     |   <- thin strip, a bit darker
  +--------------------+
        32 x 40 in total
```

Characters are drawn the same way: you see their face and body from the front, plus a little of the top of their head and shoulders.

## Rules for every sprite

1. **Exact sizes.** Every sprite has a canvas size in this guide. Keep it, even if the drawing does not fill it all.
2. **One art pixel is one game pixel.** Draw at the real size. Never scale your art up or down, the game does that.
3. **No blur, no soft edges.** Turn off anti aliasing. Every pixel is either fully there or fully transparent. (The ice is the only thing that may be see through.)
4. **The ground is at the bottom.** Things stand on the bottom edge of their canvas. Feet, table legs and block bottoms all touch the bottom rows. Tall things (chef hats!) reach up, that is fine.
5. **Light comes from the top left.** Top left sides are lighter, bottom right sides darker. Use about three shades per material: light, base and shadow, plus a highlight pixel or two.
6. **Outlines.** Characters and ingredients get a 1 pixel outline in the darkest color of the palette. Blocks and the floor do not need one.
7. **One palette for everything.** Pick one small palette and use only its colors in every sprite. We suggest **Endesga 32** from [lospec.com](https://lospec.com/palette-list/endesga-32). This is what makes everything look like one game.
8. **Side views face left.** Draw every side view looking left. The game flips it to make the right side.
9. **Animations stay put.** All frames of an animation have the same canvas size, and the feet stay on the same spot, so the character does not wobble.
10. **Shadows.** Characters and ingredients get a small flat dark oval under them, on the bottom rows, so they look like they stand on the floor.

Free programs that are good for this: **LibreSprite**, **Piskel** (in the browser) or **Aseprite** if you have it.

## What to draw

### 1. The chefs (the enemies)

Right now the enemies are pink pig monsters copied from another game. They become **chefs**: white jacket, a **tall white chef hat**, maybe a big mustache or a ladle. They should look a little scary but funny.

There are two chefs:

- **Chef**: the normal one, with a **red** scarf or apron.
- **Head chef**: faster and smarter, shows up from level 5. Same body, but a **green** scarf and an even **taller hat**, so players spot him at once.

| Animation | Frames | Canvas | Files |
| --- | --- | --- | --- |
| Walk towards camera | 8 | 32x40 | `chef/walk_down1.png` to `walk_down8.png` |
| Walk away from camera | 8 | 32x40 | `chef/walk_up1.png` to `walk_up8.png` |
| Walk to the left | 8 | 32x40 | `chef/walk_side1.png` to `walk_side8.png` |

Do the same set for the head chef in a `head_chef` folder. The chef should be about **24 pixels wide** and, with the hat, about **36 pixels tall**: a bit taller than the burger.

### 2. The ingredients (the pickups)

Right now you collect fruit, which makes no sense for a burger. They become **burger ingredients**:

| Old | New | File |
| --- | --- | --- |
| Banana | **Cheese slice** | `ingredients/cheese.png` |
| Cherry | **Tomato slice** | `ingredients/tomato.png` |
| Lemon | **Pickle** | `ingredients/pickle.png` |
| Grape | **Lettuce leaf** | `ingredients/lettuce.png` |

Canvas **32x32**, the ingredient itself about **20x20**, in the middle of the canvas with its small shadow under it. They must be smaller than the burger: they are things you pick up, not characters. Make the four very different in color and shape, so players can tell them apart at a glance.

### 3. The burger (the player)

The burger stays the hero, but it needs to match the new style and palette. About **28 pixels wide and 28 tall**, on a **32x40** canvas, standing on the bottom.

| Animation | Frames | Canvas | Files |
| --- | --- | --- | --- |
| Walk towards camera | 8 | 32x40 | `burger/walk_down1.png` ... |
| Walk away | 8 | 32x40 | `burger/walk_up1.png` ... |
| Walk to the left | 8 | 32x40 | `burger/walk_side1.png` ... |
| Stand still, towards camera | 4 | 32x40 | `burger/idle_down1.png` ... |
| Stand still, away | 4 | 32x40 | `burger/idle_up1.png` ... |
| Stand still, to the left | 4 | 32x40 | `burger/idle_side1.png` ... |
| Shoot ice down or up | 8 | 48x48 | `burger/power_down1.png` ... |
| Shoot ice to the left | 8 | 48x48 | `burger/power_side1.png` ... |
| Kick ice | 8 | 48x48 | `burger/kick1.png` ... |
| Caught by a chef | 8 | 48x48 | `burger/caught1.png` ... |
| Winning dance | 6 | 32x40 | `burger/win1.png` ... |

The 48x48 moves are bigger so there is room for effects. Keep the burger itself in the bottom middle, on the same spot as in the walk frames.

### 4. The blocks

All blocks are **32x40**: a 32x32 top and an 8 pixel front, as in the camera picture above. They must be **calmer than the characters**: less contrast, fewer details, so the chefs and the burger stand out.

| Block | What it is | File |
| --- | --- | --- |
| **Ice** | Made by the burger. A clear blue ice cube, a bit see through. | `blocks/ice.png` |
| **Ice breaking** | 5 frames of the cube cracking into pieces, canvas 48x48. | `blocks/ice_break1.png` to `ice_break5.png` |
| **Stove** | The kitchen walls. A cooking stove with burners on top and an oven door in front. Not too bright, it is a wall. | `blocks/stove.png` |
| **Counter** | A kitchen counter or table, wood or metal top, a cupboard front. | `blocks/counter.png` |

### 5. The floor

One tile, **32x32**, seen from above, that repeats perfectly when placed next to itself. Kitchen floor tiles work great, for example 2x2 small tiles per cell. Keep it **dark and quiet**, it is the background.

File: `floor/floor.png`

### 6. Small extras (last)

| Thing | Canvas | File |
| --- | --- | --- |
| Alert mark over a chef that spots you | 16x16 | `ui/alert.png` |
| Clock in the corner, 8 frames ticking | 24x24 | `ui/clock1.png` to `clock8.png` |
| Kitchen table pattern for the menus | 32x32 | `ui/table.png` |
| Game logo "BAD BURGER" | about 300x200 | `ui/logo.png` |

## The order to work in

Show your work after each step, so we can check it together before you go on:

1. **One chef, walking towards the camera** (8 frames). This sets the style for everything.
2. **The four ingredients.**
3. **The burger standing still**, then walking.
4. **The blocks and the floor.**
5. **The rest of the chef and burger animations, and the head chef.**
6. **The extras.**

## Sending your art

Save every sprite as a **PNG with a transparent background**, with exactly the file names above, inside one folder called `new_art`. Send the folder (or a zip), and we put it in the game. If something does not fit a rule here, just ask, rules can change if your idea is better.
