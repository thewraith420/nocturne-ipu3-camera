# The IOMMU linchpin — why the camera hard‑locked the machine

This is the single most important finding in the project. Everything else is built
on top of it. If you read one document, read this one.

## Symptom

On mainline Linux, using the Pixel Slate's cameras through the **IPU3 hardware ISP**
(`ipu3-imgu`) hard‑locks the machine: no kernel panic, no oops, nothing in the
logs — the bus simply stops and only a physical power‑cycle recovers it. The rear
`imx355` did it reliably; it took three hard resets to be sure it wasn't
coincidence.

The `ipu3-cio2` raw‑capture path (a *different* PCI device) never locked. That
contrast was the first real clue.

## What was ruled out

- **Firmware.** The driver loads `intel/ipu3-fw.bin` = the `irci_ecr‑master_20161208`
  CSS, byte‑identical (sha256) to the blob ChromeOS shipped on this exact silicon.
  Not a mismatch.
- **A grab/wedge bug.** There *was* one (see kernel patch 9202), and it produced a
  recoverable `EBUSY` wedge — but fixing it did not stop the hard lock.
- **3A statistics / AGC.** Later shown healthy (they mattered for *image quality*,
  not the lock).

## The mechanism

The staging `ipu3-imgu` driver **does not use the Linux DMA API for its buffers.**
It allocates raw pages and programs the ImgU's *own* internal MMU to translate the
ImgU's device addresses straight to **physical** addresses:

```c
/* drivers/staging/media/ipu3/ipu3-mmu.c — frame buffers (vb2_dma_sg) */
phys_addr_t phys = page_to_phys(sg_page(s)) + s->offset;
imgu_mmu_map(info, iova + mapped, phys, s_length);

/* drivers/staging/media/ipu3/ipu3-dmamap.c — internal buffers */
imgu_mmu_map(imgu->mmu, iovaddr, page_to_phys(pages[i]), PAGE_SIZE);
```

A grep for `dma_map_sg` / `dma_alloc_coherent` / `dma_map_page` across the whole
driver finds **nothing** — only `dma_set_mask`. So the hardware ends up emitting
**physical addresses** on the PCIe bus, on the assumption that a physical address
is what reaches RAM.

That assumption holds **only when the device is not behind a translating IOMMU** —
i.e. when it is in an identity/passthrough domain, where bus address == physical
address.

### What changed under it

Modern kernels enable Intel VT‑d and put PCI devices in a **translated** default
domain. On the test machine:

```
$ cat /sys/bus/pci/devices/0000:00:05.0/iommu_group/type
DMA-FQ
```

`DMA-FQ` is a translated domain with lazy (flush‑queue) invalidation. So when the
ImgU issues a DMA to a "physical" address, VT‑d treats that address as an **IOVA
and tries to translate it** — but the driver never created any VT‑d mapping for it
(it bypassed the DMA API). The translation misses, the transaction faults, and the
bus hangs. **That is the lock.**

The `ipu3-cio2` receiver, by contrast, *does* use the DMA API, so its buffers get
proper VT‑d mappings and it streams fine under the same translated domain — which
is exactly why the software‑ISP path always worked.

ChromeOS ran this hardware with the IPU in a passthrough IOMMU configuration, so it
never hit this. Mainline's move to translated‑by‑default is what exposed it.

## Confirming it

Booting with the global cmdline **`iommu=pt`** (put all devices in passthrough)
made the lock disappear completely: both cameras streamed the hardware ISP, the
rear `imx355` at ~120 fps, zero DMAR faults, machine stable. That is the direct
proof — remove the translation and the raw‑physical DMA works.

## The fix (kernel patch 9204)

`iommu=pt` is a sledgehammer: it drops translation for *every* device. The correct,
scoped fix forces an identity domain for **only** the ImgU (`8086:1919`), inside
the Intel IOMMU driver's per‑device policy hook:

```c
/* drivers/iommu/intel/iommu.c : device_def_domain_type() */
if (dev_is_pci(dev)) {
        struct pci_dev *pdev = to_pci_dev(dev);

        if ((iommu_identity_mapping & IDENTMAP_AZALIA) && IS_AZALIA(pdev))
                return IOMMU_DOMAIN_IDENTITY;

        /* IPU3 ImgU: driver DMAs raw physical addresses; needs identity. */
        if (pdev->vendor == PCI_VENDOR_ID_INTEL && pdev->device == 0x1919)
                return IOMMU_DOMAIN_IDENTITY;
}
```

This runs when the device's default domain is set up, long before the `ipu3-imgu`
driver ever DMAs, and it mirrors the existing `IDENTMAP_AZALIA` per‑device case, so
it's an idiomatic one‑device carve‑out. Result, with **no** cmdline flag:

```
$ cat /sys/bus/pci/devices/0000:00:05.0/iommu_group/type   # ImgU
identity
$ cat /sys/bus/pci/devices/0000:00:14.3/iommu_group/type   # CIO2
DMA-FQ
$ cat /sys/bus/pci/devices/0000:00:02.0/iommu_group/type   # iGPU
DMA-FQ
```

The ImgU gets the passthrough it requires; everything else keeps full IOMMU
protection.

## The "right" upstream fix

The truly correct fix is to **port `ipu3-imgu` to the DMA API** — map its buffers
with `dma_map_sg()` and program the ImgU MMU with the returned DMA addresses (IOVAs)
instead of `page_to_phys()`. Then it would work under any IOMMU configuration and
need no quirk. That is a larger change to a staging driver; 9204 is the minimal,
correct thing to do in the meantime, and it's the reason a hardware‑ISP camera is
possible on this machine at all.
