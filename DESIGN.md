# Design: Leonardo Leme · Links

World inherited from the Twol landing (black and white, Formula 1). This surface renders it as a driver's steering wheel.

## Color
- `--bg #0A0A0B` page ground
- `--body #141416` / wheel gradient `#19191C → #111113` wheel face
- `--edge #3A3A3E` machined edges, button rims, inactive borders
- `--line #26262A` grip borders, unlit shift lights
- `--ink #F2F2F0` text, LCD frame, action button, lit shift lights
- `--mute #9C9CA0`, `--dim #8E8E93` secondary text
- LCD ground `#050506`. No other hue.

## Type
- Display: Michroma (embedded), uppercase. Name 21–27px, LCD headline 16–19px, rotary and action labels 11px.
- Body: Inter 400 (embedded), 16px; button labels 14px; meta 13px.

## Components
- Wheel: clip-path octagon (9% corners, 64% shoulder, 10% bottom taper), 1px edge, knurled grips (repeating stripes are the grip material, intentional).
- Rotary: two text tabs around a knob that rotates ±40°; ARIA tablist; arrow keys switch.
- Shift lights: 12 dots; rev up left to right on load and on every mode change, blink, stay lit.
- LCD: both panels share one grid cell so the wheel never changes height; the inactive one is `visibility:hidden`.
- Push buttons: 40px round, radial graphite, 1px rim; pressed state nudges down.

## Motion
One signature moment (shift lights + knob turn + LCD boot flash). Ease `cubic-bezier(.16,1,.3,1)`. Reduced motion: lights lit at once, no transitions.
