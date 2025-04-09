The main improvements and changes in version 3.0.0 are:
- dynamic endpoints
- dynamic inputs
- multiple outputs.

# Dynamic endpoints

With dynamic endpoints, streamers are not longer specific to an output (SRT, RTMP, File,...), the
`SingleStreamer` will infer the output from the parameter passed to `open`.

Thus, specific streamers such as:

- `CameraSrtLiveStreamer`
- `CameraRtmpLiveStreamer`
- `CameraMp4FileStreamer`
- ...
  have been removed in favor of the `SingleStreamer`.

Example:

```kotlin
val streamer = SingleStreamer(context = requireContext())
// With a string parameter:
streamer.open("rtmp:://serverip:1935/s/streamKey") // or "srt://serverip:1234" or "file:///path/to/file.mp4"
```

You can also fix the output with the `endpointFactory` of the`SingleStreamer` constructor:

```kotlin
val streamer = SingleStreamer(context = requireContext(), endpointFactory = RtmpEndpointFactory())
// Only RTMP url/parameters will be accepted
```

# Dynamic inputs

With dynamic inputs, streamers are not longer specific to an input (Camera, ScreenRecorder,...), 
you can set the input source with the `setAudioSource` (for audio) and `setVideoSource` (for video) 
of the `SingleStreamer`.

Also, specific streamers such as:
- `Camera*LiveStreamer`
- `ScreenRecorder*LiveStreamer`

have been removed in favor of the `SingleStreamer`.
But, StreamPack comes with factories for `SingleStreamer`:

- `cameraSingleStreamer`: a stream with a camera source
- `screenRecorderSingleStreamer`: a stream with a screen recorder source

# Multiple outputs

Starting from version 3.0.0, StreamPack supports multiple outputs. You can stream to multiple 
independent outputs.

StreamPack comes with:
- `SingleStreamer`: a streamer with a single output
- `DualStreamer`: a streamer with 2 outputs (either live or record) (video on one output, audio on the other)
- `StreamerPipeline`: a streamer with multiple outputs.

# Packages

Packages have been moved from `io.github.thibaultbee` to `io.github.thibaultbee.streampack`.

## Core

The package is now `io.github.thibaultbee.streampack:streampack-core:3.X.X`.

Classes from core has been moved from `io.github.thibaultbee.streampack` to
`io.github.thibaultbee.streampack.core`.

## Views, services

**Views**, **services** are now located in separate packages:

```
// For UI (incl. PreviewView)
implementation 'io.github.thibaultbee.streampack:streampack-ui:3.X.X'
// For ScreenRecorder service
implementation 'io.github.thibaultbee.streampack:streampack-services:3.X.X'
```

# Streamers

As said in the introduction, specific streamers have been removed. Replace them by:

- `AudioOnlyXXXStreamer` -> `AudioOnlySingleStreamer`
- `CameraXXXStreamer` -> `cameraSingleStreamer` factory
- `ScreenRecorderXXXStreamer` -> `screenRecorderSingleStreamer` factory

## `connect`/`disconnect`/`setFile`

`connect`/`disconnect`/`setFile` are replaced by `open()` and `close()`

## Bitrate regulator

Instead of passing the regulator to the `SrtLiveStreamer`, use `addBitrateRegulatorController` and
`removeBitrateRegulatorController` APIs.

# Configuration

## `enableEchoCanceler` and `enableNoiseSuppressor`

`enableEchoCanceler` and `enableNoiseSuppressor` have been removed from `AudioConfig` because it is
a not a generic config but is related to Android `AudioRecord` class. Now, they are enabled by
default. You can remove them when creating the `CameraSingleStreamer` with:

```
val streamer = CameraSingleStreamer(
    context = context,
    audioSourceFactory = MicrophoneSourceFactory()
)
```