# Golf Range Finder

A phone web app that gives you live GPS distances on the course. One file (`index.html`), no build step.

## Use it

1. Open the app's https address in Chrome on your phone and allow location.
2. Tap the satellite map to set the pin. Use **Point** mode to set a layup or carry point.
3. Read the distance to the pin at the top. Switch between m and yd with the button top right.

**No pin on the map?** Walk to the flag, tap **Pin here**, then walk back. The distance updates live.

**How far did I hit it?** Tap **Start shot** at the ball, walk to where it landed, tap **End shot**.

**Next hole:** tap **New hole**.

## Put it on your phone

This repo is set up for GitHub Pages (Settings > Pages > Deploy from branch > `main` / root).
Then open `https://stevenmccasker-web.github.io/golf-range-finder/` in Chrome and choose
**Add to Home screen**.

GPS only works on https pages, so opening the file straight from your phone's storage won't work.

## Notes

- GPS is typically good to 3 to 8 m in the open. The chip at the top shows the current accuracy.
- The satellite map needs mobile data. Distances keep working without it.
- Imagery is from Esri World Imagery.
