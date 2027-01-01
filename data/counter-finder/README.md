# Counter Finder model data

The WOS Nerds Counter Finder loads these files in the browser. The page and
the WebAssembly scorer are in `website-index/counter-finder/`.

## V12.1.SP general checkpoint 62

Keep the two files in `v12.1-sp-general-62/` together. This release covers
Gen 1–19 and uses the same network for every mode.

| File | Contents | Bytes |
| --- | --- | ---: |
| `catalog.json` | Ordered hero and troop inputs, generation limits and example stat profiles | 51,876 |
| `weights.f32` | 773,591 little-endian float32 parameters | 3,094,364 |

The example stat profiles in `catalog.json` are based on **Potato’s** work
on stat bands.

The catalog order is part of the model. The first 2,292,564 bytes of
`weights.f32` hold the shared and single battle layers. The remaining bytes
hold the follow-up layers for double rallies.

For a new checkpoint, add a new version directory. Confirm both files can
be read from the website origin before updating the URL and integrity
values in the website configuration. Preserve existing directories for
cached pages. No player accounts or battle reports are needed to serve it.
