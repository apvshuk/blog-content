---
slug: 'pixel-map'
title: 'Pixel Map Social Network'
status: 'OPEN'
tags: []
excerpt:
    ''
completed: false
---

# Campus Pixel Map — Complete Project Summary

## 1. Concept
- A persistent, location-anchored memory layer for a campus — explicitly **not** a game.
- Four primitives: **Map, Drop, Fetch, Identity.**
- Rule: no new features until real usage shows up.
- Success signal: **20–50 people posting without being prompted.**
- First real use case: announcing a film club screening (*The Host*, 2006) through the map.
- Identified hard problems: density, moderation, retrieval design, and identity balance.

## 2. Map Data Pipeline
- Source: OpenStreetMap, queried via Overpass Turbo, exported as GeoJSON.
- Test export for the target campus: **334 features total**
  - 123 polygon features (buildings + water)
  - 211 line features (roads + paths)
  - 0 point features
- **120 buildings**, 52 named, 68 unnamed — the unnamed ones (including one key academic block that's missing from the data) need to be identified by walking the campus.
- Two independent data layers that don't conflict:
  - **Layer 1 (OSM-derived):** one category per tile — road, path, building, lake, grass.
  - **Layer 2 (hand-authored JSON):** which specific pixel art goes on which coordinate.
  - Rendering checks Layer 2 first, falls back to Layer 1.
- Grid: **50×50 tiles at 20m per tile.**

## 3. Correction to the Earlier Rasterization Script
- The current script only marks the tiles where polygon/line *vertices* land.
- It does **not** fill building footprints or connect road segments between vertices.
- Still needed: a polygon-fill algorithm for buildings and line rasterization for roads.
- This was offered but **not yet written** — open task.

## 4. Rendering
- Isometric projection:
  - `screen_x = (x - y) * tile_width / 2`
  - `screen_y = (x + y) * tile_height / 2`
- Draw order: back-to-front, sorted by `x + y`.
- Estimated complexity: **7/10.**
- Hardest parts: depth sorting for tall multi-tile buildings, tile seams, camera viewport handling.

## 5. Backend
- Architecture: zone-based pub/sub.
- Chosen protocol: **MQTT.**
- Estimated complexity: **7.5/10** standalone, **~8/10** combined with rendering.
- Hardest problem: zone transitions when a user moves — clean unsubscribe/subscribe, history fetch on entry, no duplicate drops.
- Caching: zone drops cached in **Redis.**

## 6. Scale Estimates
- Target campus for this exercise: roughly **35,000–40,000 students** on about **250 acres** (rough outside estimates, not verified against official figures).
- Realistic concurrent users: hundreds to low thousands — **scale is not the bottleneck, density is.**
- A ~4,500-student figure for one specific department was derived from an unverified ~1,140-seats/year estimate; likely conflates multiple program variants — treat as rough, not authoritative.

## 7. Competitive Framing ("Being #1")
- Academic rank alone: **~6/10** difficulty.
- Ranking while simultaneously building this project: **~7/10** difficulty.
- Real competition is against roughly **50 serious peers**, not the full student population.

## 8. Parked Feature
- A second, related project — a two-way OLX-style marketplace — is parked for now.
- Plan is to build/explain it later, **coupled with the pixel map** rather than as a standalone thing.

## 9. Portability Caveat
- The bounding box, student counts, and every other campus-specific figure above are tied to **one specific campus** used for this exercise.
- If the map is retargeted at a different campus, the Overpass query must be rerun with that campus's bounding box before any of the above numbers or exports can be reused.

## 10. Tech Stack
| Layer | Choice |
|---|---|
| Frontend | React + TypeScript |
| Map/interaction layer | Phaser 3 |
| Backend | Node / Express / TypeScript |
| Database | PostgreSQL |
| Cache | Redis (zone drops) |
| Messaging | MQTT (zone-based pub/sub) |

## 11. Team
- One founder, one co-founder.
- Plan to grow into a broader team — programmers, artists, and musicians, not just engineers.

## 12. Open / Missing
- No JS structure defined yet: file layout, modules, data models, game loop.
- Polygon-fill + line-rasterization script still needs to be written.

---
*This consolidates everything currently on record about this project — concept, data pipeline, rendering, backend, scale, competitive context, and open tasks — with no college or personal names attached.*
