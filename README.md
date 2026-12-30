# Native-MakeMKV-integration-on-LibreELEC-13-x86-64
This guide describes how to build MakeMKV libraries on Ubuntu and install them alongside the MakeMKV command-line program on LibreELEC 13 beta for Blu-ray playback in Kodi.

All installation files and configuration changes on LibreELEC reside under `/storage`. The read-only root filesystem stays unchanged.

**Experimental.** Blu-ray playback and interactive Blu-ray Java (BD-J) menus worked on the tested system. After playback stops, Kodi can leave behind [zombie processes](#known-issues-and-limitations). Other configurations remain unverified.

This repository contains documentation only. Obtain the source archives and proprietary binaries directly from the upstream projects linked below.

## Tested environment

- Build host: Ubuntu 26.10, x86-64, glibc 2.44.
- MakeMKV OSS 2.1.1 and the proprietary `makemkvcon` 2.1.0 binary.
- Target: LibreELEC 13 beta (Generic.x86_64), glibc 2.44.
- Pioneer BDR-XD05, firmware 3.10, LibreDrive enabled.

## Prerequisites

- An Ubuntu x86-64 build host with internet access and permission to install packages.
- A LibreELEC system with SSH enabled and a connected Blu-ray drive.
- A Blu-ray disc for testing. Choose one with a known BD-J menu to test Java support.
- Install the JRE Zulu add-on on LibreELEC. It is available under Program add-ons in the official LibreELEC add-ons repository.
- For the tested procedure, install MakeMKV on Ubuntu using the [Ubuntu build guide](https://github.com/gebim/Building-MakeMKV-on-Ubuntu-26.10). Part 2 copies the installed `/usr/bin/makemkvcon` from that host.

The examples use `LibreELEC.local` as the hostname. Replace it throughout with the target's hostname or IP address if necessary.

## Table of contents

- [Part 1 – Build on Ubuntu](#part-1-build-on-ubuntu)
- [Part 2 – Install on LibreELEC](#part-2-install-on-libreelec)
- [Part 3 – Verify playback in Kodi](#part-3-verify-playback-in-kodi)
- [Known issues and limitations](#known-issues-and-limitations)
- [Rollback](#rollback)
- [References](#references)
- [Future development](#future-development)

## Part 1. Build on Ubuntu

Run all commands in Part 1 on **Ubuntu**.

### 1. Why rebuild?

The Ubuntu build of `libmakemkv.so.1` depends on OpenSSL `libcrypto.so.4` and FFmpeg `libavcodec.so.62` and `libavutil.so.60`. The tested LibreELEC image provides `libcrypto.so.3`, `libavcodec.so.63` and `libavutil.so.61`.

For compatibility, rebuild the three MakeMKV OSS libraries. Link OpenSSL statically into `libmakemkv` and `libmmbd`, and FFmpeg statically into `libmakemkv`. Keep glibc, libstdc++, zlib and Expat dynamically linked where required.

### 2. Prepare the build host

Install the build dependencies.

```sh
sudo apt update
sudo apt install build-essential pkg-config openssh-client wget xz-utils nasm \
    libssl-dev zlib1g-dev libexpat1-dev libzstd-dev libjitterentropy3-dev
```

Create and enter the build directory. Use it as the starting point for the following commands on Ubuntu.

```sh
mkdir -p ~/makemkv/2.1
cd ~/makemkv/2.1
```


Obtain the OSS source and proprietary binaries from the [official MakeMKV Linux download instructions](https://forum.makemkv.com/forum/viewtopic.php?f=3&t=224) and unpack them here. Check the directory names.

```sh
ls -d makemkv-bin-2.1.0 makemkv-oss-2.1.1
```

Expected output:

```text
makemkv-bin-2.1.0  makemkv-oss-2.1.1
```

MakeMKV uses FFmpeg for audio processing, including decoding, encoding, conversion and mixing. MakeMKV copies the video stream without re-encoding it.

### 3. Build a private static FFmpeg

Ubuntu's packaged static FFmpeg archives pull in numerous external codec and graphics libraries. A private build avoids that dependency tree while retaining native codecs, including MLP/TrueHD.

```sh
cd ~/makemkv/2.1/
wget https://ffmpeg.org/releases/ffmpeg-8.0.tar.xz
tar xf ffmpeg-8.0.tar.xz
cd ffmpeg-8.0
DEPS=~/makemkv/2.1/ffmpeg-static
./configure \
    --prefix="$DEPS" \
    --enable-static --disable-shared --enable-pic \
    --disable-autodetect --disable-programs --disable-doc \
    --disable-network --disable-avdevice --disable-avformat \
    --disable-avfilter --disable-swscale \
    --enable-avcodec --enable-avutil --enable-swresample \
    --disable-hwaccels

make -j"$(nproc)"
make install
```

#### Verify required codec support and dependencies

Run the following commands on the Ubuntu build host:

```sh
cd ~/makemkv/2.1/ffmpeg-8.0

DEPS=~/makemkv/2.1/ffmpeg-static

PKG_CONFIG_PATH="" \
PKG_CONFIG_LIBDIR="$DEPS/lib/pkgconfig" \
    pkg-config --static --libs libavcodec libavutil

grep -E 'CONFIG_(MLP|TRUEHD)_(DECODER|PARSER)' config_components.h
```

Expected output on the reference host (the home directory varies by user):

```text
-L/home/gebi/makemkv/2.1/ffmpeg-static/lib -lavcodec -lm -lswresample -lavutil -lm -latomic -pthread
#define CONFIG_MLP_DECODER 1
#define CONFIG_TRUEHD_DECODER 1
#define CONFIG_MLP_PARSER 1
```

The tested configuration provides MLP and TrueHD decoding, including the shared MLP parser. Setting `PKG_CONFIG_PATH` to an empty value prevents interference from other FFmpeg installations.

### 4. Adapt MakeMKV's link commands

```sh
cd ~/makemkv/2.1/makemkv-oss-2.1.1
cp -n Makefile.in Makefile.in.orig
ls -lh /usr/lib/x86_64-linux-gnu/libcrypto.a \
       /usr/lib/x86_64-linux-gnu/libzstd.a \
       /usr/lib/x86_64-linux-gnu/libjitterentropy.a
```

Starting from the original template, replace `-lcrypto` with explicit static archives:

```sh
sed 's|-lcrypto|/usr/lib/x86_64-linux-gnu/libcrypto.a /usr/lib/x86_64-linux-gnu/libzstd.a /usr/lib/x86_64-linux-gnu/libjitterentropy.a|g' \
    Makefile.in.orig > Makefile.in
```

The additional archives resolve the `ZSTD_*` and `jent_*` references encountered when linking Ubuntu’s static OpenSSL into `libmakemkv`. This change affects only the build template. No MakeMKV C/C++ source patch is needed.

### 5. Configure and build

If reconfiguring an existing build, run `make clean` in the source directory first to remove stale objects and libraries. Skip this step if there is no generated `Makefile`.

```sh
cd ~/makemkv/2.1/makemkv-oss-2.1.1 || exit 1
DEPS=~/makemkv/2.1/ffmpeg-static

LDFLAGS="-Wl,--exclude-libs,ALL" \
ffmpeg_CFLAGS="-I$DEPS/include" \
ffmpeg_LIBS="$DEPS/lib/libavcodec.a $DEPS/lib/libswresample.a $DEPS/lib/libavutil.a -lm -latomic -pthread" \
./configure --disable-gui --prefix=/storage/makemkv

make -j"$(nproc)" out/libmmbd.so.0 out/libdriveio.so.0 out/libmakemkv.so.1
```

The linker option hides symbols from static archives, reducing the risk of symbol collisions with Kodi's own libraries.

### 6. Verify the resulting binaries

Run this check on the Ubuntu build host. It prints one summary line per library.
Each line shows the embedded library name (SONAME), the highest referenced
glibc version and the direct dependencies. Only run `ldd` on trusted binaries.

```sh
(
    set -e
    export LC_ALL=C
    cd ~/makemkv/2.1/makemkv-oss-2.1.1
    for f in out/libmmbd.so.0 out/libdriveio.so.0 out/libmakemkv.so.1; do
        dyn=$(readelf -d "$f")
        versions=$(readelf -V "$f")
        glibc=$(printf '%s\n' "$versions" | grep -oE 'GLIBC_[0-9.]+' | sort -Vu | tail -1)
        printf '%s\n' "$dyn" | awk -F '[][]' -v v="$glibc" '
            /\(SONAME\)/ { name=$2 }
            /\(NEEDED\)/ { deps=deps " " $2 }
            END { print name, v, "| " substr(deps,2) }'

        printf '%s\n' "$dyn" | grep -E 'RPATH|RUNPATH' || :
        report=$(ldd -r "$f" 2>&1) || { printf '%s\n' "$report" >&2; exit 1; }
        printf '%s\n' "$report" | grep -E 'not found|undefined symbol|relocation error' || :
    done
)
```

Expected output from the reference build (dependency order may vary):

```text
libmmbd.so.0 GLIBC_2.38 | libstdc++.so.6 libc.so.6
libdriveio.so.0 GLIBC_2.15 | libstdc++.so.6 libc.so.6 libgcc_s.so.1
libmakemkv.so.1 GLIBC_2.44 | libstdc++.so.6 libz.so.1 libexpat.so.1 libm.so.6 libc.so.6 libgcc_s.so.1
```

Expect exactly three lines. The highest referenced version, `GLIBC_2.44`,
matches the glibc version on the tested LibreELEC x86-64 system.
Investigate any extra search path (`RPATH` or `RUNPATH`), missing library, undefined symbol or relocation error before installation. If needed, run `ldd -r` without the filter on the affected file.
The filters control what is printed. A zero shell exit status alone does
not confirm that the output matches.

Check both libraries for common OpenSSL and FFmpeg symbol prefixes:

```sh
(
    set -e
    cd ~/makemkv/2.1/makemkv-oss-2.1.1
    for f in out/libmmbd.so.0 out/libmakemkv.so.1; do
        symbols=$(nm -D --defined-only "$f")
        printf '%s\n' "$symbols" | awk -v file="$f" '
            $NF ~ /^(OPENSSL_|EVP_|CRYPTO_|avcodec_|avutil_|av_|swr_)/ { print file, $NF }'
    done
)
```

**Expected output: none.** Any line identifies the library and a potentially
unintended export. This check covers the listed prefixes only.

No dynamic OpenSSL or FFmpeg dependency should remain. In the reference build, `libmmbd` was about 67 KiB and `libmakemkv` about 25 MiB.

## Part 2. Install on LibreELEC

### 1. Prepare persistent storage and transfer binaries

**Ubuntu** — Copy the rebuilt libraries and the installed command-line program. The tested setup used legacy SCP (`-O`).

```sh
cd ~/makemkv/2.1/makemkv-oss-2.1.1 || exit 1
ssh root@LibreELEC.local 'mkdir -p /storage/makemkv/bin /storage/makemkv/lib'
scp -O out/libmmbd.so.0 out/libdriveio.so.0 out/libmakemkv.so.1 \
    root@LibreELEC.local:/storage/makemkv/lib/
scp -O /usr/bin/makemkvcon root@LibreELEC.local:/storage/makemkv/bin/
```

**Ubuntu** — Open an interactive SSH session.

```sh
ssh root@LibreELEC.local
```

**LibreELEC** — Run all remaining shell commands in this guide in the SSH session. Reconnect from Ubuntu after each reboot.

```sh
chmod +x /storage/makemkv/bin/makemkvcon
ldd -r /storage/makemkv/lib/libmmbd.so.0
ldd -r /storage/makemkv/lib/libdriveio.so.0
LD_LIBRARY_PATH=/storage/makemkv/lib ldd -r /storage/makemkv/bin/makemkvcon
```

All dependencies must resolve on LibreELEC without undefined symbols.
In particular, libmakemkv and libdriveio must resolve to `/storage/makemkv/lib/`.

### 2. Enable optical-drive SCSI generic access

On the tested system, MakeMKV detected no usable optical drives even though `/dev/sr0` existed. Loading the `sg` kernel module resolved the issue. Configure LibreELEC to load it at boot.

```sh
mkdir -p /storage/.config/modules-load.d
printf 'sg\n' > /storage/.config/modules-load.d/makemkv.conf
```

The file `/storage/.config/modules-load.d/makemkv.conf` should contain only `sg`.

Reboot LibreELEC from Kodi's power menu. Reconnect over SSH and check that the module is loaded.

```sh
lsmod | grep '^sg'
```

### 3. Create a dedicated MakeMKV launcher

LibreELEC's `/etc/profile.d/98-busybox.conf` resets `PATH` and `LD_LIBRARY_PATH`. Kodi's startup script sources `/etc/profile`, so a systemd override of those variables alone is not reliable. Use a wrapper that changes the library search path only for MakeMKV.

```sh
cat > /storage/makemkv/bin/makemkv-wrapper <<'WRAPPER'
#!/bin/sh
export LD_LIBRARY_PATH="/storage/makemkv/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
exec /storage/makemkv/bin/makemkvcon "$@"
WRAPPER
chmod +x /storage/makemkv/bin/makemkv-wrapper
```

### 4. Test MakeMKV independently of Kodi

Insert a Blu-ray disc and run:

```sh
LD_LIBRARY_PATH=/usr/lib /storage/makemkv/bin/makemkv-wrapper -r info disc:0
```

Expected: drive detection, disc information, title enumeration and `Operation successfully completed`. LibreDrive status depends on the drive and firmware.

MakeMKV stores settings and application data in `/storage/.MakeMKV/`. The capitalization and leading dot matter. The program files live in `/storage/makemkv/`.

On the first run, the tested installation downloaded [SDF](https://forum.makemkv.com/forum/viewtopic.php?t=39869), a package of drive-specific data and firmware extensions, and started a 30-day trial.

#### Registration

To continue using MakeMKV after the trial, enter a purchased license key or a valid [official beta registration key](https://forum.makemkv.com/forum/viewtopic.php?t=1053).

```sh
nano /storage/.MakeMKV/settings.conf
```

Add or update the following line, replacing the placeholder with your key. Keep this file private.

```ini
app_Key = "YOUR-LICENCE-KEY"
```

### 5. Configure libbluray to use libmmbd

The tested version of libbluray supports `LIBAACS_PATH` and `LIBBDPLUS_PATH`. The filename below is specific to the tested image. If it differs on your system, use `ls /usr/lib/libbluray.so*` to locate the installed library.

```sh
strings /usr/lib/libbluray.so.4.0.0 | grep -Ei 'libmmbd|LIBAACS_PATH|LIBBDPLUS_PATH'
```

The libbluray POSIX loader appends `.so.0` to the supplied library basename. Do not include `.so.0` in the environment variable values. The MakeMKV `MAKEMKVCON` variable selects the launcher.

Create a persistent Kodi systemd drop-in:

```sh
mkdir -p /storage/.config/system.d/kodi.service.d
cat > /storage/.config/system.d/kodi.service.d/makemkv.conf <<'CONF'
[Service]
Environment="MAKEMKVCON=/storage/makemkv/bin/makemkv-wrapper"
Environment="LIBAACS_PATH=/storage/makemkv/lib/libmmbd"
Environment="LIBBDPLUS_PATH=/storage/makemkv/lib/libmmbd"
CONF

systemctl daemon-reload
systemctl cat kodi.service
systemctl restart kodi.service
```

Verify the running Kodi process environment:

```sh
tr '\0' '\n' < /proc/$(pidof kodi.bin)/environ | \
    grep -E '^(MAKEMKVCON|LIBAACS_PATH|LIBBDPLUS_PATH|LD_LIBRARY_PATH)='
```

Check for `MAKEMKVCON`, `LIBAACS_PATH` and `LIBBDPLUS_PATH` with the values from the drop-in. The command also displays Kodi's existing `LD_LIBRARY_PATH` if set. The wrapper preserves Kodi's own search path, including any JRE add-on directories.

### 6. Enable Blu-ray Java menus

In Kodi, open the official LibreELEC add-ons repository, select **Program add-ons** and install **JRE Zulu**. Restart LibreELEC. The tested system required a restart before Java menus worked.

## Part 3. Verify playback in Kodi

1. Insert the disc used for the command-line test. Start playback from Kodi's disc menu.
2. Select the Blu-ray menu option if Kodi prompts you. On a disc with a BD-J menu, check that the menu appears and responds to navigation.
3. Start the main feature. Confirm that video and audio play, then stop playback and return to Kodi.
4. Repeat playback and check for the process issue below.

If the command-line test succeeds but Kodi playback fails, recheck the running Kodi process environment in Part 2, step 5. If the feature plays but Java menus fail, check the JRE add-on and confirm that the disc uses BD-J.

## Known issues and limitations

### Unreaped MakeMKV child processes

After stopping playback, `makemkvcon` can remain as a zombie process whose parent is `kodi.bin`. Repeated playback sessions produced additional zombies.

```sh
for p in $(pidof makemkvcon); do
    echo "PID: $p"
    grep -E '^(Name|State|PPid):' /proc/$p/status
done
```

`State: Z` means the process has already exited. Killing it cannot remove it. A workaround is to restart Kodi when no playback is active:

```sh
systemctl restart kodi.service
```

Source inspection identified `CMMBDConn::terminate()`, `CApClient::AppExiting()` and the `ApSpawnApp()` launcher. The built MMBD library imports `posix_spawn()` but no wait-family function was found in its dynamic imports. The launcher may be failing to collect the child’s exit status. The exact cause remains unconfirmed. No process-management source patch has been applied. Do not globally ignore SIGCHLD or reap arbitrary Kodi children.

## Rollback

### Disable the Kodi integration

Stop playback, remove only the MakeMKV drop-in, and restart Kodi:

```sh
rm /storage/.config/system.d/kodi.service.d/makemkv.conf
systemctl daemon-reload
systemctl restart kodi.service
```

Kodi will use its default libbluray configuration again. This leaves the MakeMKV files and boot configuration in place.

### Remove the remaining installation

If this guide created `/storage/.config/modules-load.d/makemkv.conf`, remove it to undo automatic loading of `sg` on subsequent boots.

```sh
rm /storage/.config/modules-load.d/makemkv.conf
```

Remove `/storage/makemkv/` only if all its contents belong to this installation. Restore any files you backed up before installation.

**Keep `/storage/.MakeMKV/` unless you intend to erase your settings, registration key and application data.** Back it up before deleting it. If you installed JRE Zulu solely for this setup, you can uninstall it through Kodi.

## References

- [MakeMKV Linux downloads and build instructions](https://forum.makemkv.com/forum/viewtopic.php?f=3&t=224)
- [MakeMKV beta registration key](https://forum.makemkv.com/forum/viewtopic.php?t=1053)
- [FFmpeg source releases](https://ffmpeg.org/releases/)
- [VideoLAN libbluray source](https://code.videolan.org/videolan/libbluray)
- [LibreELEC](https://libreelec.tv/)

## Future development

A future installation script or LibreELEC add-on could automate the manual steps and provide an uninstall option.
