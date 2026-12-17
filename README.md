# UO Coordinate Converter

A small, dependency-free web tool that converts Ultima Online Britannia coordinates between tile (X.Y) and sextant (latitude / longitude) formats.

- **Tile → Sextant:** enter X and Y, get latitude and longitude.
- **Sextant → Tile:** enter degrees, minutes and direction, or paste text like `44o 38'N 122o 0'W`.

## Use it

Open `index.html` in any browser. No build step or install needed.

## How it works

Uses the formulas from [The Geography of UO](https://uo.stratics.com/uoam/geo.shtml) by Belxan (author of UO Auto-Map):

```
d = (t - C) * 360 / N        tile -> degrees
t = d * N / 360 + C          degrees -> tile
```

| | Latitude (Y) | Longitude (X) |
|---|---|---|
| Center (C) | 1624 | 1323 |
| Map size (N) | 4096 | 5120 |

Results are wrapped to ±180° (negative latitude is north, negative longitude is west), and tiles are wrapped into the map.

## Accuracy

The source article describes these as simplified algorithms that land within about a minute or a tile of the in-game sextant. Exact rounding isn't published, so occasional off-by-one results are expected.

## Scope

Britannia only. The Lost Lands and Ilshenar are not supported. Sextants don't work underground, so dungeon locations are best kept as tile coordinates.

## License

MIT. See `LICENSE`.
