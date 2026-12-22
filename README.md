# Compact Objects — Relativistic Ray Tracer

An interactive, real-time simulation of a black hole and a neutron star, running
entirely in the browser (WebGL, no dependencies, no build step). Every pixel traces
a photon path through the curved spacetime of a Schwarzschild geometry, so
gravitational lensing is computed from the actual camera viewpoint — move the
camera anywhere and the light bending updates correctly.

Open `index.html` in a WebGL-capable browser, or serve the folder:

```sh
python3 -m http.server
# then visit http://localhost:8000
```

## Controls

| Input | Action |
| --- | --- |
| `1` / `2` | Switch scenario: black hole / neutron star (resets the view) |
| Drag mouse | Look around, **inverted** on both axes (full 360°) |
| `W` `A` `S` `D` | Fly forward / left / back / right |
| `Q` / `E` | Descend / ascend |
| Mouse scroll | Zoom (field of view) |
| `[` / `]` | Slower / faster pulsar spin (period 0.1–30 s, shown in the overlay) |
| `Shift` | Fast movement |
| `R` | Reset camera for the current scenario |

## Physics

Shared by both scenarios: photon trajectories are integrated through the
Schwarzschild geometry using the Cartesian form of the null geodesic equation

```
d²x/dλ² = -(3/2) rs h² x / r⁵,   h = |x × v| (conserved along each ray)
```

which is equivalent to the standard Binet equation `d²u/dφ² + u = (3/2) rs u²`
with `u = 1/r`. Integration is RK4 with an adaptive step (`dt ∝ r`), up to 500
steps per pixel with early termination on capture, escape, or opacity.
Simulation units: `rs = 1`, `c = 1`, `GM = 0.5`.

### Scenario 1 — black hole

- Rays crossing the event horizon at `r = rs` are captured, producing the shadow
  with the correct critical impact parameter `b = 3√3/2 rs ≈ 2.598 rs`.
- A thin accretion disk in the equatorial plane from the ISCO (`r = 3 rs`) out to
  `12 rs`. Rays crossing the disk plane accumulate emission with alpha
  compositing, so lensed images of the far side of the disk appear arched over
  and under the shadow.
- Disk temperature follows a Shakura–Sunyaev-like profile
  `T ∝ r^(-3/4) (1 - √(r_in/r))^(1/4)`, mapped to color via a blackbody
  (Planckian locus) approximation; emitted intensity scales as `T⁴`.
- Keplerian disk motion (`β = √(rs/2r)`) produces Doppler beaming: the
  approaching side is blueshifted and brightened, the receding side redshifted
  and dimmed. Gravitational redshift `√(1 - rs/r)` is applied on top.
- Surface turbulence co-rotates with the local Keplerian angular velocity
  `Ω(r) = √(GM/r³)` (time-lapsed). Two noise phases crossfade so differential
  rotation cannot wind the pattern up indefinitely.

### Scenario 2 — neutron star

- A solid surface at `R = 2.4 rs` (≈ 10 km radius for a 1.4 solar-mass star).
  Since `R` lies outside the photon sphere (`1.5 rs`), grazing rays bend around
  the star and strike its surface: the star appears larger than its geometric
  radius, with apparent impact parameter `R / √(1 - rs/R) ≈ 3.142 rs`, and the
  far side of the surface is wrapped into view. There is no black shadow.
- The surface emits as a blackbody with gravitational redshift
  `√(1 - rs/R)` and mild limb darkening. Two hot polar caps co-rotate with the
  magnetic axis, which is tilted 25° from the spin axis.
- Volumetric radiation jets along `±` the magnetic axis are accumulated along
  each ray inside the integration loop, so the jets are genuinely three
  dimensional and are lensed like everything else. The lighthouse sweep is
  driven by a CPU-supplied spin phase whose period the user can adjust with
  `[` and `]`.

### Starfield

Procedural stars on the celestial sphere, sampled along each ray's asymptotic
escape direction.

## Verification

- The integrator was checked numerically against analytic Schwarzschild strong-field
  results (same RK4 scheme, bisection on impact parameter):
  black-hole capture `b = 2.598294 rs` vs analytic `2.598076 rs` (0.008% error);
  neutron-star surface `b = 3.142374 rs` vs analytic `3.142338 rs` (0.001% error).
- Both scenarios were render-tested in headless Chromium (SwiftShader WebGL):
  shaders compile with no page errors and `gl.getError()` returns 0; screenshots
  confirm the shadow and lensed disk, the neutron star's lensed apparent size,
  and the rotating hot spots and jets. Controls were exercised via automated
  input (scenario keys, period keys, drag, scroll, WASD).

Rendering resolution is capped at 1600 px wide for performance; the ray marcher
is fill-rate bound.
