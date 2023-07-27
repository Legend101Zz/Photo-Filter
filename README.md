# VidSnapper

> Webcam filter and picture app built on WebRTC getUserMedia and canvas

## Development log

### 2023-06-19
- Guard the read path so the ordering holds across runs.
- Guard the build step so the ordering holds across runs.
- Harden the pagination cursor so the error survives the round trip instead of being flattened.

### 2023-07-27
- Trace the date formatting so the reported count matches the count actually performed.
