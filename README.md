# Free log to Rec.709 conversion LUTs

Nine cameras. One `.cube` each. No email form, no watermark, no expiry.

**[Download from the site](https://gem3match-dev.github.io/signal-luts/)** — it has the per-camera
pages, install steps and the reasoning. The files are also in [`luts/`](luts/) in this repo.

| File | Camera | Gamut | 18% grey |
| --- | --- | --- | --- |
| `Sony_SLog3_SGamut3Cine_to_Rec709.cube` | Sony S-Log3 | S-Gamut3.Cine | 0.4106 |
| `Sony_SLog3_SGamut3_to_Rec709.cube` | Sony S-Log3 | S-Gamut3 | 0.4106 |
| `ARRI_LogC3_AWG3_to_Rec709.cube` | ARRI LogC3, EI 800 | AWG3 | 0.3911 |
| `Panasonic_VLog_VGamut_to_Rec709.cube` | Panasonic V-Log | V-Gamut | 0.4233 |
| `Canon_CLog3_CinemaGamut_to_Rec709.cube` | Canon C-Log3 | Cinema Gamut | 0.5120 |
| `Apple_Log_to_Rec709.cube` | Apple Log | Rec.2020 primaries | 0.4883 |
| `DJI_DLog_DGamut_to_Rec709.cube` | DJI D-Log | D-Gamut | 0.3987 |
| `Fuji_FLog_FGamut_to_Rec709.cube` | Fujifilm F-Log | F-Gamut (BT.2020) | 0.4592 |
| `Fuji_FLog2_FGamut_to_Rec709.cube` | Fujifilm F-Log2 | F-Gamut (BT.2020) | 0.3911 |

## What a conversion LUT is

Not a look. It undoes the camera's log curve, moves the primaries back to Rec.709, and adds a gentle
highlight roll-off above 65% so bright skies taper instead of clipping. Nothing else.

Every file is computed from the maker's own published specification: Sony S-Log3 Technical Summary v1.3,
ARRI WP-2018-001, Panasonic V-Log Rev.1.0, Canon Log 3 Specification v1.0, Apple Log Profile White Paper
(2023), DJI D-Log White Paper (2017), Fujifilm F-Log and F-Log2 data sheets. Gamut matrices are built from
each set's published chromaticities at D65 rather than copied from approximate constants.

## Checked before publishing

- 18% grey round-trips to 0.180 ± 0.002 on all nine curves.
- Every curve is monotonic. The naive square-root low segment on S-Log3 folds back below code 95 and makes
  black brighter than near-black; that is fixed here rather than shipped.
- Real footage converted through eight different camera paths lands within ΔE 0.15–0.37 of each other,
  so the folder you pick changes the plumbing, not the picture.

## What is deliberately missing

**DJI D-Log M.** DJI published finished LUTs but not the encoding formula. Fitting a curve to their output
puts visible error through the midtones. Use DJI's own file for that one.

Also not covered: Canon C-Log 2, ARRI LogC4, Apple Log 2, Panasonic V-Log L, Sony S-Log2. Those are
different curves with different grey points; the matching file would have to be built separately rather
than approximated.

## Install

Put the LUT **first in the chain**. It expects untouched log footage. If your editor has already converted
the clip through its own colour management, adding this on top double-converts and the image goes flat and
grey — the usual reason people conclude a conversion LUT is broken.

- **Premiere Pro** — Lumetri Color → Basic Correction → Input LUT → Browse
- **DaVinci Resolve** — Color page → right-click clip → LUT → Open LUT Folder
- **Final Cut Pro** — Effects → Color → Custom LUT → Choose Custom LUT
- **CapCut desktop** — Adjust → LUT → Import

## Licence

Free to use, including in commercial work. Do not resell the files as your own product.

Camera and profile names are trademarks of their owners, used here only to say which curve a file matches.
Not affiliated with Sony, ARRI, Panasonic, Canon, Apple, DJI or Fujifilm.

If you want a look on top of the conversion, there is a paid pack of five creative looks pre-combined with
all nine conversions: https://longjiao5.gumroad.com/l/signal-luts
