# Image‑quality fixes — one bug pattern, five times

Once kernel patch 9204 let the hardware ISP stream without locking, the picture was
*correct but bad* — dark, low‑detail, flat colour. Fixing it surfaced a recurring
theme in libcamera's `ipu3` IPA and pipeline handler:

> **A value that is fine as a *default* is used as a hard *limit*, or a constant is
> hardcoded where the driver/hardware could have been queried.**

Five separate instances. Each one is in the userspace patch, and each closes a
long‑standing `\todo`.

## 1. Exposure — VBLANK was never programmed *("dark frames")*

The ipu3 IPA never set `V4L2_CID_VBLANK`, so the sensor ran at its **minimum frame
length**, which caps maximum exposure. AGC saturated against that cap and
compensated with **digital gain** — amplifying noise instead of collecting light.

Evidence (1280×720, dim scene): exposure pinned at 8262 µs across 300 frames,
analogue gain pinned at max, digital gain doing all the work at ~8.1×.
`vertical_blanking` sat at its minimum of 167 while its max was 63087 — **8.6× of
exposure headroom unused.**

**Fix** (modeled on `rkisp1`, which already does this): compute the exposure
ceiling from the *maximum* frame length, and have the IPA extend `V4L2_CID_VBLANK`
to cover whatever exposure AGC requests — short exposures leave VBLANK at default,
so framerate is only traded for light when the scene needs it. The VBLANK write
must be registered in `DelayedControls` as a **priority write** and applied *before*
`EXPOSURE` (the sensor derives its valid exposure range from the frame length).

| | before | after |
|---|---|---|
| exposure | 8262 µs | 60000 µs |
| digital gain | 8.1× | **1.23×** |
| mean luma | 25 (flat) | 61.6 |

The digital‑gain drop is the scene‑independent proof: same AGC target, reached
optically instead of by amplification.

## 2. Autofocus — VCM range hardcoded to a quarter of the lens

`af.cpp` used `static constexpr uint32_t kMaxFocusSteps = 1023` (with a
`\todo should be obtained from the VCM driver`). The `ak7375` VCM travels
**0..4095**, so AF could only ever command the **near quarter** of the lens —
anything focused beyond step 1023 was unreachable (the good indoor focus, ~1800,
was outside it).

**Fix:** read the real range from `V4L2_CID_FOCUS_ABSOLUTE` in the lens controls
(already passed to the IPA), fall back to the constant when no lens is present, and
**scale the coarse sweep step** by the same ratio (30→120) so searching 4× the
distance doesn't take 4× as long.

## 3. Resolution — viewfinder capped at 720p *("pixelation")*

The `ipu3` pipeline handler advertised `kViewfinderSize` (1280×720) as the **upper
bound** of the viewfinder's size range, not just its default — while
`StillCapture` right above it advertised the full range. The knock‑on effect was
severe:

1. Apps could negotiate nothing above 720p.
2. A ≤720p request makes `CIO2Device::getSensorFormat()` pick the **2×2 binned**
   sensor mode (1640×1232) — it minimises area by design, so a small request
   silently reconfigures the *sensor* into throwing away ¾ of its pixels.
3. That low‑detail frame is then upscaled to the ~3000×2000 display.

**Fix:** keep the 1280×720 default but advertise the ImgU's full output range, as
`StillCapture` does. Formats offered to apps went **18 → 45**, max advertised size
**720p → 3200×1800**. Confirmed "night and day."

## 4. Gamma — hardcoded 1.1, tunable at runtime

`tone_mapping.cpp` hardcoded `gamma_ = 1.1`. With no contrast/tone curve after this
stage, raising gamma lifts the *black point* too (measured: 2.2 left 0% of pixels
in the bottom quarter of the range — washed out). **Set the default to 1.0
(identity)** as the best‑looking value on this display, chosen by eye and
documented as such, with `LIBCAMERA_IPU3_GAMMA` (1.0–4.0) as a runtime override.

## 5. Colour — no CCM, so a calibration‑free saturation matrix

The ipu3 IPA leaves the CCM at identity, so the sensor's raw channel crosstalk goes
uncorrected and colour collapses toward grey (measured mean chroma ~2.6 vs a
typical 15–25). A *real* per‑sensor CCM requires a colour‑chart measurement and
can't be derived on the fly — but a **saturation matrix** is well defined without
calibration: at factor 1.0 it reproduces the identity matrix exactly; larger
factors scale chroma about the luma axis without shifting hue. Applied via
`LIBCAMERA_IPU3_SATURATION` (default 1.0 = unchanged). This is a saturation
*control*, honestly not a colour calibration — a measured CCM should replace it.

## Checked and found already correct

A sweep of the remaining hardcoded constants found these genuinely fine and left
them alone: `kMinAnalogueGain = 1.0` (matches the sensor minimum), the BLC optical
black level `64` (matches these sensors' actual 10‑bit black level), and the AWB
heuristic constants (algorithm tuning, not hardware ranges).

## Still open (need measurement / new code, not a constant)

- **A measured per‑sensor CCM** (needs a colour chart).
- **A lens‑shading (LSC) stage** — the ipu3 IPA has none at all (algorithm list is
  Af/Agc/Awb/BlackLevelCorrection/ToneMapping); ~17% corner falloff. This is a new
  algorithm plus calibration, not a tuning tweak.
- **`FrameDurationLimits`** — the last exposure `\todo`; `agc.cpp` still hardcodes a
  60 ms cap, which is what floors dim‑light framerate at ~16.7 fps.
