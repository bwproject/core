# Multitrack ingest and destination fan-out

This branch is the ProjectBW Core workstream for OBS multitrack ingest, Twitch Enhanced Broadcasting, and Custom RTMP E-RTMP destinations.

## Existing implementation

The current `rtmp/rtmp.go` server uses `github.com/datarhei/joy4`, `conn.Streams()`, a single packet queue per publishing channel, and `avutil.CopyPackets`. It records only `hasAudio` / `hasVideo`; it does not expose a first-class rendition/track model, track identifiers, per-track codec configuration, or negotiated receiver capabilities.

The current `joy4` dependency is therefore a protocol boundary, not just a UI setting. Core must not claim multitrack support until the RTMP parser, demuxer, packet queue, and muxer preserve the required enhanced RTMP track metadata and timestamps.

## Required architecture

1. **Ingest session:** one OBS publishing session, authenticated as today.
2. **Track registry:** stable track IDs, media kind, codec, codec configuration, dimensions, frame rate, bitrate, timestamps, and keyframe state.
3. **Synchronization:** preserve source timestamps and align renditions; reject malformed/duplicate track IDs and report discontinuities.
4. **Destination capability profile:** explicit protocol variant, codecs, track limits, framing, metadata, auth and reconnect semantics. A TCP/RTMP handshake is not capability discovery.
5. **Twitch destination:** Twitch-specific negotiation determines the authoritative track set and encoder settings. Never hardcode 1440p/1080p/720p as guaranteed renditions.
6. **Custom destination:** `classic` emits one H.264 + AAC program; `auto` uses E-RTMP only with an explicitly configured verified profile; `enhanced` requires it and must fail closed if unsupported.
7. **Isolation:** each destination owns its output pipeline, reconnect state, metrics and fallback. One receiver failure must not stop other outputs.
8. **Resource control:** validate aggregate CPU/GPU encoder load, bitrate, memory and track count before starting jobs.

## Implementation gates

- Audit/fork `github.com/datarhei/joy4` before changing the Core RTMP server.
- Define and test the E-RTMP wire contract for OBS ingest and each supported output.
- Add parser/muxer conformance tests with captured, non-sensitive test fixtures.
- Add Core API schema for per-destination policy, profile and negotiated runtime status.
- Keep classic RTMP behavior byte-for-byte compatible where practical.
- Add integration tests for one OBS ingest feeding Twitch plus a Classic RTMP receiver and an E-RTMP test receiver.
- Do not advertise production E-RTMP until Twitch and receiver interoperability tests pass.

## Safety defaults

Missing destination policy means `classic`. Auto mode falls back only to a compatible single H.264 + AAC output. Explicit Enhanced mode never silently downgrades.
