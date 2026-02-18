# Fuel-Optimized Route Planner

> Plan a road trip and get the cheapest fuel stops and total fuel cost along the way.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-6.0-092E20?logo=django&logoColor=white)
![DRF](https://img.shields.io/badge/Django_REST_Framework-API-A30000?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-3.0-150458?logo=pandas&logoColor=white)
![OpenRouteService](https://img.shields.io/badge/OpenRouteService-Directions_API-2B6CB0)

## Overview

Fuel-Optimized Route Planner is a Django REST Framework service that turns a pair of start and end coordinates into a complete fuel plan. It requests a real driving route from the OpenRouteService Directions API, decodes the route polyline, and walks the route while tracking how much tank range remains.

When the remaining range drops below a safety buffer, the service searches for stations near that point in a PostgreSQL table loaded from CSV and selects the cheapest one. The response contains the decoded route, the chosen fuel stops, the total distance in miles and an estimated total fuel cost.

## Features

- **Route planning endpoint.** `POST /api/route/` returns the decoded route geometry, the fuel stops, total distance and total fuel cost in one response.
- **Cheapest-station refueling strategy.** The service refuels when remaining range falls below a 50-mile safety buffer and picks the lowest-priced station nearby. If none is found, it widens the search to 100 miles.
- **Geospatial proximity search.** A bounding-box prefilter in the database narrows the candidates, then an exact haversine distance check confirms them.
- **Distance normalization.** Haversine segment lengths along the polyline are scaled to match the distance OpenRouteService reports.
- **Fuel cost estimation.** Cost is computed per leg from distance, vehicle MPG and the chosen station's price. The final leg uses the last stop's price, or the cheapest price in the database if there were no stops.
- **Request validation.** A serializer validates coordinates, applies defaults (10 MPG, 500-mile tank range) and rejects identical start and end points.
- **Resilient upstream handling.** Calls to OpenRouteService use a timeout. Timeouts return `504` and other upstream errors return `502`.
- **CSV data loader.** The `load_fuel_data` management command loads station prices from CSV into PostgreSQL using pandas. A sample dataset is included.

## Architecture

This is a monolithic Django REST API with one endpoint, one model and one management command. It depends on one external service, OpenRouteService, for routing. Fuel station data lives in PostgreSQL and is populated from a CSV file.

```mermaid
flowchart LR
    subgraph sg1["Client"]
        n_client["API Client"]
    end
    subgraph sg2["Backend"]
        n_api["Django REST API (RouteAPIView)"]
        n_loader["load_fuel_data command"]
    end
    subgraph sg3["Data"]
        n_db[("PostgreSQL (FuelStation)")]
        n_csv[("Fuel prices CSV")]
    end
    subgraph sg5["External services"]
        n_ors{{"OpenRouteService Directions API"}}
    end
    n_client -->|POST /api/route/ with coordinate| n_api
    n_api -->|Request driving route| n_ors
    n_ors -->|Encoded polyline and distance| n_api
    n_api -->|Query nearby stations| n_db
    n_api -->|Route, fuel stops, cost| n_client
    n_csv -->|Read rows| n_loader
    n_loader -->|Upsert stations| n_db
```

**How it works**

1. A client posts start and end coordinates, and optionally MPG and tank range, to `/api/route/`.
2. The serializer validates the input and applies defaults.
3. The view requests a driving-car route from OpenRouteService and receives an encoded polyline and distance.
4. The polyline is decoded and its segment lengths are normalized to the reported distance.
5. While walking the route, the view tracks remaining range. When it falls below the safety buffer, it queries PostgreSQL for stations in a bounding box, filters them by haversine distance and picks the cheapest.
6. The view totals the fuel cost per leg and returns the route, stops, distance and cost.

Separately, `load_fuel_data` reads the CSV and upserts stations into the database.

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Python |
| Framework | Django, Django REST Framework |
| Database | PostgreSQL |
| External API | OpenRouteService Directions API |
| Data loading | pandas |
| HTTP and geometry | requests, polyline |
| Configuration | python-dotenv |

## Project Structure

```
.
├── .env.example
├── LICENSE
└── map_API/
    ├── manage.py
    ├── requirements.txt
    ├── fuel_prices_sample.csv
    ├── map_API/            # project settings and root URLs
    └── api/
        ├── views.py        # RouteAPIView: routing and refuel logic
        ├── serializers.py  # request validation
        ├── models.py       # FuelStation model
        ├── urls.py
        ├── tests.py
        └── management/commands/load_fuel_data.py
```

## Getting Started

### Prerequisites

- Python 3
- PostgreSQL running on `localhost:5432`
- An OpenRouteService API key

### Installation

```bash
git clone https://github.com/zain-mirza-1060/fuel-stop-route-optimizer.git
cd fuel-stop-route-optimizer/map_API
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Create the database first, for example:

```sql
CREATE DATABASE fuel_routes;
```

### Environment Variables

Copy `.env.example` from the repo root to `map_API/.env` and fill in the values.

| Variable | Description | Required |
| --- | --- | --- |
| `DB_NAME` | PostgreSQL database name | Yes |
| `DB_USER` | PostgreSQL user | Yes |
| `DB_PASSWORD` | PostgreSQL password | Yes |
| `ORS_API_KEY` | OpenRouteService API key | Yes |
| `SECRET_KEY` | Django secret key | Yes |

The database host and port are fixed to `localhost:5432` in `settings.py`.

### Running locally

Run these from `map_API/`, which contains `fuel_prices_sample.csv`:

```bash
python manage.py migrate
python manage.py load_fuel_data
python manage.py runserver
```

The API is then available at `http://127.0.0.1:8000/`.

### Running tests

```bash
python manage.py test
```

The test module is currently empty, so this does not run any tests yet.

## Usage

```bash
curl -X POST http://127.0.0.1:8000/api/route/ \
  -H "Content-Type: application/json" \
  -d '{
    "start_lat": 34.0522,
    "start_lng": -118.2437,
    "end_lat": 40.7128,
    "end_lng": -74.0060,
    "vehicle_mpg": 10,
    "tank_range_miles": 500
  }'
```

`vehicle_mpg` and `tank_range_miles` are optional and default to 10 and 500.

The response has this shape:

```json
{
  "route": [[lat, lng], "..."],
  "fuel_stops": [
    {
      "station_name": "...",
      "latitude": 0.0,
      "longitude": 0.0,
      "price_per_gallon": 0.0
    }
  ],
  "total_distance_miles": 0.0,
  "total_fuel_cost": 0.0
}
```

Error responses: `400` for invalid input or no route found, `504` when the routing service times out, and `502` for other routing service errors.

## Roadmap

- [ ] Add automated tests for the endpoint, serializer and refueling logic

## License

Released under the MIT License, see [LICENSE](LICENSE).
