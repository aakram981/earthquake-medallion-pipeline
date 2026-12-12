🌍 Worldwide Earthquake Events Pipeline
Microsoft Fabric · Medallion Architecture · Power BI

Show Image Show Image Show Image Show Image Show Image

Medallion architecture

📑 Contents
Overview
Architecture
Bronze layer
Silver layer
Gold layer
Dashboard
Project structure
How to run
Next steps
🎯 Overview

This project turns raw earthquake data from the USGS Earthquake API into an analysis-ready table and an interactive map.

It answers questions such as:

Where in the world were earthquakes recorded over the period?
What is the maximum significance per country?
Which events are of low, moderate or high significance?
🏗 Architecture
Layer	Role	Storage	Notebook
🥉 Bronze	Keep the raw data as received	JSON in Lakehouse Files	01_bronze.py
🥈 Silver	Flatten, rename and type	earthquake_events_silver	02_silver.py
🥇 Gold	Add business attributes	earthquake_events_gold	03_gold.py

The notebooks are designed to be orchestrated with Data Factory in Fabric.

Data transformations by layer

🥉 Bronze layer — raw ingestion
Build the date window: today − 15 days to today + 15 days.
Call the API in geojson format.
Check the HTTP status code.
Save the features array as {start_date}_earthquake_data.json.
python
url = f"https://earthquake.usgs.gov/fdsnws/event/1/query?format=geojson&starttime={start_date}&endtime={end_date}"
response = requests.get(url)
🥈 Silver layer — cleaning and structuring

The nested JSON is flattened into one row per earthquake.

Column	Source field	Description
id	id	Event identifier
longitude	geometry.coordinates[0]	Longitude
latitude	geometry.coordinates[1]	Latitude
elevation	geometry.coordinates[2]	Depth in km
title	properties.title	Event title
place_description	properties.place	Location text
sig	properties.sig	USGS significance score
mag	properties.mag	Magnitude
magType	properties.magType	Magnitude method
time	properties.time	Event time
updated	properties.updated	Last update

USGS times are in epoch milliseconds, so they are converted to timestamps:

python
df = df.withColumn('time', (col('time') / 1000).cast(TimestampType()))
🥇 Gold layer — enrichment
country_code: found from latitude and longitude with reverse_geocoder, wrapped in a Spark UDF.
sig_class: a readable class built from the significance score.

Significance classification

python
when(col("sig") < 100, "Low") \
.when((col("sig") >= 100) & (col("sig") < 500), "Moderate") \
.otherwise("High")
📊 Power BI dashboard

Max significance by country on a world map, with a date slicer (26 Nov – 11 Dec 2026) and a significance class filter. Hovering a bubble shows the country code, class, maximum sig and an event id.

🌐 All classes

Dashboard - all classes

🔵 High significance

Dashboard - high

🟣 Low significance

Dashboard - low

📁 Project structure
text
├── README.md
├── notebooks/
│   ├── 01_bronze.py
│   ├── 02_silver.py
│   └── 03_gold.py
└── images/
    ├── medallion_architecture.png
    ├── medallion_transformations.png
    ├── sig_classification.png
    ├── dashboard_all.png
    ├── dashboard_high.png
    └── dashboard_low.png
▶️ How to run
Create a Lakehouse in a Microsoft Fabric workspace.
Create three notebooks, copy in the cells from notebooks/, and attach the Lakehouse.
In the Gold notebook, run %pip install reverse_geocoder, then define start_date.
In the last Bronze cell, set the file name to the one you just created.
Run Bronze → Silver → Gold.
Build the Power BI report on earthquake_events_gold.
🔧 Known limitations and next steps
[ ] Replace append with a MERGE on id to avoid duplicates between runs
[ ] Rename elevation to depth_km
[ ] Handle missing sig values, which currently fall into High
[ ] Note that offshore events are assigned to the nearest country
[ ] Complete the end-to-end Data Factory orchestration
[ ] Move the map to Azure Maps

Akram Brahem · Data Analyst (PL-300)

LinkedIn GitHub
