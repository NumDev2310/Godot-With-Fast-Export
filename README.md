# Godot Engine — With much faster build times for big games

This is a fork of [Godot Engine](https://github.com/godotengine/godot) (**Godot 4.8 Stable** and `4.9-dev`) focused on **much faster project export and shader baking build times**, drop-in compatible with standard Godot projects and `.pck` formats. The gains in performance for the build system are particularly striking on big games with `10,000+` assets: up to 16x faster. Importantly, this fork does not change the final exported packages; it simply fixes a few bugs that are at the root of the slow building times of Godot, optimizes the delta-friendliness of `.pck` files, and parallelizes the building process so that you get your exports quicker.

### Highlights & Build-Time Gains

- **`1.5x–1.7x` faster** repeat exports on small and medium 3D projects (such as `godotengine/tps-demo` and `Material Maker`).
- **Up to `16x` faster** warm exports (`155.8s` → `9.5s`) and **`3x` faster** cold exports on `10,000+`-asset 3D projects. For our commercial multi-platform release pipeline for instance, the entire build flow went from **`90 minutes` down to `9 minutes`**.
- **Cross-build `ShaderBaker` reuse & multi-API fix:** Reuses previously baked shaders across builds, automatically invalidates edited `.gdshader` / `.gdshaderinc` dependencies, and fixes missing 3D scene shaders when exporting across graphics APIs (such as Windows `Direct3D 12` followed by Linux `Vulkan`).
- **Multi-core, delta-friendly `.pck` packing:** Parallelizes `.import` preparation and `.pck` file I/O + MD5 hashing across CPU cores, eliminates quadratic UID lookup and CLI log bottlenecks on large asset counts, and outputs deterministic `.pck` archives for smaller patch/CDN deltas.

| Project | Export Scenario | Regular Godot | Godot-With-Fast-Export | Speedup & Correctness Impact |
| :--- | :--- | :---: | :---: | :--- |
| **`godotengine/tps-demo`** | Win Warm (`d3d12`) | `9.46s` | **`5.68s`** | **`1.67x faster`** |
| **`godotengine/tps-demo`** | Linux Warm (`vulkan`) | `7.65s` *(6/90 scene shaders)* | **`5.68s`** *(90/90 scene shaders)* | **`1.35x faster`** + fixes `84` missing Vulkan scene groups |
| **`RodZill4/material-maker`** | Win Warm (`d3d12`) | `13.28s` | **`8.94s`** | **`1.49x faster`** |
| **`RodZill4/material-maker`** | Linux Warm (`vulkan`) | `10.41s` *(6/30 scene shaders)* | **`8.87s`** *(30/30 scene shaders)* | **`1.17x faster`** + fixes `24` missing Vulkan scene groups |
| **`scale-12k`** (`22,405` entries) | Win Cold (`d3d12`) | `390.56s` | **`129.96s`** | **`3.01x faster`** |
| **`scale-12k`** (`22,405` entries) | Win Warm (`d3d12`) | `155.83s` | **`9.46s`** | **`16.47x faster`** (`11,095` res + `146` shader groups reused) |
| **`scale-12k`** (`22,405` entries) | Linux After Win (`vulkan`) | `146.82s` *(6/72 scene shaders)* | **`14.27s`** *(72/72 scene shaders)* | **`10.29x faster`** + fixes `66` missing Vulkan scene groups |
| **`scale-12k`** (`22,405` entries) | Linux Warm (`vulkan`) | `155.68s` *(6/72 scene shaders)* | **`9.38s`** *(72/72 scene shaders)* | **`16.60x faster`** |

* scale-12k is a simple benchmark project that demonstrates the weaknesses of Godot for asset-heavy games. You can download the generator script [here](https://github.com/user-attachments/files/37047741/generate_scale_project.py).

### Branches

- **[`4.8-all-prs-combined`](https://github.com/NumDev2310/Godot-With-Fast-Export/tree/4.8-all-prs-combined) *(Recommended — Godot 4.8 Stable)*:** All four export and `ShaderBaker` improvements on official `4.8-stable`—compatible out of the box with official `4.8.stable` export templates from [godotengine.org](https://godotengine.org/download).
- **[`4.9-dev-all-prs-combined`](https://github.com/NumDev2310/Godot-With-Fast-Export/tree/4.9-dev-all-prs-combined) *(Godot 4.9-dev)*:** All four export and `ShaderBaker` improvements integrated together on `4.9-dev` (`master`).
- **`pr1-*` through `pr4-*`:** Individual single-commit branches forked directly from upstream `master` (`b729a56c89`) for developers who prefer to cherry-pick specific changes.

### Fork status

Unfortunately, the Godot team does not seem to welcome code that was principally coded with AI assistance; they have chosen not to integrate these optimizations in [Proposal 127063](https://github.com/godotengine/godot/pull/127063), so I'll be maintaining the fork here for other big game projects that might benefit from these gains of performance. 
