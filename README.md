# Black Hole — Relativistic Ray Tracer

An interactive, real-time black hole simulation that runs entirely in the browser
(WebGL, no dependencies, no build step). Every pixel traces a photon path through
the curved spacetime of a non-rotating (Schwarzschild) black hole, so gravitational
lensing is computed from the actual camera viewpoint — move the camera anywhere and
the light bending updates correctly.

Open `index.html` in a WebGL-capable browser, or serve the folder:

```sh
python3 -m http.server
# then visit http://localhost:8000
```

## Controls

| Input | Action |
| --- | --- |
| Drag mouse | Look around (full 360°, pitch clamped to ±87°) |
| `W` `A` `S` `D` | Fly forward / left / back / right |
| `Q` / `E` | Descend / ascend |
| Mouse scroll | Zoom (field of view) |
| `Shift` | Fast movement |
| `R` | Reset camera |

## Physics

- **Light bending** — photon trajectories are integrated through the Schwarzschild
  geometry using the Cartesian form of the null geodesic equation

  ```
  d²x/dλ² = -(3/2) rs h² x / r⁵,   h = |x × v| (conserved along each ray)
  ```

  which is equivalent to the standard Binet equation `d²u/dφ² + u = (3/2) rs u²`
  with `u = 1/r`. Integration is RK4 with an adaptive step (`dt ∝ r`), up to 400
  steps per pixel with early termination on capture, escape, or opacity.
- **Black hole shadow** — rays crossing the event horizon at `r = rs` are captured,
  producing the shadow with the correct critical impact parameter `b = 3√3/2 rs`.
- **Accretion disk** — a thin disk in the equatorial plane from the ISCO
  (`r = 3 rs`) out to `12 rs`. Rays crossing the disk plane accumulate emission
  with alpha compositing, so lensed images of the far side of the disk appear
  arched over and under the shadow.
- **Disk temperature** — a Shakura–Sunyaev-like profile
  `T ∝ r^(-3/4) (1 - √(r_in/r))^(1/4)`, peaking near 6 000 K, mapped to color via
  a blackbody (Planckian locus) approximation. Emitted intensity scales as `T⁴`.
- **Relativistic effects** — Keplerian disk motion (`β = √(rs/2r)`) produces
  Doppler beaming: the approaching side is blueshifted and brightened, the
  receding side redshifted and dimmed. Gravitational redshift
  (`√(1 - rs/r)`) is applied on top.
- **Spinning disk** — surface turbulence co-rotates with the local Keplerian
  angular velocity `Ω(r) = √(GM/r³)` (time-lapsed). Two noise phases crossfade so
  differential rotation cannot wind the pattern up indefinitely.
- **Starfield** — procedural stars on the celestial sphere, sampled along each
  ray's asymptotic escape direction.

Simulation units: `rs = 1`, `c = 1`, `GM = 0.5`. Rendering resolution is capped at
1600 px wide for performance; the ray marcher is fill-rate bound.
