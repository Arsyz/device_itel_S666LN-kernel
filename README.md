# Kernel 6.12 for the itel RS4 (S666LN)

Prebuilt 6.12.119 kernel, for use with the `lineage-24.0-F` branch of
[device_itel_S666LN](https://github.com/Arsyz/device_itel_S666LN). The device
tree clones it into `device/itel/S666LN-kernel` for you.

The kernel, the DTB and all 372 modules are copied straight from the Evolution X
17.0 build of 26 December 2026, the one running on the phone. `dtbo.img` is the
image from the source tree, without the AVB footer that the ROM build adds.

If you update the kernel, replace the modules with it. Mixing files from
different builds can leave the phone unable to boot. To check your copy, run
`sha256sum -c SHA256SUMS` (it covers everything except `kernel-headers`).

The source is commit `b340bbc96` in the `android16-6.12-common` branch of
[android_kernel_itel_S666LN-6.12](https://github.com/Arsyz/android_kernel_itel_S666LN-6.12/tree/android16-6.12-common).
