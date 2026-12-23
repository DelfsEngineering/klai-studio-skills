# iOS launch images

Use Klai’s `guide_pwaApps` for installation, manifest support and push settings. Check which launch-image mechanism the installed runtime supports. Keep application artwork, URLs and implementation code in the consuming project.

## Configure and verify

1. Choose a full-screen image or a centered logo on a solid background. Use artwork approved for the app. Keep the manifest icons separate.
2. For Klai apps using `BF.pwaSetManifest` in `onAppLoad`, initialize the manifest before any code that depends on it. If the app uses a splash-image library, confirm its documented options and initialization order.
3. For static `apple-touch-startup-image` links, match the target screen dimensions in points, pixel ratio and orientation. Use each target’s scale when generating images. For example, a 390 × 844 point portrait display at 3× uses a 1170 × 2532 pixel image. Verify the corresponding landscape image and media query separately.
4. Test on the target phones and tablets from the home screen. Check orientation, cropping, background and fallback behavior after a fresh install and an update.
