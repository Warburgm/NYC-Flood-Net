# NYC FloodNet Event Visualization

A small Python workflow for exploring NYC FloodNet street-flood sensor data.

The project currently uses public FloodNet / NYC Open Data tables to:

- load FloodNet flood-event summaries
- load FloodNet sensor deployment metadata
- filter events to a target date, such as the July 31, 2025 storm
- join flood events to sensor latitude/longitude
- map maximum flood depth by sensor using Folium
- parse `flood_profile_depth_inches` and `flood_profile_time_secs` into within-event hydrographs

## Data Sources

The current workflow uses:

- Flood event summaries: `https://data.cityofnewyork.us/resource/aq7i-eu5q.csv`
- Sensor deployment metadata: `https://data.cityofnewyork.us/resource/kb2e-tjy3.csv`

The public event-summary table includes flood-event statistics and embedded flood-profile arrays. It is useful for event-scale analysis, but it is not necessarily the full continuous raw minute-by-minute sensor archive.

## Current Workflow

1. Load event and sensor metadata tables with `pandas`.
2. Parse `flood_start_time` and `flood_end_time`.
3. Filter to a target event date.
4. Join event records to sensor locations using `sensor_id`.
5. Create an interactive map where marker size/color represents `max_depth_inches`.
6. Optionally parse flood-profile arrays into a long-form time series for hydrograph plotting.

## Basic Setup

```bash
python -m venv .venv
source .venv/bin/activate

pip install pandas folium branca matplotlib