# BIGFOOT

I visualize 3,797 Bigfoot sighting reports from the BFRO database as footprints and clustered trails. The bundled records cover 1869–2017.

[View the site](https://dr.eamer.dev/datavis/poems/bigfoot/).

## Visualizations

1. **big-foot.html** - Individual footprints for each projected sighting, sized by year and colored by classification
2. **big-feet.html** - Trails connecting spatial clusters of sightings, with points colored by classification

Both versions support panning and zooming. Hover over a footprint or trail point to see the report title, year, coordinates, and classification label. The trails view also supports touching points.

## Technical Stack

- **D3.js v7**: Geographic projections, zooming, and layout
- **SVG**: Individual footprints
- **Canvas**: Clustered trails
- **Vanilla JavaScript**: No frameworks
- **Inter + JetBrains Mono**: Fonts

## Files

- `big-foot.html` - Individual footprints view
- `big-feet.html` - Clustered trails view
- `data/bigfoot.json` - Bundled BFRO sighting records
- `big-foot-social.png` - Social card (individual view)
- `big-feet-social.png` - Social card (clustered view)

## Data Structure

The dataset is a JSON array. Each record contains latitude (`lat`), longitude (`lon`), an integer `year`, a report `title`, and a `classification` (`Class A`, `Class B`, or `Class C`). It does not include full dates, separate state or county fields, or report descriptions.

```json
{
  "lat": 61.5,
  "lon": -142.9,
  "year": 2000,
  "title": "Report 637: Campers' encounter just after dark in the Wrangell - St. Elias National Park and Preserve",
  "classification": "Class A"
}
```

## Local Development

From the repository root:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000/big-foot.html
# Visit http://localhost:8000/big-feet.html
```

There is no build step. The pages load D3.js, Google Fonts, and analytics from external servers, so the repository alone does not provide a fully offline visualization. The favicon path points to an asset outside this repository.

## Current Limits

The bundled data is a snapshot, not a complete or current BFRO database. Both views use the Albers USA projection, which omits Canadian points. Footprint positions are adjusted to reduce overlap. Trails connect nearby points within spatial clusters; they do not represent documented routes or a chronological sequence, and their layout can vary between loads.

## Data Source

The report titles and coordinates in `data/bigfoot.json` are third-party material from the [Bigfoot Field Researchers Organization (BFRO)](https://www.bfro.net/). A dataset license or permission to redistribute this material is not documented in this repository. The code's MIT license does not establish redistribution rights for the BFRO dataset.

## License

The code is licensed under the [MIT License](LICENSE). Redistribution rights for the third-party BFRO data remain unresolved.
