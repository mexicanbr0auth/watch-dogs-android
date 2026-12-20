# Mali support (fork)

Target: ARM Mali / Immortalis GPUs (vendor `0x13B5`), developed against
Mali-G57 MC2 (Valhall, Vulkan 1.3 stock driver, no native BC texture
compression, ASTC/ETC2 available). Adreno behaviour is unchanged.

## What the Mali profile does (batch 1)

- GPU vendor is detected before DXVK defaults are chosen
  (`wdIsMaliGpu()` in `android/native/vk_driver.cpp`).
- On Mali, DXVK TBDR optimisations are enabled instead of forced off:
  `HP_DXVK_TBDR_OPT=1` (tile load/store elision) and `HP_DXVK_RP_OPT=1`
  (render-pass dependency trimming). Robust buffer access and invariant
  position stay enabled for correctness until A/B-tested on device.
- Weak devices (<= 6.5 GiB RAM) default to Low preset + 540p instead of
  Balanced/720p with SSAO+FXAA. New floor options: 432p (768 px wide)
  and a 24 FPS cap. Unknown FPS values fall back to 30, never 60.
- Low/Mali DXVK config: 1 shader compiler thread, maxFrameLatency 1,
  sampler anisotropy capped at 2.
- `GamerProfile.xml` seeding is atomic, schema-versioned (`.cfg_wd_v2`),
  and low-RAM devices get low textures / no AO / no AA even on Balanced.
- Turnip is no longer offered in the driver cycle on non-Adreno devices.
  Custom driver import (e.g. FlareVK/PanVK) remains the route for BC
  emulation on stock Mali.

## Known blockers / next steps

1. **BC textures**: stock Mali has no `textureCompressionBC`; the port has
   no BC->ASTC/ETC2/RGBA8 transcode yet. First device test must confirm the
   failure mode in the log. Interim route: import a PanVK-based custom
   driver (BC emulated in shader). Definitive fix: transcode on upload in
   DXVK with a disk cache.
2. **Memory**: ~5 GB PSS measured on Adreno 730; low-RAM Mali devices risk
   LMK kills. Texture budget must scale with real RAM.
3. **JIT cache invalidation**: `CACHE_VERSION` is fixed and the cache key
   does not include companion DLL hashes; bump the version on any codegen
   change or stale code will run.
4. **CPU reporting**: 2-big-core SoCs (e.g. Helio G99) report 4 CPUs;
   A/B with `W64_MAX_CPUS=2|4` on device before changing the default.
5. A/B switches (no rebuild): `setprop debug.wdrecomp.env
   "HP_DXVK_NO_ROBUST=1"` etc. One switch at a time, same scene.

## Signing

Fork CI builds are signed with a fixed fork key (GitHub secrets
`WD_KEYSTORE_B64` / `WD_KEYSTORE_PASSWORD`) so APKs update in place.
Losing that key ends in-place updates; keep an offline backup.
