# Denver apartment livability score

How easily can people who live in Denver's apartments walk to everyday places? This project scores 3,829 apartment buildings in 1,961 complexes from 0 to 100, using OpenStreetMap data.

The median complex scores 72. The highest scores are around Union Station, and the lowest are far from both groceries and rail. The score covers walking access only: it says nothing about rent, safety, noise or building quality.

**[Open the interactive map](https://andypicke.github.io/livability_score/)** (about 11 MB, so it may take a few seconds to load)

For the full results, method and checks, see the two-page [report](livability_report.pdf).

## How the score works

Each complex gets 0 to 100 points on five factors, combined as a weighted average:

| Factor | Weight | Scores 0 | Scores 100 |
| --- | --- | --- | --- |
| Walk to the nearest grocery | 30% | 30 min or more | 5 min or less |
| Walk to the nearest RTD rail station | 25% | 30 min or more | 5 min or less |
| Restaurants within a 10-minute walk | 20% | None | 20 or more |
| Walk to the nearest park | 15% | 30 min or more | 5 min or less |
| Walk to the nearest bus stop | 10% | 30 min or more | 5 min or less |

Walks follow streets and paths, at about 3 mph. The weights and limits are judgment calls, and you can change them at the top of the notebook.

## Run it

You need [conda](https://docs.conda.io/). From the project folder:

```sh
conda env create -f environment.yml
conda activate livability
jupyter lab livability.ipynb
```

The first run downloads map data and builds the walking network, which takes several minutes and about 360 MB of disk space. Both are saved in `cache/`, so later runs are faster. To get fresh map data, delete `cache/`.

OpenStreetMap changes over time, so a fresh run may not match the report exactly. The report uses data downloaded on December 23 and 27, 2026.

## Files

| File | Contents |
| --- | --- |
| `livability.ipynb` | The full analysis, including an interactive map. GitHub may not preview it because of its size, so open it in Jupyter. |
| `docs/index.html` | The interactive map as a web page, saved by the notebook |
| `livability_report.pdf` | Summary of the method, results and checks |
| `data/denver_complexes.parquet` | One row per complex, with its scores |
| `data/denver_apartments.parquet` | One row per building, with its scores |
| `data/denver_apartments.gpkg` | The buildings as a map layer for QGIS or other GIS software |
| `environment.yml` | Conda environment |

## Limitations

- **The map data is incomplete.** Some apartments are missing or mislabeled in OpenStreetMap, and some shops and restaurants may be out of date.
- **Complexes are estimates.** Buildings are grouped by mapped boundary, address or name, and in a few cases only because they are close together.
- **Routes are simplified.** They ignore hills, difficult crossings and how safe a walk feels.
- **Transit service isn't measured.** A stop counts the same however often buses or trains run.

## Credits

Built with the help of [Claude Code](https://claude.com/claude-code).

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/).

## License

The code is available under the [MIT License](LICENSE). The files in `data/` and the map data in `docs/index.html` come from OpenStreetMap and stay under the Open Database License.
