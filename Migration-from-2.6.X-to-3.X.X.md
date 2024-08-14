Version 3.0.0 introduces dynamic endpoints. 

Thanks to dynamic endpoints, streamers are not longer specific to an output (SRT, RTMP, File,...), the `DefaultStreamer` will infer the output from the parameter passed to `open`.

Thus, specific streamers such as:
- `CameraSrtLiveStreamer`
- `CameraRtmpLiveStreamer`
- `CameraMp4FileStreamer`
- ...
have been removed in favor of the streamer with dynamic endpoint:
- `DefaultCameraStreamer`
- ...

# Packages

Packages have been moved from `io.github.thibaultbee` to `io.github.thibaultbee.streampack`.

## Core
The package is now `io.github.thibaultbee.streampack:streampack-core:3.X.X`.

Classes from core has been moved from `io.github.thibaultbee.streampack` to `io.github.thibaultbee.streampack.core`.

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
- `AudioOnlyXXXStreamer` -> `DefaultAudioOnlyStreamer`
- `CameraXXXStreamer` -> `DefaultCameraStreamer`
- `ScreenRecorderXXXStreamer` -> `DefaultScreenRecorderStreamer`

## `connect`/`disconnect`/`setFile`

`connect`/`disconnect`/`setFile` are replaced by `open()` and `close()`

## Bitrate regulator 

Instead of passing the regulator to the `SrtLiveStreamer`, use `addBitrateRegulatorController` and `removeBitrateRegulatorController` APIs.

