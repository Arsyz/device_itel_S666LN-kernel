# Prebuilt kernel 6.12 for the itel RS4 (S666LN)

- Version: 6.12.119-android16-7-heeill!-RS4, built on 2026-12-26
- Source: commit `b340bbc96` on branch `android16-6.12-common` of
  https://github.com/Arsyz/android_kernel_itel_S666LN-6.12
- Clone to `device/itel/S666LN-kernel`. The device tree needs the matching
  `lineage-24.0-F` branch.

The kernel image, the DTB and all 372 modules were taken unchanged from the
Evolution X 17.0 build of 2026-12-26, which runs on the phone. `dtbo.img` is the
source image without its AVB footer. `kernel-headers` comes from the same source
commit.

The kernel and its modules only work as a set: always replace all of them.
`SHA256SUMS` lists every file except the headers.
