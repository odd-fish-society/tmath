# Changelog

Each release is an annotated tag (`v0.x.0`, or `v0.x.y` for a release of
fixes only) whose message is the entry below. Versions before 1.0 may change
the API; every entry says what callers need to change.

## 0.2.1

Docs with Lantern. Existing callers don't need to change.

- The docs are built with Lantern: `docs.cluau` declares them, an overview
  is the manual page (`docs/manual/`), the API pages come from the public
  headers, each release publishes the site to GitHub Pages and attaches its
  database, and CI runs `lantern check`.

## 0.2.0

tmath builds with Kiln. Existing callers don't need to change.

- tmath builds with [Kiln](https://github.com/odd-fish-society/kiln) 0.4 or
  later (`kiln build tmath_tests`), which fetches glm and hamr at their pins
  into the checkout's `.kiln/` folder. The `tmath` plugin's `tmath` module is
  the library; the suite is the `tmath_tests` plugin and target. A Kiln 0.5.1
  workspace can include tmath's, and a glm or hamr plugin it already has is
  used instead of tmath's wrappers. The CMake build stays, at the same pins;
  its examples build in `build-cmake/`, because `build/` holds the Kiln
  targets.
- The suite's test library is hamr 0.2.1.
- `TRS::FromMatrix` initialises its per-column flags, which GCC warned may be
  read uninitialised (they never were).
- tmath is under the Odd Fish Society License.

## 0.1.0

The first release: the math library TinyEngine has used since 2026-11, as a
library of its own.

- `Conventions.h`: right-handed, +Y up, radians, [0, 1] clip depth, linear
  colour; the compile-time checks.
- `Constants.h`, `Scalar.h`, `Angle.h`.
- `Geometry.h` (ray, plane, AABB, sphere, frustum) and `Intersect.h`.
- `Transform.h` (the Euler convention, TRS compose/decompose),
  `WorldTransform.h` (a double position and a float basis, for large
  worlds) and `Projection.h` (perspective, orthographic, reverse Z,
  `LinearizeDepth`, `LookAt`).
- `Colour.h` (exact and fast sRGB, luminance, HSV, blackbody),
  `Sampling.h` (low-discrepancy sequences, sphere and disc warps) and
  `SphericalHarmonics.h` (order-2 SH, irradiance, texel solid angle).
- `RandomStream.h`: xoshiro256** seeded by splitmix64, the same numbers on
  every platform and compiler.
