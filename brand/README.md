# Quantara brand assets

The mark is **Hash Fingerprint Q**: a Q whose ring is sixteen individual bars — standing in for
irregular hash bytes — with a tail crossing through, plus a small anchor dot. It's tied to a
specific fact, not a generic blockchain motif — every deployment gets a SHA-256
`deployment_hash`, which the `quantara-core` README calls "the one real on-chain artifact in
the MVP."

Each bar starts on the same inner radius (so the ring silhouette always holds) and varies only
in outer length (6–10 units, not the wild swing an earlier draft used), which is what keeps it
reading as a ring instead of a starburst. That earlier draft — same idea, floating ticks with no
shared inner edge — rendered as a starburst-with-a-wand at real size; caught by actually
rasterizing it big, not by eyeballing the source. Worth remembering if this mark gets touched
again: render it before trusting it.

Stroke weight is deliberately slim (3, tail 5.5) rather than chunky — heavier passes (4, 6) read
more like a loading spinner than the "sixteen individual hash bytes" it's meant to evoke. The
shared inner radius still holds the ring together even at this weight. Confirmed by side-by-side
comparison against width 4 and width 6 — width 3 was the clear preference.

Colors: ink `#14161B`, paper/light `#F4F5F7`, accent (sparing use only) `#B5502A`.

## Files

| File | Size | Use |
|---|---|---|
| `mark.svg` | vector | dark mark on transparent, for light backgrounds |
| `mark-light.svg` | vector | light mark on transparent, for dark backgrounds |
| `mark-512.png` | 512×512 | raster mark, ink on transparent |
| `wordmark.svg` / `wordmark-1400.png` | vector / 1400×270 | mark + "quantara" lockup, ink on transparent, for light backgrounds |
| `wordmark-light.svg` / `wordmark-light-1400.png` | vector / 1400×270 | mark + "quantara" lockup, light on dark card, for dark backgrounds |
| `favicon.svg`, `favicon-16.png`, `favicon-32.png`, `favicon-48.png` | 16/32/48 px | browser tab icon — dark rounded tile, light mark, so it holds up in both light and dark browser chrome |
| `app-icon.svg`, `icon-512.png`, `icon-1024.png` | 512/1024 px | app / PWA icon — plain square (the OS applies its own corner mask), dark bg, light mark, generous padding |
| `github-avatar.svg`, `github-avatar-1024.png` | 1024×1024 | GitHub org avatar (github.com/quantarahq → org settings → profile picture) |
| `x-avatar.svg`, `x-avatar-1024.png` | 1024×1024 | X/Twitter profile photo. X crops this to a circle, so the mark is re-centred on its own visual centre and scaled down ~22% from the square-safe version to clear the circular crop |
| `x-header.svg`, `x-header-1500x500.png` | 1500×500 | X/Twitter header banner. Lockup sits left, clear of the bottom-left zone the profile photo overlaps; a large, very faint echo of the mark sits upper-right for texture |

## Note on the favicon at 16–32px

At browser-tab size the sixteen bars stay slightly spiky rather than fusing into a clean ring —
still legible as a tab icon, just not where the "hash fingerprint" idea specifically reads. The
full construction reads correctly from favicon-48 and the app icon on up.

## Regenerating

All of the above is generated from one script (`build-brand.js`, not checked in — it lived in
scratch space) that defines the mark once as raw SVG coordinates and composes every size/context
from that single source via Sharp/librsvg, so every export is guaranteed to be the same mark, not
a hand-redrawn approximation. Ask for it again if these need to be regenerated or a new size added.
