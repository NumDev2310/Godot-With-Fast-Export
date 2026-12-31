# Godot Engine — Fast Export & ShaderBaker Fork

This is a fork of [Godot Engine](https://github.com/godotengine/godot) focused on **much faster project export and shader baking build times** for **Godot 4.8 Stable** and **4.9-dev**, drop-in compatible with standard Godot projects and `.pck` files.

### Highlights & Build-Time Gains

- **`1.5x–1.7x` faster** repeat exports on small and medium 3D projects (such as `godotengine/tps-demo` and `Material Maker`).
- **Up to `16x` faster** warm exports (`155.8s` → `9.5s`) and **`3x` faster** cold exports on `10,000+`-asset 3D projects—cutting a multi-platform release pipeline from **`90 minutes` down to `9 minutes`**.
- **Cross-build `ShaderBaker` reuse & multi-API fix:** Reuses previously baked shaders across builds, automatically invalidates edited shaders, and fixes missing 3D scene shaders when exporting across graphics APIs (such as Windows `Direct3D 12` followed by Linux `Vulkan`).
- **Multi-core, delta-friendly `.pck` packing:** Parallelizes `.import` preparation and `.pck` file I/O + hashing across CPU cores, removes large-project export bottlenecks, and produces deterministic `.pck` archives for smaller patch/CDN updates.

### Branches

- **[`4.8-all-prs-combined`](https://github.com/NumDev2310/godot/tree/4.8-all-prs-combined) *(Recommended — Godot 4.8 Stable)*:** All four export and `ShaderBaker` improvements on official `4.8-stable`—compatible out of the box with official `4.8.stable` export templates from [godotengine.org](https://godotengine.org/download).
- **[`all-4-prs-combined`](https://github.com/NumDev2310/godot/tree/all-4-prs-combined) *(Godot 4.9-dev)*:** The same four improvements on upstream `master` (`4.9-dev`), alongside individual single-commit branches (`pr1-*` through `pr4-*`; see [`godot-proposals#15970`](https://github.com/godotengine/godot-proposals/issues/15970) for benchmarks and details).

---

# Godot Engine

<p align="center">
  <a href="https://godotengine.org">
    <img src="misc/logo/logo_outlined.svg" width="400" alt="Godot Engine logo">
  </a>
</p>

## 2D and 3D cross-platform game engine

**[Godot Engine](https://godotengine.org) is a feature-packed, cross-platform
game engine to create 2D and 3D games from a unified interface.** It provides a
comprehensive set of [common tools](https://godotengine.org/features), so that
users can focus on making games without having to reinvent the wheel. Games can
be exported with one click to a number of platforms, including the major desktop
platforms (Linux, macOS, Windows), mobile platforms (Android, iOS), as well as
Web-based platforms and [consoles](https://godotengine.org/consoles).

## Free, open source and community-driven

Godot is completely free and open source under the very permissive [MIT license](https://godotengine.org/license).
No strings attached, no royalties, nothing. The users' games are theirs, down
to the last line of engine code. Godot's development is fully independent and
community-driven, empowering users to help shape their engine to match their
expectations. It is supported by the [Godot Foundation](https://godot.foundation/)
not-for-profit.

Before being open sourced in [February 2014](https://github.com/godotengine/godot/commit/0b806ee0fc9097fa7bda7ac0109191c9c5e0a1ac),
Godot had been developed by [Juan Linietsky](https://github.com/reduz) and
[Ariel Manzur](https://github.com/punto-) for several years as an in-house
engine, used to publish several work-for-hire titles.

![Screenshot of a 3D scene in the Godot Engine editor](https://raw.githubusercontent.com/godotengine/godot-design/master/screenshots/editor_tps_demo_1920x1080.jpg)

## Getting the engine

### Binary downloads

Official binaries for the Godot editor and the export templates can be found
[on the Godot website](https://godotengine.org/download).

### Compiling from source

[See the official docs](https://docs.godotengine.org/en/latest/engine_details/development/compiling)
for compilation instructions for every supported platform.

## Community and contributing

Godot is not only an engine but an ever-growing community of users and engine
developers. The main community channels are listed [on the homepage](https://godotengine.org/community).

The best way to get in touch with the core engine developers is to join the
[Godot Contributors Chat](https://chat.godotengine.org).

To get started contributing to the project, see the [contributing guide](CONTRIBUTING.md).
This document also includes guidelines for reporting bugs.

## Documentation and demos

The official documentation is hosted on [Read the Docs](https://docs.godotengine.org).
It is maintained by the Godot community in its own [GitHub repository](https://github.com/godotengine/godot-docs).

The [class reference](https://docs.godotengine.org/en/latest/classes/)
is also accessible from the Godot editor.

We also maintain official demos in their own [GitHub repository](https://github.com/godotengine/godot-demo-projects)
as well as the [Asset Store](https://store.godotengine.org/).

There are also a number of other
[learning resources](https://docs.godotengine.org/en/latest/community/tutorials.html)
provided by the community, such as text and video tutorials, demos, etc.
Consult the [community channels](https://godotengine.org/community)
for more information.

[![Code Triagers Badge](https://www.codetriage.com/godotengine/godot/badges/users.svg)](https://www.codetriage.com/godotengine/godot)
[![Translate on Weblate](https://hosted.weblate.org/widgets/godot-engine/-/godot/svg-badge.svg)](https://hosted.weblate.org/engage/godot-engine/?utm_source=widget)
