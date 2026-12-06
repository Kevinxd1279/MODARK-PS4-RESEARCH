# MODARK — PS4 Research Lab

Independent PS4-class performance research using original, reproducible workloads. This repository does **not** contain Rockstar code/assets and is not a GTA VI port.

## First milestone: portable CPU baseline

Requirements: CMake 3.20+ and a C++17 compiler.

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
./build/modark_benchmark
```

Pass an optional positive iteration count, for example `./build/modark_benchmark 10000000`.

## Target hardware (owner-reported)

- PS4 Slim CUH-2216A, European model
- Firmware 14.02
- Original 500 GB HDD
- AMD Jaguar 8-core CPU; AMD GCN GPU (~1.84 TFLOPS); 8 GB GDDR5
- Development PC: Ryzen 5 4600H, GTX 1650 4 GB, 16 GB RAM

## Reality check

Lowering textures, NPC density or resolution alone does not turn a game into a native PS4 build. A real port generally requires source code, engine/platform support, platform-specific integration, optimization and testing. This project measures original workloads; it cannot establish that GTA VI itself will run on PS4.

## Layout

- `src/` — benchmark implementation
- `include/` — headers
- `docs/` — project notes

No PS4 executable or package has been produced at this stage.
