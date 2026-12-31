# Dolby Atmos of the Galaxy S20 FE

The Dolby library of this phone only exists for 32-bit. The files here are what
one 32-bit process needs to run it on a 64-bit only ROM.

| Files | Origin |
|---|---|
| `libswdap`, `libprofileparamstorage`, `libspatializerparamstorage`, `libsecaudiocoreutils`, `dax-default.xml` | vendor partition of the stock ROM, from TheMuppets `proprietary_vendor_samsung_sm8250-common`; property of Dolby Laboratories and Samsung |
| `linker`, `libc`, `libdl`, `libm` | AOSP `prebuilts/runtime`, `android13-release`, `com.android.runtime-arm.apex` |
| `libaudioutils`, `libbase`, `libc++`, `libcutils`, `libprocessgroup`, `libspeexresampler`, `libutils`, `libxml2` | AOSP `prebuilts/vndk/v30`, `arch-arm-armv8-a` |
| `dolbyd`, `libcgrouprc`, `liblog`, `libvndksupport` | built with `dolby/build-32bit.sh` of the device tree |
