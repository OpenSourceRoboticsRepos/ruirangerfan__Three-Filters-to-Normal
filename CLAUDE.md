# CLAUDE.md

## What this is

Three-Filters-to-Normal (3F2N; Fan, Wang, Xue, Huang, Wang, Liu, Pitas, "Three-Filters-to-Normal: An Accurate and
Ultrafast Surface Normal Estimator", RA-L 2021 / ICRA'21). Geometry-based surface normal estimator for organised
range data (depth images): nx, ny come from convolving the inverse depth (disparity) with an image-gradient kernel
(finite difference "FD", Sobel, Scharr, Prewitt) scaled by fx, fy; nz is then estimated from the 8 neighbours'
(X, Y, Z) differences and combined with a mean or median filter ("FD-Mean" / "FD-Median"). No learning.

## Layout

- `matlab_code/demo.m` - reference implementation + evaluation (e_A, e_P) on `matlab_code/torusknot/`
  (`params.txt` = fx fy cx cy nframes; `depth/000001.bin` 640x480 float32, background Z = 1;
  `normal/000001.png` 16-bit ground truth, n = v/65535*2-1). Helper functions sit at the end of the script and the
  demo ends with figure windows.
- `c_code/` - C++17 library (`include/tftn/tftn.{h,cpp}`, AVX2/FMA via `ThirdParty/VCL`, `sse_mathfun.h`):
  `TFTN(range_image CV_32FC3, K, TFTN_METHOD, &out)`. Methods: `R_MEANS_4_8` / `R_MEDIAN_STABLE_4_8` = FD-Mean /
  FD-Median (FD kernel on 8-neighbourhood), `R_MEANS_4`, `R_MEDIAN_4`, `R_MEANS_8` / `R_MEDIAN_*_8` (Sobel kernel),
  `R_{MEANS,MEDIAN}_{SOBEL,SCHARR,PREWITT}`. `CMakeLists.txt` builds `tftn_static` plus OpenEXR readers
  (`readexr.cpp`, needs OpenEXR) and uses `-march=native`. `example/demo.cpp` is not in the CMake build and does not
  compile as is (undeclared `range_image`, `result`, `output`); `CmakeExample/` uses an installed TFTN + EXR file.
  `data/android/` - a second 640x480 frame with ground truth.
- `cuda_code/` - CUDA version (`src/main.cu`, texture references; not built here).
- `3f2n-paper.pdf` - the paper.

## Build / run (upstream)

```bash
mkdir c_code/build && cd c_code/build && cmake .. && make     # library only
# MATLAB: cd matlab_code && run demo.m
```

## Docker (replication)

- `Dockerfile` (`ubuntu:22.04`, apt OpenCV 4.5, Eigen, Octave 6.4): builds `tftn_static` with the upstream
  CMakeLists (`-j3`), compiles `docker/tftn_eval.cpp` against it, links the two bundled frames into `/tftn_data`,
  runs as non-root user `tftn`. CPU only.
- `docker/run_demo.sh` (default CMD): runs `tftn_eval` on torusknot + android (all 10 filter variants: e_A, e_P at
  10/20/30 deg, single-thread ms/frame over 50 runs), then `docker/octave/run_demo_octave.m` (demo.m headless, FD
  median and mean on both frames), prints `[demo] RESULT: PASS` if both run and FD-Median e_A < 5 deg everywhere.
  `TFTN_OUTPUT_DIR` (env) receives normal-map / error-map PNGs.
- `docker/octave/run_demo_octave.m` - reads `demo.m`, moves the helper functions first, drops `clear all`/`clc`
  and the Visualization section, substitutes dataset and third filter, `source`s it. `nanmedian.m`/`nanmean.m` are
  shims (Octave core lacks them; MATLAB has them in the Statistics toolbox).

```bash
docker build -t osrr/ruirangerfan__three-filters-to-normal:demo .
docker run --rm -e NVIDIA_VISIBLE_DEVICES=void osrr/ruirangerfan__three-filters-to-normal:demo
```
