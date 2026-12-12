# Provenance

This fork carries exactly one third-party patch on top of upstream, plus
local packaging and CI changes. Nothing else was pulled from any other fork.

| Item | Value |
|---|---|
| Base | `google/gasket-driver` @ `5815ee3908a46a415aac616ac7b9aedcb98a504c` (upstream `main` HEAD at time of applying) |
| Patch source | `thatSFguy/coral-edgetpu-legacy-cpu` @ `f1a9faff404c6263564b2eb2bbb8835c46562cea` |
| Patch file | `gasket/gasket-kernel-compat.patch` |
| Patch URL | https://raw.githubusercontent.com/thatSFguy/coral-edgetpu-legacy-cpu/f1a9faff404c6263564b2eb2bbb8835c46562cea/gasket/gasket-kernel-compat.patch |
| Patch SHA256 | `6cfcc805d3c15d1338da0ce052cfdbaecdc11929758c389417a593a82e523e5f` |
| Applied | 2026-12-12, with `patch -p1`, unmodified |
| Package version | `1.0-18+sc1` (trixie) |

## What the patch changes

All changes are guarded by `LINUX_VERSION_CODE`:

- `src/gasket_core.c`: `zap_vma_ptes()` → `zap_special_vma_range()` for kernels ≥ 7.1
- `src/gasket_core.c`: `.llseek = no_llseek` dropped for kernels ≥ 6.12
- `src/gasket_page_table.c`: `MODULE_IMPORT_NS("DMA_BUF")` string literal for kernels ≥ 6.13
- `src/gasket_page_table.c`: `dma_buf_(un)map_attachment()` → `*_unlocked()` variants for kernels ≥ 6.2

## Local (non-patch) changes

- `debian/gasket-dkms.dkms`: removed `REMAKE_INITRD` (unsupported by current DKMS)
- `debian/control`: `Build-Depends` adds `dh-dkms`
- `.github/workflows/build-gasket.yml`: builds the DKMS `.deb` and test-compiles it against Proxmox kernels

## Re-verifying

```sh
curl -fsSLO https://raw.githubusercontent.com/thatSFguy/coral-edgetpu-legacy-cpu/f1a9faff404c6263564b2eb2bbb8835c46562cea/gasket/gasket-kernel-compat.patch
echo "6cfcc805d3c15d1338da0ce052cfdbaecdc11929758c389417a593a82e523e5f  gasket-kernel-compat.patch" | sha256sum -c
git diff 5815ee3908a46a415aac616ac7b9aedcb98a504c -- src/   # should match the patch
```
