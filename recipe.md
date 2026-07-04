How to generate a new version:

1. Download platform-specific archives (and maybe sources) from Spence
   Konde's Amazon website using **wget** (in order to avoid that
   quarantine bits are added) to the platform-specific folders:

   - `linux_aarch64`:
   `https://spencekondetoolchains.s3.us-east-1.amazonaws.com/avr-gcc-7.3.0-atmel3.6.1-azduino8-aarch64-pc-linux-gnu.tar.bz2`
   - `linux_x86_64`:
   `https://github.com/SpenceKonde/DxCore/raw/gh-pages/avr-gcc-7.3.0-atmel3.6.1-azduino7b-x86_64-pc-linux-gnu.tar.bz2`
   - `darwin_x86_64`: `https://spencekondetoolchains.s3.amazonaws.com/avr-gcc-7.3.0-atmel3.6.1-azduino7b-x86_64-apple-darwin14.tar.bz2`
   - `windows_x86`: `https://spencekondetoolchains.s3.amazonaws.com/avr-gcc-7.3.0-atmel3.6.1-azduino7b-i686-w64-mingw32.tar.bz2`

2. Then go into each platform-specific folder:

      - Unzip/untar the archives.

      - Rename the top-level archive folder to `avr`.

      - Edit `patch/package.json`.

      - Download the newest avr-gdb version from the [AVR-GDB patched repo](https://github.com/felias-fogg/avr-gdb) using **wget** to `patch/bin`

      - `cp -r patch/* avr/`

      - `tar cvzf <originalfile>`

      - `rm -rf avr`

3. Finally, commit all changes and push.

4. Make a new release.

5. Upload the new archives as release assets.

6. Switch to the branch `dummy`.

7. Change `package.json`.

8. Commit and push.



