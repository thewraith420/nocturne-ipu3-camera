# Kernel patches

Three patches. **9204 is the one everything hinges on** — without it, using the
IPU3 hardware ISP hard‑locks the machine. 9202 and 9203 are supporting fixes.

Developed against Linux 7.1.9; the code they touch is mainline (the
`drivers/staging/media/ipu3/` driver, the `drivers/iommu/intel/` VT‑d driver, and
the `imx319`/`imx355` sensor drivers), not the custom build's config.

## Applying

From a kernel source tree:

```sh
cd linux/
patch -p1 < /path/to/9202-ipu3-imgu-fix-pipe_mode-grab-leak.patch
patch -p1 < /path/to/9203-imx319-imx355-nocturne-sensor-orientation.patch
patch -p1 < /path/to/9204-iommu-vtd-ipu3-imgu-identity-domain.patch
```

Required config (all already `=y`/`=m` in a typical distro kernel):
`CONFIG_INTEL_IOMMU`, `CONFIG_VIDEO_IPU3_IMGU`, `CONFIG_VIDEO_IPU3_CIO2`,
`CONFIG_VIDEO_IMX319`, `CONFIG_VIDEO_IMX355`.

---

## 9204 — IOMMU identity‑domain quirk for the IPU3 ImgU *(the linchpin)*

`drivers/iommu/intel/iommu.c`

The staging `ipu3-imgu` driver programs the ImgU's internal MMU with **raw
physical addresses** and never uses the DMA API, so the device only functions in
an IOMMU **identity/passthrough** domain. On a kernel whose default domain is
translated (`IOMMU_DOMAIN_DMA` / `DMA-FQ`, now the norm under VT‑d) the ImgU's
first streaming DMA targets an unmapped IOVA and **hard‑locks the bus**.

The patch forces an identity domain for **just** the ImgU (`8086:1919`) inside
`device_def_domain_type()`, next to the existing `IDENTMAP_AZALIA` per‑device case.
Every other device (the `ipu3-cio2` receiver included) keeps its translated domain.

**Verify after booting (with no `iommu=` on the cmdline):**
```sh
cat /sys/bus/pci/devices/0000:00:05.0/iommu_group/type   # -> identity  (the ImgU)
cat /sys/bus/pci/devices/0000:00:14.3/iommu_group/type   # -> DMA-FQ    (the CIO2)
```

Full mechanism: [`../docs/01-root-cause-the-iommu-linchpin.md`](../docs/01-root-cause-the-iommu-linchpin.md).

**Equivalent stop‑gap without rebuilding the kernel:** boot with `iommu=pt`. This
puts *all* devices in passthrough (so it works, and it proves the diagnosis), but
drops IOMMU translation machine‑wide. 9204 is the scoped, correct version.

---

## 9202 — release the `pipe_mode` grab on CSS‑start failure *(crash‑proofing)*

`drivers/staging/media/ipu3/ipu3-v4l2.c`

`imgu_vb2_start_streaming()` grabbed the `pipe_mode` control on every enabled pipe,
then returned success even when `imgu_s_stream()` failed — leaking the grab
(the ungrab was gated on `imgu->streaming`, which stayed false). Result: a
permanently wedged ImgU (`EBUSY` on every later `configure()`, and a hard lock if a
stream was then forced onto it).

The fix releases the grab on failure and propagates the real error, turning a
machine‑killing wedge into a recoverable `streamon` failure. Independent of the
IOMMU issue, and worth carrying regardless.

---

## 9203 — report sensor orientation on nocturne *(sensor mounting)*

`drivers/media/i2c/imx319.c`, `drivers/media/i2c/imx355.c`

nocturne wires its sensors through a native ACPI `_DSD` graph (no SSDB blob), and
coreboot's `_DSD` carries neither `rotation` nor `orientation`. So the sensors
expose no `V4L2_CID_CAMERA_SENSOR_ROTATION` / `V4L2_CID_CAMERA_ORIENTATION`, and
userspace can't tell how either camera is mounted (or which is the selfie cam).

A DMI quirk (`Google` / `Nocturne`) supplies the values only when firmware left
them unset:

- `imx319` (front): orientation **FRONT**, rotation **180°**
- `imx355` (rear): orientation **BACK**, rotation **0°**

`imx319` also gains the standard `v4l2_fwnode_device_parse()` /
`v4l2_ctrl_new_fwnode_properties()` calls it was missing. This retires a userspace
`LIBCAMERA_SENSOR_ROTATION`/`LOCATION` env‑var workaround.
