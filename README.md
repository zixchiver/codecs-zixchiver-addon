# Codecs ZIXchiver Addon

The sound of films that many phones can't play, for the video player of [ZIXchiver](https://github.com/wahyu6070/zixchiver) and
[zimux](https://github.com/wahyu6070/zimux), and for ZIXchiver's music player.

- AC3 and E-AC3
- DTS and DTS-HD
- TrueHD
- ALAC and MPEG Layer 2 music

What the phone can play itself, it goes on playing itself.

## Install

In the app: **Settings > Addons > Codecs > Install**. Or download the APK from the
[latest release](https://github.com/zixchiver/codecs-zixchiver-addon/releases/latest) and open it.

Needs **ZIXchiver 2.1** or **zimux 1.5.0**, or newer. The addon has nothing to open: play a film.

## Good to know

- Sound with more than two channels is mixed down by Android to what your phone or headphones have.
- When a film changes its channels on the way, as recordings of TV do, it goes on with those that it began with.
- Object sound (Atmos, DTS:X) plays as the surround sound it is built on.

## FFmpeg

This addon contains libraries of [FFmpeg](https://ffmpeg.org) 8.1.4, under the
[LGPL version 2.1 or later](https://www.gnu.org/licenses/old-licenses/lgpl-2.1.html): `libavcodec`, `libavutil` and `libswresample`, unchanged, as shared
libraries of their own. Their source is beside the APK in each release, and at <https://ffmpeg.org/releases/ffmpeg-8.1.4.tar.xz>
(SHA-256 `8155bdaf6640bfcec206d543a152832d1737a225eb64edf7d9e4f912f0f04bac`). They were built with the Android NDK 27 and

```
--disable-everything --disable-autodetect --disable-programs --disable-doc --disable-debug --disable-network
--disable-avdevice --disable-avformat --disable-avfilter --disable-swscale --enable-shared --disable-static --enable-pic
--enable-decoder=ac3,eac3,dca,truehd,alac,mp2float --extra-ldflags="-Wl,-z,max-page-size=16384"
```

## Problems

Please open an [issue](https://github.com/zixchiver/codecs-zixchiver-addon/issues) with the version of the addon and of the app, your phone,
and what kind of sound the film has.

Dolby, DTS and their names for sound are trademarks of their owners, who have nothing to do with this addon.
