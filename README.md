# Kernel 6.18 for the itel RS4 (S666LN)

**Don't flash this yet.** It compiles, but it has never been booted on a phone.

Prebuilt 6.18.67 kernel, for use with the `lineage-24.0-6.18` branch of
[device_itel_S666LN](https://github.com/Arsyz/device_itel_S666LN). The device
tree clones it into `device/itel/S666LN-kernel` for you. `memfusion`, itel's RAM
expansion module, isn't included.

It was built with LLVM 21.1.8 from commit `9c70479a8b42` in the `android17-6.18`
branch of
[android_kernel_itel_S666LN-6.12](https://github.com/Arsyz/android_kernel_itel_S666LN-6.12/tree/android17-6.18).
