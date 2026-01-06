# Static Assets

From Tyler's post on the discussion

> Static Asset (GCS Bucket/CDN)
>
>   * Content: A feedstock_definitions.json file keyed by residue_type.
>   * Goal: Provides the heavy chemical metadata (Tier 2) without bloating the tiles or hitting the database.


## Suggestion instead of GCS: JSON file in repository

Pros:

* Saves on storage costs 
* Less infra to create/maintain
* Auditable changes to file

Cons:

* Relies on GitHub's availability for retrieval (tradeoff between GH and a Google Cloud Storage bucket's availability)

# Backend (FastAPI)

From Tyler's comment:

> Backend API (FastAPI)
>
>     * Content: Tier 3 data above
>     * Goal: Single-record retrieval.
>     * Why: We need real-time data here. If `cost_per_ton` changes in Postgres, the frontend needs to reflect that immediately without waiting for a tile-gen pipeline to run.

## Requirements

* Query Parameters for API calls.
* The residue_type string in the Mapbox Tiles must strictly match the keys in the static JSON lookup. If the tile says "Almond" and the JSON says "Almond Prunings", the client-side join fails. We need a shared Enum definition here.

## APIs

### GetFeedstock
`GET /api/feedstocks?id={feedstock_uuid}`

Purpose: retrieve all Postgress(/mutable) info about a feedstock that would need to be consumed by the frontend

#### Input

* `id` -- corresponds to what, `Resource` table primary key ID?

#### Output

* `cost_per_ton`
* `availability_status`
* presumably some others

#### Questions

### ListFeedstocks

`GET /api/feedstocks?min_yield=500&type=almond`

Purpose: (guessing) retrieve feedstocks meeting certain criteria

#### Input
Question: which of these are required?

* `min_yield` -- ?
* `type` -- agricultural residue type?

### Output
Question: What are we expecting here?

* list of `feedstock_uuid`s that we can call GetFeedstock with?
* are we expecting to pull tiles from MapBox that meet these descriptions through this API?
* something else?


### Open Questions

* Are more calls needed?
* What data should live in the JSON vs the API?