# Quayvane Tide Tables API

OpenAPI 3.1 description of the Quayvane Tide Tables API, a small read-only API with harbour metadata and illustrative December 2026 high and low water tables for Dover, Plymouth (Devonport) and Leith.

- Spec: [`openapi.json`](openapi.json)
- Base URL: `https://quayvane.t.cohesivity.xyz/v1`
- Docs: https://quayvane.t.cohesivity.xyz/docs

## Endpoints

| Method | Path | Returns |
|---|---|---|
| GET | `/harbours.json` | every harbour: id, name, coordinates, time zone, chart datum |
| GET | `/harbours/{id}.json` | one harbour (`dover`, `plymouth`, `leith`) |
| GET | `/harbours/{id}/tides.json` | high and low water, 1-31 December 2026, UTC, metres above chart datum |

The tide tables come from a simplified two-constituent (M2, S2) model. They show the shape of the data and are not navigational predictions.

Licence: CC0-1.0.
