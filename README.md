# BEYlink — Beirut Urban Intelligence

**Activating Beirut's non-constructible parcels through a participatory, data-driven approach.**

BEYlink maps the small leftover plots scattered across Beirut's neighbourhoods (too small or too constrained to build on) and proposes how each could become a public space that serves its street. It combines open data, clustering and on-site observation to match every parcel with interventions that fit its context.

![Radar profile of an intervention plot](images_plots/radar_0.png)

## What it does

1. **Maps the context.** 1,964 parcels are scored by the points of interest within 500 m: schools, hospitals, cafés, cultural venues, NGOs, workplaces and more.
2. **Clusters neighbourhoods.** Parcels are grouped into hub types: *Leisure*, *Artistic & Touristic*, *Civic artist*, *Active*, *Unity district* and *Recreation*.
3. **Profiles each site.** Seven key intervention plots get a radar chart of their surroundings and site photos.
4. **Proposes interventions.** Each hub type maps to suitable uses, such as pocket parks, urban farming, seasonal markets, artisanal workshops or cultural events.
5. **Shows it on an interactive map** with toggle-able layers: density heatmap, parcels by cluster, intervention plots, hospitals, schools and colleges.

## Repository contents

| File | What it is |
|---|---|
| `APP_BEYLINK.ipynb` | Main notebook: data loading, clustering, radar charts, interactive map and a Gradio explorer |
| `beirut_map.html` | Exported multi-layer interactive map |
| `index.html`, `styles.css` | Mapbox web viewer (add your own public Mapbox token) |
| `500_cluster_ID.csv`, `250_cluster_ID.csv` | Parcels with POI counts and cluster IDs at 500 m and 250 m radii |
| `karim_beirut.csv` | The seven intervention plots |
| `Hospital.csv`, `school.csv`, `college.csv`, `cafe.csv`, `comunity_center.csv`, `Parking_data11.csv` | Point-of-interest layers |
| `images_plots/` | Radar charts per intervention plot |
| `*.jpg` | Site photos of the intervention plots |

## Run it

Open `APP_BEYLINK.ipynb` in Google Colab or Jupyter. In Colab, the notebook clones this repository and loads the data automatically.

```bash
pip install pyproj folium gradio pandas matplotlib requests pillow
```

## Credits

Developed by **Karim Abillama** as part of the *AI in Urbanism* programme at [IAAC](https://iaac.net), Barcelona. The earlier course notebooks, co-authored with Maria Magkavali, are in [AI-Urbanism-II-BEYLINK_POCKETHUB](https://github.com/KarimAbillama/AI-Urbanism-II-BEYLINK_POCKETHUB).

Now part of the urban research at [KAD Studio](https://www.kadstudio.me).
