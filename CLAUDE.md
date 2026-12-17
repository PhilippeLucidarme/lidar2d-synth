# lidar2d-synth

Generate synthetic 2D LiDAR scans, with ground-truth robot poses, at the scale needed for machine-learning experiments.

## Research goal

Learn to estimate a robot's **exact global pose (x, y, θ) from a single LiDAR scan**, and study whether and when the model reaches **grokking** on this problem. The axes to study:

- **Training duration**: how long until generalization appears, if it does.
- **Noise robustness**: sensor noise levels.
- **Sensor variety**: different LiDAR models (range, angular resolution, field of view, and so on).
- **Environment changes**: map modifications and moving objects.

The data generator must make each of these axes easy to vary on its own, so experiments can isolate them.

## Requirements

### Maps
- Maps are **SVG files** built only from simple shapes: lines first, then possibly rectangles and circles. No arbitrary paths or raster images.
- Map size varies, and there can be several maps.
- **Scale:** the SVG root element carries a `data-meters-per-unit` attribute. Never infer scale from the image size.
- **World frame:** origin at the bottom-left, x to the right, y up, θ in radians counter-clockwise from +x, wrapped to [-π, π]. SVG is y-down, so y is flipped when a map is loaded. This flip must have a dedicated test.

### LiDAR sensors
- Sensor specs live in **config files**, one per sensor model, not in code.

### Moving objects
- Moving objects (dynamic obstacles) can be added to the map: circles (people, radius 0.2–0.3 m) and rectangles (carts, boxes), placed randomly in free space and never overlapping the robot.
- The model sees one scan at a time, so only the object positions at scan time matter: objects are re-placed for every scan. Speeds and trajectories are only needed if scan sequences are added later.
- **Control setting:** object density, in objects per m² of free space. Experiments sweep this value.
- **Per-scan measures**, stored with each scan:
  - `dyn_beams` (main): fraction of beams whose first hit is a moving object. It measures what the sensor actually sees; occluded objects count as zero. Recorded during ray casting.
  - `dyn_range` (optional): mean absolute range difference between the scan with and without moving objects. This needs a second ray cast, so it is behind a flag.
- **Map changes** (a wall moved, a door closed) are a separate axis from moving objects: measured as the fraction of map shapes changed or removed compared with the base map.

### Outputs
- Generate data in **very large volumes**: generation must be fast and reproducible (seeded) and must write a compact on-disk format.
- Every scan is stored with its ground-truth pose and enough metadata (map, sensor config, noise settings, seed) to regenerate it.
- **Data format:** one folder per dataset (one set of maps, one sensor config, one noise setting), split into shards of about 100k scans:

  ```
  datasets/<name>/
    manifest.json        # sensor config, map list, noise params, generator version, base seed
    shard_00000/
      ranges.npy         # uint16, (N, n_beams), millimeters, 0 = no return
      poses.npy          # float32, (N, 3): x [m], y [m], theta [rad]
      map_id.npy         # uint16, (N,)
      seed.npy           # uint64, (N,): regenerates the scan exactly
      dyn_beams.npy      # float16, (N,)
      dyn_range.npy      # float16, (N,), optional
  ```

  - Use plain uncompressed `.npy`, not `.npz`: it can be memory-mapped by data loaders and parsed easily by the browser viewer.
  - Store ranges as uint16 millimeters (1 mm resolution up to 65.5 m), not float16, which loses about 1.5 cm at 30 m.
  - For scale: a 1081-beam scan is about 2.2 KB, so 10M scans is about 22 GB.

### Verification (mandatory)
- The outputs **must be checkable**. Provide a **browser-based viewer** that shows a map, the robot pose and its scan rays/points, so the generated data can be inspected visually.
- Add automated tests for geometry (ray casting against each shape type) and for the pose/frame conventions.

### Future
- An online generator may later be added to the author's website to share the work. Keep the core generation logic separable from the CLI and file I/O so it can be reused there (for example, ported or run in the browser).

## Tech notes

- **Generator: Python** with NumPy, and Numba for the ray-casting inner loop (target: thousands of scans per second per core). Keep the ray caster expressible as tensor operations so it can later run on the GPU in PyTorch and generate scans on the fly during training.
- **Viewer: TypeScript or plain JavaScript** with Canvas/SVG. No build step at first: static files served with `python -m http.server`, reading `.npy` shards directly.
- **Online generator (later):** port the ray caster to TypeScript (about 200 lines, shared with the viewer). Keep reference scans as test fixtures and check that the Python and TypeScript ray casters produce identical output on them. Consider a Rust core (PyO3 + WebAssembly) only if Numba proves too slow or keeping the two ray casters in sync becomes a burden.
- License: MIT.
- No code exists yet. Update this file with the build, test and run commands and the repo layout as they are decided.
