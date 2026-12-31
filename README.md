<div align="center">

# Flockquarium

This is one of those rotating aquarium lamps from the back of a gift shop, except that the fish are real boids.

**Turn it on at [flock.brezgis.com](https://flock.brezgis.com).**

<img src="screenshots/demo.webp" alt="Bright fish flocking in front of a turning reef in an aquarium lamp" width="100%">

</div>

<table>
<tr>
<td width="50%" align="center" valign="top">

<img src="screenshots/shark.webp" alt="A small shark swimming through the tank while the fish scatter" width="100%">

Hold the mouse button down and your cursor becomes a shark.

</td>
<td width="50%" align="center" valign="top">

<img src="screenshots/lamp-off.webp" alt="The lamp being switched off and on again" width="100%">

Turn the lamp off and the fish become silhouettes.

</td>
</tr>
</table>

The back of the tank is a slowly turning drum with a two-layer reef panorama on it. In front of it, 240 fish
flock by Craig Reynolds' original three rules, which are separation, alignment, and cohesion. Your
cursor is part of the tank. There are no instructions on the page, on purpose, so poke around.

<details>
<summary>Spoilers for the impatient</summary>

- Hold the mouse button down and your cursor becomes a shark.
- The switch, or the `L` key, turns the lamp off. The fish become silhouettes with a bit of eye-shine and get drowsy.
- The space bar stops and starts the drum.

</details>

## How it works

**The drum** is modelled as an oval cylinder (an ellipse in cross-section, with a depth of 0.35 × its half-width)
viewed head-on. The panorama is drawn in 3 px vertical strips, and each strip samples the texture by *arc length*
along the ellipse. The middle scrolls almost flat and the edges compress and darken as the drum curves away, like
the real lamp.

**The fish** live on the same ring, which has a visible front arc and a hidden back arc. Neighbour lookups wrap
around, so a school that swims off the right edge keeps flocking behind the drum and comes back on the left still
a school.

**The flocking** is textbook Reynolds steering. Each rule produces a desired velocity, and the steering force is
`desired − velocity`, capped at a maximum. Boids only see neighbours inside a field of view of about 250°. Each fish
also has a preferred direction (75% right, 25% left), so opposing schools form and pass through each other. The
knobs live in the `P` object near the top of the script.

## Run it

It is a single HTML file with no build step and no dependencies. It needs a server only so that the browser will
load the panorama images.

```sh
git clone https://github.com/brezgis/flockquarium.git
cd flockquarium
python3 -m http.server 8000
# open http://localhost:8000
```

| File | What it is |
|---|---|
| `flockquarium.html` | the lamp (`index.html` and `lamp.html` redirect to it) |
| `panorama-1..3.jpg` | the back layer of the drum, three reef panels stitched into a ring with cross-faded seams |
| `foreground-1..3.webp` | the front layer, transparent kelp and coral that roll 1.6× faster for parallax |

## Credits

- The boids follow Craig Reynolds, [*Flocks, Herds, and Schools* (1986)](https://www.red3d.com/cwr/boids/).
- The reef panels were generated with ChatGPT image generation.
- The lamp was inspired by the plastic aquarium motion lamps you find at the back of a gift shop.

## Licence

The code is [MIT licensed](LICENSE).
