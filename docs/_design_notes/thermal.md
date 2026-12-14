# Thermal surface emitter: design plan

Paths without prefix are relative to the Mitsuba submodule root
(`ext/mitsuba`); paths prefixed with `eradiate:` are relative to the Eradiate
repository root.

## Goal

Add thermal emission from surfaces to Eradiate:
L_e(x, ω_o) = ε(x, ω_o) · B(λ, T(x)). Requirements:

- T(x) comes from a spatially varying temperature field in world space.
- ε is derived from the BSDF of the emitting surface.
- One emitter covers a list of shapes and instances. Instanced canopies
  (`InstancedCanopyElement`) are the main target.

## Core design: reverse the shape/emitter hierarchy

The emitter takes the shapes and instances it covers as children. It then
attaches itself to each surface: top-level shapes directly, instanced ones
through `instance → shapegroup → shapes()`.

This works with instancing for four reasons:

- **The emitter is found on ray hits.** A hit on an instance sets `si.shape`
  to the inner shape (`src/render/shapegroup.cpp:124`), so
  `si.emitter(scene)` returns the single emitter. `si.instance` identifies the
  instance (`src/shapes/instance.cpp:241`).
- **The temperature field can be queried directly.** `si.p` is already in
  world space, transformed by `Instance::compute_surface_interaction`.
- **The MIS pdf works without knowing the instance.** Uniform-area sampling
  over the union of surfaces gives a constant density of 1/A_total, so
  `pdf_direction` does not need the instance, which `DirectionSample` does not
  carry (`include/mitsuba/render/records.h:200`).
- **The integrators need no changes.** `path`, `volpath` and `eovolpath`
  (`src/eradiate_plugins/integrators/eovolpath.cpp:681-692`) all use
  `si.emitter(scene)`, `pdf_emitter_direction` and `sample_emitter_direction`.
  The `hide_emitters` logic (`eovolpath.cpp:665`) and
  `Integrator::skip_area_emitters` (`src/render/integrator.cpp:116`) test
  `shape->emitter()` on the inner shape, so they also work unchanged.

In JIT variants, `shape->emitter()` is a `DRJIT_CALL_GETTER` that reads
`m_emitter` while the kernel is being traced. The emitter is attached at scene
load, before any kernel is traced, so the attachment is visible.

## Phase 1: kernel fork changes (marked `#ERADIATE_CHANGE`)

1. **Add `Shape::set_emitter(Emitter*)`.** It throws if the shape already has
   an emitter. `m_emitter` is currently protected and only set in the
   constructor (`src/render/shape.cpp:23`).
2. **Prevent duplicate entries in `Scene::m_emitters`.** `src/render/scene.cpp:53`
   appends `shape->emitter()` once per top-level emitting shape. Deduplicate
   there, or skip emitters that are registered at top level. The pmf from
   `sample_emitter` is only correct if the emitter appears exactly once.
3. **Check parameter traversal.** `Shape::traverse` lists the emitter under
   every shape (`src/render/shape.cpp:375`). Confirm that `mi.traverse` exposes
   the emitter's parameters once, or that updating one key propagates;
   otherwise, skip the emitter in traversal for these shapes.

The `src/render/shapegroup.cpp:24` check ("Instancing of emitters is not
supported") stays as it is. Shapegroups are built before the emitter, so
attaching afterwards does not trigger it.

## Phase 2: `thermal` emitter plugin

Location: `src/eradiate_plugins/emitters/thermal.cpp`.

### Parameters

| Name          | Type                                          | Notes                                                                                                                         |
|---------------|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| shapes        | children (`ref` to shape or instance ids)     | The surfaces covered by the emitter.                                                                                          |
| `temperature` | `Volume` (`gridvolume`, world `to_world`)     | T(x) in K.                                                                                                                    |
| `wavelength`  | float                                         | Mono variants only (`Wavelength` is empty there). Updated at each spectral point by Eradiate. Spectral variants use `si.wavelengths`. |
| `emissivity`  | float or table                                | Defaults to 1. See phase 4.                                                                                                   |

### Flags and registration

- Do not set `EmitterFlags::Surface`. Declare the emitter at top level, so the
  scene adds it exactly once (`src/render/scene.cpp:77`).
- Combine this with fork change 2.

### Construction

1. Resolve each child:
   - top-level shape → one piece with the identity transform;
   - instance → one piece per inner shape, carrying the instance's `to_world`.
2. Reject instance transforms that are not similarities (rotation, uniform
   scale, translation). For other transforms, the area Jacobian depends on the
   surface normal, so uniform sampling on the inner shape is not uniform in
   world space.
3. Call `set_emitter(this)` on every surface.
4. Store raw `Shape*` pointers, not `ref<>`. The shape already holds a `ref`
   to the emitter, so a `ref` back would create a reference cycle and leak
   memory. The scene and shapegroups own the shapes.
5. Build a `DiscreteDistribution` over the pieces, weighted by world area
   (s² · A_inner for an instance with scale s), and record A_total.
6. Build a lookup, indexed by registry ID, that says which instances are
   listed. Instances of the same shapegroup that are not listed also resolve
   to this emitter on a hit.

### Methods

- **`eval(si)`**
  - Return 0 if `si.instance` is not in the list (when it is non-null).
  - Compute T = temperature.eval(si.p) and B(λ, T), then multiply by ε(si).
  - Handle the cosine check per side. Two-sided leaves must emit from both
    faces. Check the normal orientation for mirrored instances (negative
    determinant).
- **`sample_position` / `sample_direction`**
  1. Pick a piece.
  2. Call the inner shape's `sample_position`.
  3. Transform p and n by the piece's `to_world`. The pdf is 1/A_total.
  4. In `sample_direction`, set `si.wi = si.to_local(-ds.d)` before evaluating
     ε. The interaction built from a position sample has `wi(0)`
     (`include/mitsuba/render/interaction.h:249`).
- **`pdf_direction`**: dist² / (A_total · |cos θ|).
- **`sample_ray`**: uniform position sampling, cosine-weighted direction,
  weight multiplied by ε(ω).
- **`set_shape`**: no-op, so `Shape::initialize`
  (`src/render/shape.cpp:423`) cannot overwrite the emitter's shape pointer.
- **`parameters_changed({"parent"})`**: may be called by any of the attached
  shapes (`src/render/shape.cpp:400`). Rebuild the area distribution.
- **`sampling_weight`**: stays uniform in this version.

### Numerical precision

- Evaluate Planck as B = c₁λ⁻⁵ · e⁻ˣ / (−expm1(−x)), with x = c₂/(λT). The
  textbook form overflows in single precision when x > 88.7 (for example
  λ = 0.4 µm, T = 250 K gives x ≈ 144).
- Clamp ε to [0, 1].

## Phase 3: Eradiate Python layer

1. **New scene element, e.g. `ThermalEmission`.** It holds the ids of the
   shapes or canopy elements and a temperature field, and its template emits
   the kernel dict with `{"type": "ref", "id": ...}` children.
2. **Temperature field.** Use the existing `gridvolume` helpers
   (`eradiate:src/eradiate/kernel/gridvolume.py`, `make_volume_grid`).
3. **Wavelength parameter in mono.** Expose it as a `SceneParameter` with
   `KernelSceneParameterFlags.SPECTRAL` and `func=lambda ctx: ctx.si.w`,
   following the pattern in `eradiate:src/eradiate/scenes/spectra/_uniform.py:105`.
4. **Experiments.** Wire the element into the canopy experiments
   (`CanopyExperiment`, `CanopyAtmosphereExperiment`), which own
   `InstancedCanopyElement`.

## Phase 4: emissivity

From simplest to most general:

1. **Scalar or table input:** ε given by the user. This is the first
   deliverable.
2. **Lambertian fast path:** ε = 1 − ρ from `bsdf->eval_diffuse_reflectance`.
   Only implemented by a few upstream BSDFs (diffuse, plastic, principled...),
   none of the Eradiate BSDFs.
3. **Precomputed ε(cos θ_o) per BSDF:** ε = 1 − ρ_dh, with
   ρ_dh(ω_o) = ∫ f_r(ω_i, ω_o) cos θ_i dω_i integrated by quadrature at
   construction or in Python. This option is needed for RPV, RTLS, Hapke and
   the ocean BSDFs.

A one-sample Monte Carlo estimate of ρ_dh (via `bsdf->sample`) is unbiased but
needs a random sample, which `Emitter::eval` does not receive; it was rejected
for that reason.

Limits common to these options:

- **Transmissive surfaces:** use ε = 1 − ρ − τ. Leaves need τ from the
  bilambertian BSDF.
- **Different BSDFs per surface:** ε must be stored per BSDF, not per emitter,
  and looked up from the hit shape (`si.shape->bsdf()`) or the sampled piece.
- **Differentiation:** with option 3, ε does not follow BSDF parameter
  gradients.

## Phase 5: tests

- **Furnace test:** an isothermal enclosure with ε = 1 must give L = B(T)
  everywhere. This checks the pdf and the unbiasedness of MIS.
- **Instanced vs flattened:** render a scene once with instances and once with
  the instances flattened into top-level shapes. The results must agree within
  Monte Carlo noise.
- **Partially listed shapegroup:** instances that are not listed must
  contribute 0.
- **Rejection tests:** a non-similarity transform and a shape that already has
  an emitter must both throw.
- **Planck function:** check the values against reference values in single
  and double precision, including the overflow regime (x > 88.7).
- **Integrators:** run the tests with `path`, `volpath` and `eovolpath`.

## Open questions

1. **Importance sampling by emitted power.** With uniform-area sampling,
   variance is high when the temperature field has hot spots (B grows
   exponentially with T in the Wien regime). Options:
   - add an `instance` field to `DirectionSample` (fork change touching every
     integrator that builds one);
   - use weights that depend on position only, e.g. per temperature-grid cell,
     so the pdf can be evaluated from `ds.p`;
   - accept the variance in the first version.
2. **Polarised variants.** Kirchhoff emission is polarised. The first version
   depolarises it; is that acceptable?
3. **JIT getter timing.** Check that `shape->emitter()` behaves correctly with
   frozen functions and kernels recorded before the emitter is attached.
4. **Deprecated piecewise volpath.** Not checked; drop support or verify it.

## Status

Not prototyped. Fork changes 2 and 3 and the load-order assumption behind
skipping the `src/render/shapegroup.cpp:24` check are the parts most likely to
need adjusting in practice.
