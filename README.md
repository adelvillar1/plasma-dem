# dem

Use when you need pure digital-elevation-model math on caller-supplied terrain
tiles — Mapzen terrarium PNG decoding, nearest-pixel elevation sampling, tile
coverage selection, azimuth ray-marched horizon profiles, and
profile-to-curtain mesh geometry — without any network, filesystem, tile
cache, renderer, or service in the library.

Status: **v0.2.0 — grid conditioning (`src/clean.blood`): `neighbour_median` (8-neighbour median, NaN-safe), `count_spikes`, `clean_grid`/`clean_terrarium` (single-pixel spike rejection at `SPIKE_THRESHOLD_M` = 20 m + void (NaN) fill when ≥ `VOID_MIN_NEIGHBOURS` = 4 valid neighbours; simultaneous passes), `smooth_grid` (3x3 box, NaN-aware). v0.1.0** (Blood 0.0.19). Pure library: no `needs { ... }` blocks, no
I/O, no network, no UI; depends only on `geodesy` (Web Mercator tile maths,
`LatLon`, `TileCoord`) and `png` (PNG bytes → RGBA8 `Image`). Every fallible
operation returns a typed `Error`; missing tiles and degenerate inputs never
trap.

## Contract

All items live in `namespace dem`. Elevation source format is **Mapzen
terrarium** PNG tiles (`elevation_m = (R*256 + G + B/256) - 32768`); tile
fetching and caching are **out of scope** — inputs are already-decoded images
or a caller-built `ElevationSet`. Semantics mirror the skiesabove reference
`server/terrain.mjs` (`decodePng` + terrarium loop, `elevationAt`,
`computeHorizon`) and `src/horizon.ts` (`buildHorizonMesh`).

### Public constants

| Constant | Value | Meaning |
| --- | --- | --- |
| `TERRARIUM_OFFSET_M: f64` | `32768.0` | Offset subtracted from the terrarium RGB packing. |
| `MAX_AZIMUTHS: u64` | `1_000_000` | Sanity ceiling on `azimuth_count` for profile allocation. |
| `MESH_MAX_ANGLE_DEG: f64` | `35.0` | Reference cap on the curtain top elevation angle. |
| `MESH_BOTTOM_M: f64` | `-20.0` | Reference curtain bottom height below the local plane. |
| `MESH_MIN_TOP_M: f64` | `-8.0` | Reference floor on the curtain top height. |

### Public types

```blood
@derive(Copy, Eq, Show)
pub enum Error {
    InvalidDimensions { w: u64, h: u64 }
    RgbaLengthMismatch { got: u64, want: u64 }
    PngDecodeFailed
    EmptyTileSet
    InvalidObserver
    InvalidRadius
    InvalidEyeHeight
    InvalidAzimuthCount
    InvalidOptions
    EmptyProfile
    ProfileTooLarge
    InvalidProfile
}

pub struct TerrariumTile { pub w: u64, pub h: u64, pub heights: Vec<f32> }

pub struct LocatedTile { pub coord: geodesy.TileCoord, pub tile: TerrariumTile }

pub struct ElevationSet { pub tiles: Vec<LocatedTile> }

pub struct HorizonOpts {
    pub azimuth_count: u64 = 720
    pub range_m: f64 = 35000.0
    pub zoom: u32 = 10
    pub eye_height_m: f64 = 1.7
    pub start_floor_m: f64 = 500.0
    pub step_fraction: f64 = 0.03
}

pub struct HorizonProfile { pub elevations_deg: Vec<f64> }

@derive(Copy)
pub struct V3 { pub x: f64, pub y: f64, pub z: f64 }

pub struct Mesh { pub verts: Vec<V3>, pub tris: Vec<u32> }
```

- `TerrariumTile` stores row-major heights in metres as `f32` (the reference
  decodes into a `Float32Array`; the arithmetic is done in `f64` before the
  narrowing store).
- `LocatedTile` pairs a decoded tile with its slippy address
  `geodesy.TileCoord { z, x, y }`.
- `ElevationSet` is a caller-supplied set of located tiles; duplicate addresses
  resolve to the first matching tile.
- `HorizonOpts` defaults match the reference `computeHorizon`
  (`n = 720`, `rangeM = 35000`, `zoom = 10`, eye height `1.7` m, start floor
  `500` m, step fraction `0.03`).
- `HorizonProfile.elevations_deg` has one maximum elevation angle in degrees
  per azimuth: index 0 is north (azimuth 0°) and index increases clockwise
  (`azimuth = i / n * 360`). Rays with no sampled terrain hold `-90°`.
- `V3` is a neutral point in the local horizontal frame (`x` east, `y` up,
  `z` south; azimuth 0 = north = `-Z`). `Mesh.tris` holds triples of vertex
  indices. A renderer adapter maps these into its scene (for example micro3d);
  `dem` imports no renderer.

### Public functions

| Signature | Behaviour |
| --- | --- |
| `decode_terrarium(img: png.Image) -> TerrariumTile fails { Error }` | Decode RGBA8 `Image` to heights with `elevation_m = (R * 256 + G + B / 256) - 32768` (alpha ignored, computed in `f64`, stored `f32`). Validates non-zero/bounded axes (≤ 2^26 px each) and `rgba.len() == w * h * 4`; fails `.InvalidDimensions` or `.RgbaLengthMismatch`. |
| `decode_terrarium_png(bytes: [u8]) -> TerrariumTile fails { Error }` | Calls `png.decode(bytes)` then `decode_terrarium`; PNG failures collapse to `.PngDecodeFailed`. |
| `TerrariumTile.height_at(t: TerrariumTile, x_px: u64, y_px: u64) -> Option<f32>` | Nearest-pixel integer lookup; `.None` when out of declared bounds or the heights buffer is shorter than `w * h` (never traps). |
| `ElevationSet.from_tiles(move tiles: Vec<LocatedTile>) -> ElevationSet` | Constructs an elevation set (public fields also allow a struct literal). |
| `ElevationSet.sample(s: ElevationSet, lat_deg: f64, lon_deg: f64, zoom: u32) -> Option<f64>` | Reference `elevationAt`: reject `\|lat\| > 85`, map with `geodesy.lon_to_tile_x` / `lat_to_tile_y`, find the tile at `(z, floor fx, floor fy)`, read the **nearest pixel** `floor((fx - tx) * w)` / `floor((fy - ty) * h)` clamped to the last pixel — no bilinear interpolation. Missing tile, wrong zoom, bad dimensions, NaN or `\|lat\| > 85` return `.None`. |
| `tiles_for(center: geodesy.LatLon, radius_m: f64, zoom: u32, max_tiles: u64) -> Vec<geodesy.TileCoord>` | Tiles covering `geodesy.bbox_of_radius(center, radius_m)` at `zoom`, row-major north-to-south / west-to-east, clamped to the valid grid. If the box holds at most `max_tiles`, returns all of them; otherwise resamples exactly `max_tiles` evenly spaced row-major indices keeping both endpoints (`max_tiles == 1` picks the middle). `max_tiles == 0` or NaN view returns empty. |
| `HorizonOpts.default() -> HorizonOpts` | Reference defaults for every option. |
| `horizon_profile(observer: geodesy.LatLon, eye_height_m: f64, radius_m: f64, azimuth_count: u64, zoom: u32, tiles: ElevationSet) -> HorizonProfile fails { Error }` | Reference `computeHorizon` with explicit parameters and default step schedule. See semantics below. |
| `horizon_profile_opts(observer: geodesy.LatLon, tiles: ElevationSet, opts: HorizonOpts) -> HorizonProfile fails { Error }` | Full-options form of the horizon march. |
| `horizon_mesh(profile: HorizonProfile, radius_m: f64) -> Mesh fails { Error }` | Reference `buildHorizonMesh`: closed curtain strip mirrored into neutral geometry. |

Horizon semantics (`horizon_profile*`):

- Observer ground elevation is `tiles.sample(lat, lon, zoom)` falling back to
  `0 m` when missing (reference `isFinite(eye) ? eye : 0`); the eye sits at
  `observer_ground + eye_height_m`.
- `cell_m = 156543.03392 * cos(lat) / 2^zoom`; `start_m = max(start_floor_m,
  3 * cell_m)`; march `d = start_m; while d <= range_m { ...; d += max(start_m,
  d * step_fraction) }`.
- Azimuth `az = i / n * 2π` with 0 = north and clockwise; each step maps to
  `la = lat + d * cos(az) / 111320`,
  `lo = lon + d * sin(az) / (111320 * max(0.05, cos(lat)))`, samples elevation
  at `zoom` (missing tiles and `|la| > 85` skipped), and keeps the maximum
  `atan2(h - eye_h, d)`. Result is converted to degrees.
- No Earth-curvature correction is applied (the reference has none).
- Fails `.InvalidObserver` (NaN/infinite or `|lat| > 90`), `.InvalidEyeHeight`
  (NaN/infinite/negative), `.InvalidRadius` (≤ 0, non-finite),
  `.InvalidAzimuthCount` (0), `.InvalidOptions` (non-positive/non-finite
  `start_floor_m` or `step_fraction`), `.EmptyTileSet`, `.ProfileTooLarge`
  (`azimuth_count > MAX_AZIMUTHS`).

Mesh semantics (`horizon_mesh`):

- For `i` in `0..=n` (`n = elevations_deg.len()`), ring index `j = i % n`, arc
  `a = j / n * 2π`, top height `h = max(-8, tan(min(elevation_rad, 35°)) *
  radius_m)`, horizontal `x = sin(a) * radius_m`, `z = -cos(a) * radius_m`.
  Each ring emits two vertices: bottom `(x, -20, z)` then top `(x, h, z)`.
- `verts.len() == 2 * (n + 1)` (seam ring duplicates ring 0); each ring
  `i < n` emits `(k, k+1, k+2)` and `(k+1, k+3, k+2)` with `k = 2i`, so
  `tris.len() == 6 * n` and every index fits `u32` under the 2,000,000-sample
  profile ceiling.
- Fails `.EmptyProfile`, `.InvalidRadius` (≤ 0/non-finite), `.InvalidProfile`
  (any non-finite angle), `.ProfileTooLarge`.

### Guarantees

- **Pure and total.** No `needs`, no filesystem/process/UI/network, no
  services; all fallible paths are typed `Error` values, no panics on missing
  tiles, short buffers, bad dimensions, or degenerate parameters.
- **Exact terrarium arithmetic.** Heights use the reference expression with
  `f64` intermediates and `f32` storage; RGB/RGBA PNGs feed the same formula.
- **Exact reference sampling.** Nearest pixel with the reference floor and
  edge clamp; no interpolated (bilinear) height, matching `elevationAt`.
- **Exact reference horizon march.** Same azimuth convention, start distance
  (`max(500, 3 * cell_m)`), geometric step schedule (`max(start, 0.03 * d)`),
  flat-earth longitude scaling (`max(0.05, cos(lat))`), eye-height addition,
  `atan2(height - eye, d)` formula, and no curvature correction.
- **Deterministic tile coverage.** Row-major ordering, valid grid indices,
  endpoint-preserving cap; returned coordinates are unique unless the box has
  a single tile.
- **Mesh topology matches the reference.** Deterministic vertex order, seam
  wrap, bottom/top heights, angle floor/cap, and triangle index pattern; all
  outputs finite for finite profiles.
- **No hidden state.** No caches, no statics mutated; the same inputs always
  produce the same outputs.

### Limits

- **Elevation source format is terrarium only.** No SRTM HGT, GeoTIFF, COG,
  quantized-mesh, or Mapbox RGB encoding.
- **Tile fetch and cache are out of scope.** No HTTP/S3, no LRU `TileStore`,
  no retry/rate limits; a separate `tiles` adapter library owns that and feeds
  decoded tiles into `ElevationSet` or raw PNG bytes into
  `decode_terrarium_png`.
- **Nearest-neighbour sampling.** Bilinear/quadratic interpolation is not
  performed; coarse zooms produce visible pixel steps, and sampling at tile
  edges clamps to the last pixel inside the containing tile.
- **Flat-earth approximation.** Metres-per-degree uses geodesy's constant
  `111320` (not an ellipsoid) and longitude cosine floor `0.05` inside the
  horizon ray (`0.15` in `geodesy.bbox_of_radius` / `tiles_for`). Observer
  latitudes beyond `±85°` sample nothing, matching the reference guard.
- **No curvature or atmospheric refraction.** Earth curvature and refraction
  are not modelled (the reference doesn't either).
- **Explicit parameters are honoured.** The reference clamps browser input to
  `n ∈ [72, 1440]`, `rangeM ∈ [5000, 80000]`, `zoom ∈ [9, 12]`; `dem` uses
  those values as defaults but validates and honours explicit parameters
  (zoom still clamps to `geodesy.MAX_ZOOM = 30`). Callers wanting reference
  UI guards should clamp before calling.
- **Antimeridian boxes are single rectangles.** `tiles_for` never splits a
  box crossing ±180; `geodesy.bbox_of_radius` clamps its edges and a
  `max_lon` of `+180` is treated as the last tile column. Sampling longitude
  wraps into `[-180, 180)` via geodesy, so `+180` reads at the `-180` seam.
- **Curtain is a background silhouette.** It mirrors the reference's fixed
  radius strip (parallax against near objects is not modelled); it is not a
  surveyed 3D terrain mesh.
- **Resource ceilings for allocation safety:** image axis ≤ 2^26 px,
  `azimuth_count ≤ 1_000_000`, mesh profile samples ≤ 2,000,000.
- **f64 API.** Heights are stored `f32` per the reference `Float32Array`;
  positions, angles, and sampling results are `f64`.

## Non-goals

- Tile downloading, HTTP/S3 clients, caching/LRU stores, rate limiting, or
  retries (`tiles` adapter, wave 2).
- PNG encoding/decoding internals (owned by the `png` dependency) and image
  resampling/rescaling.
- Web Mercator tile math (owned by `geodesy`): tile bounds, centers, radius
  boxes, projections beyond the helpers used here.
- Rendering, shader materials, Three.js/micro3d scene construction, terrain
  texturing, horizon colour gradients, or mesh buffers in GPU layouts.
- Earth curvature, refraction, ellipsoidal geodesy, solar ephemeris, observer
  location lookup, or sky/planet names.
- Caching computed horizons or meshes; callers own storage/lifecycle.
- Input validation of PNG provenance, licensing, or network-retrieved tile
  integrity beyond decode errors.

## Named second consumer

A **solar-siting planner** (photovoltaic horizon shading: per-azimuth skyline
elevations against sun paths) consumes `decode_terrarium` →
`ElevationSet.sample` / `horizon_profile` → `horizon_mesh` through a thin
`tiles` adapter that supplies cached terrarium PNGs. A drone/photo
line-of-sight or radio-propagation planner can reuse the same profile and mesh
as a silhouette obstruction model without touching tile transport.

## Runnable Example

This is the exact body of the `readme example` test in
`tests/dem_tests.blood` (run it from the repo root):

```sh
blood test . -k "readme example"
```

```blood
test "readme example" {
    provide { std.sys.Host } {
        let set = load_set("flat-8x8.png", 10, 512, 512)?
        let observer = geodesy.LatLon.new(FLAT_LAT, FLAT_LON)
        let profile = horizon_profile(observer, 10.0, 5000.0, 16, 10, set)?
        assert profile.elevations_deg.len() == 16
        let expected = std.f64.atan2(-10.0, 5000.0) * 180.0 / std.f64.PI
        assert approx(profile.elevations_deg[0], expected, 1.0e-9)
        let mesh = horizon_mesh(profile, 100.0)?
        assert mesh.verts.len() == 34 && mesh.tris.len() == 96
        for i in 0..mesh.verts.len() {
            assert std.f64.is_finite(mesh.verts[i].y)
        }
    }
}
```

`FLAT_LAT`/`FLAT_LON` are the fixture observer from `scene.json`
(`-0.19775351362549295`, `0.19775390625`), `load_set` reads
`tests/fixtures/flat-8x8.png` and decodes it with `decode_terrarium_png`; those
test-only helpers live at the top of `tests/dem_tests.blood`.

## Testing

```sh
blood check .    # ok: check
blood test .     # ok listed=0 picked=17 executed=17 passed=17 failed=0 skipped=0 refused=0
```

`tests/dem_tests.blood` has 17 tests: fixture-driven terrarium decode checks
(flat/ramp/ridge tiles against committed CSV tables), formula/failure-policy
checks on synthetic `png.Image` values, `height_at` bounds, nearest-pixel
sampling table against the Python generator, `tiles_for` tables + cap/ordering/
zoom-clamp/NaN policy, flat-scene closed-form horizon, ridge-scene geometry
(azimuth 90° ridge at +atan(90/1000), north/west flat), full parity tables
from an actual `terrain.mjs` run at the reference eye height, missing-tile/
typed-failure policy, mesh topology + clamping + finite coordinates, and the
README example.

Fixtures under `tests/fixtures/` are generated by `generate_fixtures.py`
(Python, deterministic terrarium PNGs + independent expected tables);
`reference_parity.mjs` drives the real skiesabove `server/terrain.mjs` with a
stubbed `fetch` over local PNGs and writes the `horizon_*_ref.csv` parity
tables and `terrain_parity.json` provenance. See `tests/fixtures/NOTES.md` for
the exact formulas, hashes, and the terrain.mjs sha256
(`c9185ce14798cf9bfdc430a3a993a5416ccddc7c76f3096f1e5eabff671d11df`).
