# Screen Pig Pet — assets

This repository is the remote asset source for the `screen_pig_pet` exteraGram plugin.
Plugin URL (settings → Данные и сервис → URL репозитория ассетов):
`https://raw.githubusercontent.com/Mutsuaka2811/svid-assets/main/`

Only assets live here — no plugin source code.

## Layout

- `manifest.json` — catalog and file list (required)
- `acc/*.png`, `accdark/*.png` — accessory sprites (dark variant for the «Опухоль» skin)
- `pix/`, `std/`, `brown/`, `apple/`, `slime/`, `eater/`, `king/`, `suitcase/`, `melon/`, `chubbycheeks/`, `infect/` — skin frames
- `sounds/` — `.ogg` / `.mp3`

## Adding files without a plugin update

1. Add PNG/OGG files at the paths below.
2. Add their relative paths to `files` in `manifest.json`.
3. Bump `revision` (any string that changes) so clients redownload.

Replace an existing file with the same path to reskin existing pigs/sounds.
The plugin keeps its bundled copy as a fallback, so it still works offline.

## Adding a new skin

Append to `skins` (id must be the next free number):

```json
{"id": 8, "name": "Мой скин", "kind": "folder", "folder": "myskin",
 "pixel_only": true, "no_adjust": false, "snout_top": false}
```

Required files: `myskin/body.png`, `myskin/snout.png`,
`myskin/face/open.png`, `myskin/face/half.png`, `myskin/face/closed.png`
(the pixel skins use 48x48 sprites). Add them all to `files`.

Colorable skin without a separate snout (like «Щекастый свин», id 8, folder
`chubbycheeks`): grayscale `body.png` is tinted by the pig's chosen color.

```json
{"id": 8, "name": "Щекастый свин", "kind": "folder", "folder": "chubbycheeks",
 "pixel_only": true, "colorable": true, "no_snout": true, "body_ref": 111}
```

- `colorable: true` — body (and snout, if present) is tinted like the pix pig; face/accessories stay uncolored.
- `no_snout: true` — no `snout.png`: the face files replace the snout entirely.
- `body_ref` — the gray value of the dominant body color (0–255 or 0..1).

Note: plugin 3.17.2 ignores these three keys — the skin still appears (a missing `snout.png`
is simply skipped), but in plain grayscale. Plugin 3.17.3 honors them: the body is tinted
by the pig's chosen color and the palette/HEX rows only show for colorable skins.

The manifest also carries `sizes` (file size per path): clients compare their cached files
against it and re-download only the broken ones — no revision bump needed for that.

## Adding a new accessory

Append to `accessories`:

```json
{"name": "crown", "label": "Корона", "layer": 1, "no_blink": false}
```

Layers: 1 hats, 2 moustache, 3 cheeks, 4 bowtie, 5 masks/glasses, 6 eyes.
Only one accessory per layer is worn. Add `acc/crown.png` and optionally
`accdark/crown.png` to `files` and to the manifest.

## Sounds

```json
"sounds": {"laugh": ["sounds/my_laugh.ogg"], "melon": [], "headphones": "sounds/headphones.mp3"}
```

`laugh` items may be bare names (resolved as `sounds/<name>`) or full paths.
