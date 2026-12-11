# 🛡️ SafeWalk Manhattan

**A time-aware, safety-weighted walking route planner for Manhattan, built with open NYC data, OpenStreetMap and machine learning.**

Map apps find the *shortest* walk. SafeWalk also finds a *safer* one, based on recent incident reports, street-light outages and open businesses, and it adapts to the time of day. It shows the fastest and the safest route side by side and explains the trade-off in plain language.

> Example: *Safest route: about 4 minutes longer, fewer reports nearby, more blocks with open shops.*

---

## ✨ Features

- **Fastest vs. safest route** on an interactive map
- **Safety slider (0–20)** that trades extra walking distance for lower risk exposure
- **Time-of-day awareness**: night, morning, afternoon and evening each get their own risk scores
- **Explainable results**: minutes, nearby reports, darker blocks and blocks with open businesses
- **Responsible design**: no neighborhood is labeled "dangerous", and every answer says it is a guide, not a guarantee

## 📊 Results

On a time-based held-out test set, each method flagged the **top 10% of street-time slots** as riskiest. The table shows the share of *future* incidents that fell in those slots:

| Method | Future incidents captured |
|---|---|
| Random guessing | 10% |
| LightGBM model alone | 79% |
| Historical-hotspot baseline (past counts) | 83% |
| **Ensemble (rank-average blend)** | **88% (8.8× random)** |

![Results](images/results.png)

The baseline is strong because incidents repeat in the same places. The model can flag quiet streets that *look* risky. Blending the two covers each other's gaps and beats both.

*Numbers come from one run on data downloaded in October 2026. The NYPD dataset covers the current year to date, so a new run will give slightly different results.*

## ⚙️ How it works

![Pipeline](images/pipeline.png)

1. **Street network.** OSMnx downloads Manhattan's walkable network as a graph (intersections are nodes, streets are edges).
2. **Spatial join.** Each complaint, street-light outage and business is snapped to its nearest street segment.
3. **Per-street features.** Counts per 100 m are capped and scaled to 0–1:
   `risk = 0.5 × crime + 0.3 × dark + 0.2 × (1 − shops)`
4. **Time-of-day model.** A LightGBM model with a Poisson objective predicts incident counts per street in four time slots. It is trained on the oldest 75% of the last year of reports and tested on the newest 25%, and ensembled with the historical baseline.
5. **Routing.** Dijkstra's shortest path uses the edge cost
   `cost = length × (1 + λ × risk)`, where λ is the user's safety slider.
6. **App.** A Gradio interface with a Folium map, a time selector and the safety slider.

## 🗂️ Data sources

| Source | Used for |
|---|---|
| [NYPD Complaint Data, Current Year to Date](https://data.cityofnewyork.us/resource/5uac-w243) (NYC Open Data) | Incident locations and times; model target |
| [NYC 311 Service Requests](https://data.cityofnewyork.us/resource/erm2-nwe9) ("Street Light Condition") | Proxy for dark streets |
| [OpenStreetMap](https://www.openstreetmap.org) via OSMnx | Walking network; pharmacies, cafés, restaurants, bars and stores |

## 🧰 Tech stack

Python · pandas · NumPy · GeoPandas · OSMnx · NetworkX · LightGBM · Matplotlib · Folium · Gradio · Google Colab

## ▶️ Run it yourself

1. Open [`SafeWalk_Manhattan.ipynb`](SafeWalk_Manhattan.ipynb) in **Google Colab**.
2. Click **Runtime → Run all**. Downloading the map and the data takes a few minutes.
3. The last cell prints a temporary public link to the interactive app (`*.gradio.live`).

To run it locally instead, use `pip install -r requirements.txt`.

## ⚖️ Ethics and limitations

Crime data reflects where incidents are **reported** and where policing happens, not only where harm happens. Busy areas get more reports partly because more people are there. To limit bias and stigma, half of the score comes from environmental factors (lighting and businesses). Results compare two routes instead of rating neighborhoods, and the app never promises safety.

**Limitations**
- Each data download is capped at 50,000 records.
- Street-light complaints are reported outages, not measured light levels.
- Business opening hours are not included.
- Score weights are hand-chosen, not calibrated with user studies.
- The evaluation measures how well the risk ranking predicts future incidents, not whether people who follow a route are actually safer.

## 🔭 Future work

- Deploy the app publicly
- Add business opening hours and pedestrian counts
- Calibrate the score weights with user feedback
- Expand to all five boroughs
- Add a "share my route with a friend" feature

## 👩‍💻 Author

**Deepika Gottam** · MS Information Systems, Binghamton University
[LinkedIn](https://www.linkedin.com/in/deepika-gottam) · dgottam@binghamton.edu
