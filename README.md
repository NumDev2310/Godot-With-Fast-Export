# Godot Engine — With much faster build times for big games

This is a fork of [Godot Engine](https://github.com/godotengine/godot) (`4.9-dev`) focused on **much faster project export and shader baking build times**, drop-in compatible with standard Godot projects and `.pck` formats. The gains in performance for the build system are particularly striking on big games with `10,000+`-asset.

### Highlights & Build-Time Gains

- **`1.5x–1.7x` faster** repeat exports on small and medium 3D projects (such as `godotengine/tps-demo` and `Material Maker`).
- **Up to `16x` faster** warm exports (`155.8s` → `9.5s`) and **`3x` faster** cold exports on `10,000+`-asset 3D projects. For our commercial multi-platform release pipeline for instance, the entire build flow went from **`90 minutes` down to `9 minutes`**.
- **Cross-build `ShaderBaker` reuse & multi-API fix:** Reuses previously baked shaders across builds, automatically invalidates edited `.gdshader` / `.gdshaderinc` dependencies, and fixes missing 3D scene shaders when exporting across graphics APIs (such as Windows `Direct3D 12` followed by Linux `Vulkan`).
- **Multi-core, delta-friendly `.pck` packing:** Parallelizes `.import` preparation and `.pck` file I/O + MD5 hashing across CPU cores, eliminates quadratic UID lookup and CLI log bottlenecks on large asset counts, and outputs deterministic `.pck` archives for smaller patch/CDN deltas.

### Branches

- **`all-4-prs-combined`:** Recommended branch with all four export and `ShaderBaker` improvements integrated together.
- **`pr1-*` through `pr4-*`:** Individual single-commit branches forked directly from upstream `master` (`b729a56c89`) for developers who prefer to cherry-pick specific change.

### Fork status

Unfortunately, the Godot team does not seem to welcome code that was principally coded with AI assistance, so I'll be maintaining the fork here for other big game projects that might benefit from these gains of performance. 
