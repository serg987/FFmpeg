> ## About this fork (Allwinner A527 / A523 Cedrus, cache-hints branch)
>
> This is a fork of [Kwiboo's `v4l2-request-n8.1`](https://github.com/Kwiboo/FFmpeg/tree/v4l2-request-n8.1)
> V4L2 Request API hwaccel work (H.264, HEVC, MPEG-2, VP8, VP9, AV1), rebased onto the
> FFmpeg `n8.1.2` release. The `cedrus-cache-hints` branch adds two commits on top:
>
> * `hwcontext_v4l2request`: request `V4L2_MEMORY_FLAG_NON_COHERENT` for CAPTURE buffers when
>   the driver reports `V4L2_BUF_CAP_SUPPORTS_MMAP_CACHE_HINTS`.
> * a `cache_hints=auto|always|never` device option (e.g. `-init_hw_device v4l2request=...:cache_hints=never`)
>   to opt out for zero-copy pipelines that never read frames with the CPU.
>
> **What it achieves:** the Cedrus video engine on A527/A523 boards (Radxa Cubie A5E, Orange Pi 4A,
> Avaota A1) normally decodes into coherent, write-combined buffers, which makes CPU readback
> (`hwdownload`) extremely slow (4K: ~8.5 fps, slower than software decode). With cached CAPTURE
> buffers, decode plus readback is about 3.1x faster (4K ~26 fps, 1080p ~108 fps on a Cubie A5E),
> with bit-exact output. Decode-only throughput is about 4-6% lower, hence the opt-out option.
>
> **Requirements:** this only works with an Armbian kernel (6.18 or 7.3) that carries the kernel side
> of the change, [armbian/build#11717](https://github.com/armbian/build/pull/11717)
> (A523-gated cache hints plus the videobuf2 dmabuf cache-sync fixes). It is planned for the
> Armbian 27.02 release and is not in an official release yet, so until then you need to apply the
> patches manually or use a rolling/nightly Armbian build that already includes it. On kernels
> without it, FFmpeg sees no cache-hints capability and falls back to the normal coherent buffers,
> so nothing changes.
>
> Everything below is the unmodified upstream FFmpeg README.

FFmpeg README
=============

FFmpeg is a collection of libraries and tools to process multimedia content
such as audio, video, subtitles and related metadata.

## Libraries

* `libavcodec` provides implementation of a wider range of codecs.
* `libavformat` implements streaming protocols, container formats and basic I/O access.
* `libavutil` includes hashers, decompressors and miscellaneous utility functions.
* `libavfilter` provides means to alter decoded audio and video through a directed graph of connected filters.
* `libavdevice` provides an abstraction to access capture and playback devices.
* `libswresample` implements audio mixing and resampling routines.
* `libswscale` implements color conversion and scaling routines.

## Tools

* [ffmpeg](https://ffmpeg.org/ffmpeg.html) is a command line toolbox to
  manipulate, convert and stream multimedia content.
* [ffplay](https://ffmpeg.org/ffplay.html) is a minimalistic multimedia player.
* [ffprobe](https://ffmpeg.org/ffprobe.html) is a simple analysis tool to inspect
  multimedia content.
* Additional small tools such as `aviocat`, `ismindex` and `qt-faststart`.

## Documentation

The offline documentation is available in the **doc/** directory.

The online documentation is available in the main [website](https://ffmpeg.org)
and in the [wiki](https://trac.ffmpeg.org).

### Examples

Coding examples are available in the **doc/examples** directory.

## License

FFmpeg codebase is mainly LGPL-licensed with optional components licensed under
GPL. Please refer to the LICENSE file for detailed information.

## Contributing

Patches should be submitted to the ffmpeg-devel mailing list using
`git format-patch` or `git send-email`. Github pull requests should be
avoided because they are not part of our review process and will be ignored.
