# COG Tiles Viewing

Interactive browser demos for explaining how Cloud Optimized GeoTIFF (COG) requests translate into tile reads, HTTP Range GET payloads, and latency.

## Demos

| Demo | File | What it shows |
| --- | --- | --- |
| BBOX request benchmark | `s3_bbox_benchmark_animation.html` | Compare BBOX request sizes, selected block sizes, fetched tiles, Range GET payloads, and P90 latency. |
| Tile edge alignment | `s3_tile_edge_alignment_animation.html` | Compare the same BBOX at interior, edge, and corner placements to see when it crosses additional COG blocks. |

## Run locally

Open either HTML file in a modern browser. The maps use MapLibre and load their basemap style over the network, so keep an internet connection available.

```sh
open s3_bbox_benchmark_animation.html
open s3_tile_edge_alignment_animation.html
```

Alternatively, serve the folder with any static HTTP server.

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/` and choose a demo file.

## Controls

- Choose a BBOX scenario and a block size (`128`, `256`, or `512 px`).
- Use **Play walkthrough** or **Play alignment** to reveal the request sequence.
- Adjust **Speed** to change the animation pace.
- Select **Focus map** to hide floating cards for an unobstructed map; select **Show panels** or press `Esc` to restore them.

## Notes

- The displayed benchmark values are demo data embedded in each HTML file.
- The pages are standalone HTML documents with no build step or package installation required.
