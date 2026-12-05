# iOS splash images

Use this when a FileMaker-backed Klai app is being shipped to the iOS home screen. Read `guide_pwaApps` first for install and push. This file covers the launch image only. Add it in the site named action `onAppLoad`, after `BF.pwaSetManifest`.

## Behavior

The splash library is the handwritten function pasted inline as the second `onAppLoad` function. Leave the Google CDN script out. The full source stays in the app. This file does not contain it.

Call `pwacompat.init()` with no arguments. The first `onAppLoad` function puts the settings on `manifest.pwacompat` and passes that manifest to `BF.pwaSetManifest`. `init()` reads them from the manifest link. Missing overrides are treated as `{}`, so the no-argument call does not throw.

Settings:

- `splashSourceUrl` — full-screen source image, not a small icon.
- `backgroundColor` — fill behind the image.
- `mode` — `cover` scales the image to cover the screen. `logo` centers it at `logoScale` of the device width.
- `logoScale` — fraction from 0 to 1, used in `logo` mode. `0.7` is the usual value.
- `forceBoth` — when true, also write the landscape copy of each size.

The library draws splash images only. Icons stay in the manifest `icons` array. It does not draw the app title.

## Media queries

Each `apple-touch-startup-image` link has to match one device. The `media` value includes the point width, the point height, that row's pixel ratio, and the orientation:

`(device-width: 402px) and (device-height: 874px) and (-webkit-device-pixel-ratio: 3) and (orientation: portrait)`

Landscape swaps the point width and height. The pixel ratio stays on the row. Phones are @3x. iPads are @2x. Use the row's scale for that image. Do not reuse the open device's `devicePixelRatio` for every row.

## Device table

Portrait points. `forceBoth` adds the landscape copy of each row.

| Device class | Points (portrait) | Scale |
| --- | --- | --- |
| Phone | 440 × 956 | 3 |
| Phone | 430 × 932 | 3 |
| Phone | 420 × 912 | 3 |
| Phone | 402 × 874 | 3 |
| Phone | 393 × 852 | 3 |
| Phone | 390 × 844 | 3 |
| iPad | 1032 × 1376 | 2 |
| iPad | 1024 × 1366 | 2 |
| iPad | 834 × 1210 | 2 |
| iPad | 820 × 1180 | 2 |
| iPad | 744 × 1133 | 2 |

A screen that is not in the table gets one extra portrait and landscape pair. That pair uses the open screen's own pixel ratio.

## Paste-ready settings

Put this object on the manifest in the first `onAppLoad` function, then call `BF.pwaSetManifest(manifest)`. The second function ends with `pwacompat.init()`. Paste the library source itself into that second function in the app.

```javascript
pwacompat: {
    splashSourceUrl: "https://example.com/full-splash.png",
    backgroundColor: "#1E0C3C",
    mode: "cover",
    logoScale: 0.7,
    forceBoth: true
}
```

```javascript
pwacompat.init()
```

## Revision

This supersedes the older paste in the Klai forum thread [Changing PWA App Name and Splash Screen](https://forum.klai.studio/t/changing-pwa-app-name-and-splash-screen/1087). That paste is from before 2026-12-05. The current library uses the full media query, the per-row scale, and a no-argument `init()`.
