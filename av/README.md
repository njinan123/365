# `av/` — profile icons

148 images, each a 192×192 WebP with a transparent background, so the solid
colour behind them in the app shows through. Named by the first 10 characters of
the source file's name; the app stores only that key in
`runners/<uid>/av` and builds the path itself.

## Where they came from

`github.com/vishans/Nintendo-Switch-Profile-Icons-Avatars` — a scrape of the
Nintendo Switch system's built-in profile icons. Downloaded once on 2026-12-03,
resized from 256×256 PNG to 192×192 WebP (`cwebp -q 82 -alpha_q 90`) to keep the
repo small: 12.3 MB of PNG became 1.5 MB of WebP.

## Licensing — read this before publishing

These are **Nintendo's characters and artwork**, and the source repo carries **no
license**. Nothing here is licensed for redistribution. Putting them in a public
GitHub repo is a copyright exposure — low risk in practice for a private
friends' tracker, but it is not a cleared asset pack.

If that matters, the options are: keep the repo private, swap the set for
something licensed (or emoji), or leave the icon picker out of the public deploy.

## Regenerating

```bash
# from a checkout of the source repo
for f in avatars/*.png; do
  cwebp -quiet -q 82 -alpha_q 90 -resize 192 192 -metadata none "$f" -o "av/$(basename "$f" | cut -c1-10).webp"
done
```

Then update the `AV_ALL` array in `index.html` to the new key list — it is the
only place the set is enumerated.
