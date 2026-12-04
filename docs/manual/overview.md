---
title: Overview
section: guide
order: 0
---

tmath is the math a real-time 3D program needs on top of
[glm](https://github.com/g-truc/glm). glm stays the vocabulary
(`glm::vec3`, `glm::mat4`, `glm::quat`); tmath adds the rules every use of
it follows and the functions built on them.

```cpp
#include "tmath/tmath.h"

const glm::mat4 proj = tmath::Perspective(tmath::DegreesToRadians(60.0f), 16.0f / 9.0f, 0.1f, 1000.0f);
const float viewDepth = tmath::LinearizeDepth(storedDepth, 0.1f, 1000.0f);

const tmath::Ray ray{ origin, direction };
if (const auto t = tmath::RayPlane(ray, point, normal))
    hit = ray.At(*t);

tmath::RandomStream random(1234);         // the same sequence on every platform
const glm::vec3 dir = random.UnitVector();
```

## The conventions

Written down in `Conventions.h` and checked at compile time where the
compiler can check them:

- **Right-handed**, cameras look down -Z, **+Y up**.
- **Radians** in the API; degrees only in serialized and user-facing
  values, converted with `Angle.h`.
- **Clip depth is [0, 1]** (Vulkan's). `GLM_FORCE_DEPTH_ZERO_TO_ONE` must be
  defined for every translation unit that uses glm; tmath's build defines it
  publicly, and `Conventions.h` refuses to compile without it.
- **Colour is linear RGB**; sRGB is an edge encoding (`Colour.h`).
- **Determinism:** the arithmetic-only functions are bit-stable across
  platforms and compilers given no FMA contraction (tmath compiles with
  `-ffp-contract=off`); functions that call `sin`, `cos`, `pow` and the
  like follow the platform's libm.

## The headers

`tmath/tmath.h` includes every header; include the one you need where
compile time matters.

| Header | Holds |
|---|---|
| `Conventions.h` | the conventions and their compile-time checks |
| `Constants.h` | the math constants, in float and double |
| `Scalar.h` | the scalar helpers |
| `Angle.h` | the degree and radian conversions |
| `Geometry.h` | the primitives: [[type:tmath::Ray]], [[type:tmath::Plane]], [[type:tmath::AABB]], [[type:tmath::Sphere]], [[type:tmath::Frustum]] |
| `Intersect.h` | the intersection tests between the primitives |
| `Transform.h` | the Euler convention, TRS composition and decomposition, [[type:tmath::TRS]] |
| `WorldTransform.h` | [[type:tmath::WorldTransform]]: a double position and a float basis |
| `Projection.h` | the projection and view builders, depth linearisation |
| `Colour.h` | sRGB, luminance, blackbody and HSV |
| `Sampling.h` | low-discrepancy sequences and the standard warps |
| `SphericalHarmonics.h` | order-2 spherical harmonics and the cube-map texel solid angle |
| `RandomStream.h` | [[type:tmath::RandomStream]]: seeded random numbers, the same on every platform |
