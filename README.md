# Big Clock

A fullscreen Android digital clock. One screen, nothing else: `HH:MM` in a
seven-segment mono font, sized to fill the display, with a blinking colon.

![Big Clock showing 15:13 in light blue on a black screen](docs/images/preview.png)

Screenshot from a Xiaomi M2101K7BNY.

## Features

- **Fullscreen** — immersive mode, system bars hidden, screen stays on,
  landscape locked, content kept inside the display cutout.
- **Edge-to-edge digits** — the font size is picked by binary search so the
  text fills the whole screen at any resolution.
- **Blinking colon** — toggles every 500 ms, aligned to the system second;
  `HH:MM` updates once a minute, also aligned.
- **Color by gesture** — drag horizontally to change the hue, vertically to
  change the lightness. The choice is remembered across launches.

## Build

```
dotnet build -c Release
```

Toolchain: .NET 11 preview with the `android` workload, JDK 21, Android SDK 37.
The project targets `net11.0-android` with a minimum of Android 8.0 (API 26).

## Docs

- `CONTEXT.md` — domain glossary and build facts.
- `docs/adr/` and `docs/decisions/` — architecture and design decisions.
- `docs/spec-hsl-gestures.md` — the color gesture specification.
