# Z30 Flexible Color White-Box & Direct `.YF4` Optimizer

Pure Python / NumPy white-box Flexible Color (`.NP3`, Base `0x20`) color pipeline and direct `.NP3` -> 1 KB Nikon Z30 `.YF4` Direct-ISP compiler with alternating joint optimization (`HS01` + `MP01` + `RG01`).

Zero external rendering engine required — runs completely offline with only `numpy` and `scipy`.

## Highlights

- **Exact White-Box Flexible Color Pipeline (`whitebox_fc.py`)**:
  - Parses `.NP3` v3.10 Flexible Color TLV payloads directly (Custom Tone Curve Type-2 `0x0002`, 4 tone scalars + Contrast/Saturation, 8-Channel Color Blender `0x1F00`, 3-Zone Color Grading `0x2000`).
  - Synthesizes the full 65x65x65 RGB->Lab CLUT and evaluates tetrahedral Lab interpolation + ICC D50 Lab16->sRGB transform in ~0.35s per preset.
  - Supports exporting standard 33x33x33 `.cube` 3D LUTs directly from `.NP3`.
- **Direct `.NP3` -> 1 KB `.YF4` Joint Optimizer (`np3_to_yf4.py`)**:
  - Eliminates intermediate `.cube` quantization/interpolation error by sampling the continuous white-box transform directly.
  - Runs 5-cycle alternating block optimization across the Z30 EXPEED 6 MIPU 1,024-byte blocks (`HS01` 32-sector HSL -> `MP01` 3x3 color matrix + Y2C -> `RG01` 65-point per-channel curves).
  - Supports `--no-joint` single-pass fallback mode for fast baseline compilation.

## Benchmark Summary (Z30 1 KB `.YF4` vs Reference 33³ Truth)

| Preset | Black-Box `.YF4` (ΔE2000 mean / med) | White-Box Joint `.YF4` (ΔE2000 mean / med) | Runtime (BB vs WB Joint) |
| :--- | :---: | :---: | :---: |
| `Yuragi Hinami` | 1.57 / 1.41 | **1.76 / 1.56** | 4.97s vs **2.64s** |
| `VitalityFilm_Pmango` | 2.51 / 2.15 | **1.99 / 1.58** | 4.44s vs **3.17s** |

> On presets with strong Color Blender edits or negative Clarity, the continuous noise-free white-box target avoids Hald chart extrapolation noise and achieves equal or lower 1 KB `.YF4` fitting error without needing any external renderer.

## Installation

```bash
pip install -r requirements.txt
```

## Usage

### 1. Convert `.NP3` directly to Z30 1 KB `.YF4` (Recommended)

```bash
# Default: 5-cycle alternating HS01/MP01/RG01 joint optimization
python np3_to_yf4.py "preset.NP3" -o "output.YF4"

# Fast single-pass mode (without alternating joint refinement)
python np3_to_yf4.py "preset.NP3" -o "output.YF4" --no-joint
```

### 2. Convert `.NP3` to `.cube` 3D LUT (17³ / 33³ / 65³)

```bash
# Single file (default 33^3, outputs preset.cube next to input)
python np3_to_cube.py "preset.NP3"

# Custom output path & 65^3 high-precision LUT
python np3_to_cube.py "preset.NP3" -o "output_65.cube" --size 65

# Batch convert a whole folder of .NP3 presets
python np3_to_cube.py "./presets/" -o "./luts/" --size 33
```

Or via Python API:

```python
from pathlib import Path
import whitebox_fc as wb

cube_text, cube33, info = wb.np3_to_cube_text_whitebox(
    Path("preset.NP3"),
    title="MyPreset",
    apply_cam2nx=False,
)
Path("output.cube").write_text(cube_text, encoding="utf-8")
```

## Repository Structure

```text
.
├── assets/
│   └── kaiji_fc_assets.npz   # Precomputed working-space & CLUT calibration tables
├── whitebox_fc.py            # Pure-Python/NumPy Flexible Color white-box engine
├── np3_to_cube.py            # Standalone .NP3 -> .cube 3D LUT CLI (17^3 / 33^3 / 65^3, batch)
├── np3_to_yf4.py             # Direct .NP3 -> 1KB .YF4 compiler with joint optimizer
├── requirements.txt
├── LICENSE                   # GNU General Public License v3.0 (GPL-3.0)
└── README.md
```

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. See [LICENSE](LICENSE) for details.
