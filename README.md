# Multimodal Transportation Recommendation System

Recommends how to travel between two places in Central America, using OpenStreetMap network data, a road graph, a random forest classifier and a Streamlit web interface.

## How it works

OpenStreetMap data is converted to GeoPackage and Parquet, cleaned, and turned into a road graph. For a pair of places the app geocodes both, finds the route distance, builds candidate options (such as road, road + rail and road + flight) and ranks them with the trained model.

## Project layout

| Folder | Contents |
|---|---|
| `src/` | Extraction, conversion, cleaning, ETL, Spark, graph, routing and ML code |
| `ui/` | Streamlit application |
| `models/` | Trained random forest |
| `sql/` | Road and railway layer queries |
| `config/` | Project paths |

## Setup

```bash
pip install -r requirements.txt
```

The `data/` folder is not tracked. Place the OpenStreetMap extract at `data/raw/central-america-260713.osm.pbf` and run the processing scripts in `src/` to produce `data/graph/road_graph.pkl`. The HDFS upload step needs a working Hadoop installation.

```bash
streamlit run ui/app.py
```

## Limitations

The model is trained on synthetic journeys whose labels come from a hand-written scoring rule, so its accuracy shows how well it reproduces that rule, not real traveller preference. Delay, crowding, weather and safety values for candidate routes are fixed assumptions.
