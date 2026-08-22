# Userspace (libcamera) patch

A single patch against **libcamera 0.7.0**
([`libcamera-nocturne-ipu3.patch`](libcamera-nocturne-ipu3.patch), 13 files). It
provides both the camera *enablement* and the ipu3 IPA *image‑quality* fixes, and
builds two ways from one source tree.

> **The hardware‑ISP configuration requires kernel patch 9204.** Building the
> `ipu3` handler and running it on a kernel without 9204 will hard‑lock the
> machine the moment a camera streams. See the [top‑level README](../README.md).

## What's in it

**Enablement / correctness**
- `imx319` + `imx355` `CameraSensorHelper` (without these, zero cameras enumerate).
- IPU3‑packed Bayer unpacking in the software ISP (`DebayerCpu`) — for the
  software fallback path.
- `simple` pipeline `ipu3-cio2` support + a format‑negotiation fallback for
  pass‑through CSI‑2 receivers, gated `#if !HAVE_PIPELINE_IPU3` so the generic
  handler defers to the dedicated `ipu3` one when both are built.
- IPU3 reverse pixel‑format mappings.
- Two genuine upstream `gammaTable_` out‑of‑bounds fixes.
- Rotation/location env overrides (superseded by kernel 9203) + a test‑pattern
  no‑op.

**Image quality (ipu3 IPA)** — see [`../docs/02-image-quality-fixes.md`](../docs/02-image-quality-fixes.md)
- **Exposure:** program `V4L2_CID_VBLANK` so AGC lengthens the frame instead of
  burning digital gain (the "dark frames").
- **Autofocus:** read the VCM's real range (`ak7375` = 0..4095) from the lens
  controls instead of a hardcoded 1023.
- **Resolution:** advertise the ImgU's full output range for the viewfinder
  instead of capping it at 720p (which forced the sensor into a binned mode — the
  "pixelation").
- **Gamma:** default 1.0, runtime override `LIBCAMERA_IPU3_GAMMA`.
- **Colour saturation:** calibration‑free saturation matrix, runtime override
  `LIBCAMERA_IPU3_SATURATION`.

## Build

Get the libcamera 0.7.0 source (e.g. Ubuntu's `apt source libcamera`, or the
release tarball), then:

```sh
cd libcamera-0.7.0/
patch -p1 < /path/to/libcamera-nocturne-ipu3.patch
```

### Hardware ISP (recommended — needs kernel 9204)
```sh
meson setup build-ipu3 \
  -Dpipelines=ipu3,uvcvideo -Dipas=ipu3 \
  -Dcam=enabled -Dgstreamer=disabled -Dqcam=disabled
ninja -C build-ipu3
# test without installing (run by path):
./build-ipu3/src/apps/cam/cam -l
# install when satisfied:
sudo ninja -C build-ipu3 install && sudo ldconfig
```

### Software ISP (fallback — works without 9204, ~85% of one CPU core)
```sh
meson setup build-simple \
  -Dpipelines=simple,uvcvideo -Dipas=simple \
  -Dcam=enabled -Dgstreamer=disabled -Dqcam=disabled
ninja -C build-simple
```
The `#if !HAVE_PIPELINE_IPU3` guard auto‑enables `simple` claiming the CIO2 when
the `ipu3` handler is absent.

## Runtime knobs (hardware ISP)

```sh
export LIBCAMERA_IPU3_GAMMA=1.4        # 1.0–4.0, default 1.0 (identity)
export LIBCAMERA_IPU3_SATURATION=1.5   # 0–4,     default 1.0 (identity)
```
Restart the consumer (e.g. PipeWire) after changing them.

## Revert (distro libcamera)
```sh
sudo apt install --reinstall libcamera0.7 libcamera-ipa libcamera-tools libcamera-v4l2
sudo ldconfig
```
