# RGB Bouncing Rings

A pure CSS animation that renders 21 concentric rings bouncing in 3D space while cycling through the full RGB color spectrum.

## Preview

21 rings of increasing size are centered on a black background. Each ring bounces upward and back in a smooth loop, with each ring offset slightly in time so the motion ripples outward. A `hue-rotate` filter cycles through 360° during each bounce, producing a vivid RGB color shift.

## Features

- **Pure HTML & CSS** — no JavaScript required
- **3D perspective** — rings are tilted with `rotateX(70deg)` for a depth effect
- **Staggered animation** — each ring has a unique negative delay so the bounce propagates as a wave
- **RGB color cycling** — `hue-rotate(0deg → 360deg)` animates the border color through the full spectrum
- **Responsive sizing** — ring diameters are expressed in `vmin` units, so the animation scales with the viewport

## Project Structure

```
RGB-Bouncing-Rings/
├── index.html   # Markup — 21 .circle divs inside a .container
└── style.css    # All styling and keyframe animation
```

## How It Works

### HTML

`index.html` contains a single `.container` div with 21 child `.circle` divs. Each circle receives a CSS custom property `--i` (0–20) via an inline style:

```html
<div class="circle" style="--i:0"></div>
<div class="circle" style="--i:1"></div>
<!-- … up to --i:20 -->
```

### CSS

**Ring sizing** — `--i` drives the diameter of each ring:

```css
width: calc(var(--i) * 2.5vmin);
```

**3D tilt** — rings are rotated on the X-axis to simulate depth:

```css
transform: rotateX(70deg) translateZ(50px);
```

**Staggered bounce** — each ring starts its animation slightly earlier using a negative delay:

```css
animation: animate 3s ease-in-out calc(var(--i) * -0.10s) infinite;
```

**Keyframe animation** — rings travel upward and back while hue-rotating:

```css
@keyframes animate {
  0%, 100% {
    transform: rotateX(70deg) translateZ(50px) translateY(0);
    filter: hue-rotate(0);
  }
  50% {
    transform: rotateX(70deg) translateZ(50px) translateY(-50vmin);
    filter: hue-rotate(360deg);
  }
}
```

## Usage

No build step or dependencies are needed. Simply open `index.html` in any modern web browser:

```bash
# Clone the repository
git clone https://github.com/VaibhavSoni24/RGB-Bouncing-Rings.git

# Open the file
cd RGB-Bouncing-Rings
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

## Customization

| What to change | Where | Example |
|---|---|---|
| Number of rings | Add/remove `.circle` divs in `index.html` | Add `<div class="circle" style="--i:21"></div>` |
| Ring spacing | `calc(var(--i) * 2.5vmin)` in `style.css` | Change `2.5` to `3` for wider spacing |
| Animation speed | `3s` in the `animation` shorthand | Change to `2s` for a faster bounce |
| Bounce height | `translateY(-50vmin)` in the `50%` keyframe | Change to `-70vmin` for a taller bounce |
| Base color | `rgb(0,255,13)` on the `border` property | Change to any RGB color |

## Browser Support

Works in all modern browsers that support CSS custom properties, `aspect-ratio`, and `filter: hue-rotate`.
