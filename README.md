# FrameAudio v0.1.0

**Extract explicitly selected audio streams as separate, exact-decoded-sample-verified WAV files.** FrameAudio is a standalone functional CLI for the planned PreserveFrame ecosystem. It never chooses a track for the user, mixes tracks, applies sound processing, changes the source, discards the original, or invents timing offsets.

## Getting started

Requires Python 3.10+, FFmpeg and ffprobe on PATH, with the relevant PCM encoders/decoders, WAV muxer and ashowinfo filter. No Python third-party dependencies. Extract the source ZIP and open a terminal in the extracted folder.

First identify the audio streams:

```sh
python -m frameaudio --version
python -m frameaudio inspect "/local/path/to/clip.mov"
```

Inspect reports **global ffprobe stream indices** (video may be index 0 and audio indices 1, 2, etc.), codecs, declared rate/channels/layout/sample format, timing metadata and supported PCM choices. Then explicitly select each stream and its new output filename:

```sh
python -m frameaudio extract "/local/path/to/clip.mov" --track 1 "/local/output/dialogue.wav" --track 2 "/local/output/room.wav" --report "/local/output/extraction.json"
```

Windows equivalent:

```powershell
py -3 -m frameaudio inspect "D:\Media\C0001.MP4"
py -3 -m frameaudio extract "D:\Media\C0001.MP4" --track 1 "D:\Audio\C0001_track1.wav" --report "D:\Audio\C0001_extract.json"
```

Example indices must be replaced with those actually displayed by inspect. Output parent directories must already exist. Each `--track STREAM_INDEX OUTPUT_WAV` selects one stream and exact new WAV filename; repeat for different indices. Every verified WAV gets a JSON offset/verification sidecar named `OUTPUT_WAV.frameaudio.json`. The optional aggregate report is new JSON. All outputs must be absent, including sidecars. The input must be an explicit regular local file; symlink/reparse-point paths, URLs, playlists, concat manifests and unlisted container demuxers are refused. No network transfers, scans or hidden source selections.

Exit 0: all selected outputs verified. Exit 2: at least one track held (other independently verified track outputs may remain). Exit 1: invalid input/dependency/index/format plan/output collision or other batch error. Exit 130: interrupted before pair publication. A publication interrupted after a verified WAV appears is held for manual recovery instead of deleting that WAV or overwriting a sidecar.

## What is preserved

- Native **declared sample rate and channel count/layout**, with no `-ar`, `-ac`, channel mixing, gain, dither, normalization or noise reduction. Declared and decoder-observed layouts/rates/counts are checked; actual changes are held. WAV may represent ordinary source-declared mono or stereo by the usual implicit layout instead of an explicit channel mask; the sidecar marks that case rather than pretending a mask survived. For both unspecified layouts, the tool verifies matching ordered channel samples and reports unspecified (never proposes a speaker arrangement).
- Output PCM type follows the decoder's sample format. Supported canonical formats: unsigned 8-bit, signed 16/32-bit, float32 and float64; planar input is packed interleaved without mixing. Known 24-bit PCM or 24-bit decoded raw precision uses PCM24 WAV, checked at signed-32 canonical precision (including low bits). Known native signed-32, float32 and float64 are retained, not silently converted to 16-bit. Big-endian integer PCM can be represented as little-endian PCM with the exact decoded sample integers. Unsupported/unknown native sample formats and incompatible layout/metadata are held.
- Compressed audio (e.g. AAC/FLAC) is **decoded to PCM**, not copied as compressed packet bytes. Its decoded canonical representation is the verification target; no claims that lost information was restored or that compressed packet bitstreams are reproduced. Float PCM overs and signed zero remain part of the exact canonical comparison.

## Verification and timing sidecar

The source stream is independently decoded into canonical little-endian packed PCM and streamed through SHA-256; decoded byte count is measured and matched against sample-frame counts observed from FFmpeg `ashowinfo`. A WAV is encoded into private staging, probed for precisely one audio stream with the correct PCM codec/rate/channel count/layout, decoded to the same canonical PCM and independently hashed. FrameAudio compares the two canonical SHA-256 values, bytes, sample-frame and scalar-sample counts, and canonical format. Anything unequal is held rather than published. Only after exact comparison does an atomic no-clobber operation publish the verified WAV. Its complete file SHA-256 is rechecked. The JSON sidecar carries the matched hashes/counts, original and output PCM metadata, track index, file SHA-256 and timing details.

The sidecar preserves source stream's time_base, start_pts, exact rational start_pts × time_base when available, ffprobe's reported stream start time/duration, container start, and reported relative offset (exact rational operations on available metadata). It also includes FFmpeg `-copyts ashowinfo` first/last observed decoder filter PTS/time; these are **filter-timebase observations**, not original stream timestamp ticks, and printed times may be rounded. Unknown values remain null.

**A standalone WAV starts at its first decoded sample, not at the source video timeline's nonzero or negative offset.** FrameAudio deliberately does not pad/trim to position audio, synthesize gaps, rewrite WAV timeline origin, embed or claim a BWF timestamp, or recreate source timecode. The sidecar preserves offset evidence for editorial relinking, but it does not replace an edit/timestamp-discontinuity map. A sample hash proves ordered decoded sample equality, not source video timing or sync. Container or codec edit lists/priming/padding influence what FFmpeg actually decodes; the resulting decoder sequence is exactly what is compared.

Example verification fields:

- `source_canonical.sha256` and `output_canonical.sha256`
- `decoded_sample_frames` (one sample per channel per frame), `decoded_scalar_samples`
- `decoded_samples_exact_match` true only for exact comparison
- `verified_native_sample_rate_hz`, `verified_channel_count`, `layout_verification`
- `wav_sha256` (entire verified WAV file, including header)
- `source_stream.offset` and decoder observations; source/container timing metadata distinguished

## Safety and release boundaries

Source file identity, size and modification timestamp are checked between analysis/extraction/verification phases. No source file content or metadata is written; OS access timestamp may update naturally on reads. Do not run against files actively being edited or adversarial path modifications. Stat checks and canonical hashes do not constitute a full source-file integrity certification, and the tool does not hash unused video or other audio streams.

Destination staging is created in an isolated new directory on the destination volume, and WAV/RF64 is encoded to a new file (`-rf64 auto` supports larger files where the installed FFmpeg supports it). No existing final output is replaced. Windows uses no-clobber rename; POSIX uses atomic hard-link creation. Unsupported no-clobber filesystems (e.g. some FAT/exFAT/network volumes on POSIX) are held, not worked around by unsafe rename. Use a compatible local volume. PCM files and sidecars are flushed; directory durability across hardware power loss depends on the filesystem. Pair publication uses two distinct filename operations; if a collision or interruption occurs after WAV publication, staging is retained and the partial outcome reported, never silently deleting the verified waveform or overwriting existing sidecars. Retain the source, and inspect recovery files and matching checksums before manual cleanup.

No GUI, installer, source editing, audio repair/quality judgement, timeline placement, automatic mixdown or public distribution in this functional v0.1.0. Local Linux Python 3.12 and FFmpeg 7.1.6 tested. Windows/Linux Python 3.10 and 3.12 CI configuration included; hosted CI, physical card/drive, Mac and real Windows hardware are not claimed as verified.

## Test

```sh
python -m unittest discover -s tests -v
```

Tests synthesize short technical sample patterns and signals only, including PCM8, PCM16, PCM24, PCM32, float32/64 overs and signed zero, AAC/FLAC decoding, explicitly declared six-channel layout, video with separate audio tracks and distinct nonzero offsets, hash mismatch hold, exact SHA/count checks, output/sidecar collision handling, source preservation, and actual CLI inspect/extract with sidecar/report.

## Rights

Public availability alone does not grant an open-source license. No private source footage, music, logos or other assets, and no third-party software are bundled. The project's owner reserves license and distribution choices.
