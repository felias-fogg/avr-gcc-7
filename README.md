# Microchip's AVR-GCC 7.3.0 toolchains

This repo contains copies of the [AVR-GCC 7.3.0 toolchains built by Microchip](https://www.microchip.com/en-us/tools-resources/develop/microchip-studio/gcc-compilers) for different platforms. Unfortunately, a macOS ARM64 version is missing. The toolchains are intended to be used in connection with **PlatformIO**. The only differences from the original archives are the additions by Spence Konde to cover the most recent chips, the addition of a package.json manifest, and the addition of AVR-GDB by a mostly statically linked, [patched version (17.1.4)](https://github.com/felias-fogg/avr-gdb). 

Since my experience with the 15.1.0 toolchain was a bit mixed, I will use this one as the default for PlatformIO.