# Reproduce & verify

Practical steps to confirm the problem and validate the fix on a Pixel Slate
(*nocturne*), or adapt to another IPU3 device.

## Confirm you have the hardware

```sh
lspci -nn | grep -i 8086:1919          # IPU3 ImgU (00:05.0) — the hardware ISP
lspci -nn | grep -iE '00:14.3'         # IPU3 CIO2 — the CSI-2 receiver
ls /dev/v4l-subdev*                     # imx319 / imx355 / ak7375 subdevs
```

## Confirm the lock condition (before 9204)

The tell is the IOMMU domain of the ImgU:

```sh
cat /sys/bus/pci/devices/0000:00:05.0/iommu_group/type
# DMA-FQ  (or any translated domain) -> streaming the hardware ISP will hard-lock
# identity                            -> good (9204, or iommu=pt)
```

> ⚠️ Do **not** stream the hardware ISP while this reads a translated type unless
> you are prepared for a hard power‑cycle. That is the lock this project fixes.

## Prove the diagnosis without building a kernel

Boot once with the global passthrough flag, then stream the hardware ISP:

```sh
# add iommu=pt to the kernel cmdline (e.g. GRUB_CMDLINE_LINUX_DEFAULT), reboot
grep iommu /proc/cmdline
cat /sys/bus/pci/devices/0000:00:05.0/iommu_group/type   # -> identity

# with an ipu3-enabled libcamera built (see ../userspace/README.md), run by path:
./build-ipu3/src/apps/cam/cam -c2 -C30      # rear camera, 30 frames
# expect: 30/30 frames, clean exit, machine stays up
dmesg | grep -i DMAR                         # expect: nothing
```

If that streams cleanly, the raw‑physical‑DMA / IOMMU diagnosis is confirmed. Now
build the kernel with **9204** and remove `iommu=pt` for the scoped fix.

## Verify 9204 (the real fix)

Boot the 9204 kernel with **no** `iommu=` on the cmdline:

```sh
grep iommu /proc/cmdline                                   # -> (nothing)
cat /sys/bus/pci/devices/0000:00:05.0/iommu_group/type     # -> identity  (ImgU, from the quirk)
cat /sys/bus/pci/devices/0000:00:14.3/iommu_group/type     # -> DMA-FQ    (CIO2, still protected)
```

The ImgU alone is passthrough; everything else stays translated. Stream again — it
should behave exactly as it did under `iommu=pt`, now with the machine's IOMMU
protection otherwise intact.

## Verify the image‑quality fixes

```sh
# cameras claimed by the ipu3 handler (hardware ISP), named front/back:
cam -l

# exposure/AF debug (correct category is IPU3Agc / IPU3Af, not IPAIPU3):
LIBCAMERA_LOG_LEVELS=IPU3Agc:DEBUG,IPU3Af:INFO cam -c2 -C120 2>&1 | grep -iE 'exposure|gain|focus'
```

Notes:
- Autofocus needs a **full coarse sweep** to judge — roughly `range / coarseStep`
  positions × 10 ignore‑frames each (~340 frames here). A short capture stops
  mid‑sweep and looks like failure.
- To gauge exposure, compare early vs late frame brightness across ≥300 frames;
  with the fix, digital gain (not just brightness) should drop in dim light.

## Runtime image knobs

```sh
export LIBCAMERA_IPU3_GAMMA=1.4        # default 1.0
export LIBCAMERA_IPU3_SATURATION=1.5   # default 1.0
# restart the consumer (PipeWire) after changing
```
