# Filament Release Notes log

**If you are merging a PR into main**: please add the release note below, under the *Release notes

**If you are cherry-picking a commit into an rc/ branch**: add the release note under the
appropriate header in [RELEASE_NOTES.md](./RELEASE_NOTES.md).

## Release notes for next branch cut
- filamat: completely remove the SRE variant bit [⚠️ **New Material Version**]
- engine: align `View`'s `BufferPoolAllocator` to `alignof(PerRenderableData)` (16 bytes), fixing
  misaligned `PerRenderableData` staging buffers on platforms where `alignof(std::max_align_t)` is
  8 (such as 32-bit Android x86 and Apple ARM64) (#10922)
- engine: on Vulkan, a View rendered into the swap chain after others now clears its viewport
  instead of loading it when `ClearOptions::clear` is set and no earlier View overlaps it

- vulkan: on the proprietary PowerVR driver before DDK 25.2, queries of one fence are serialized,
  so two threads polling it no longer make the driver close its sync fd twice (an fdsan abort on
  Android)
