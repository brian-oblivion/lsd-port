# Task 26: ambient occlusion

*Done in the overview session, 2026-10-13 (no handover): `occlusion =
off | subtle | strong`, psyz's `Psyz_VideoSetAmbientOcclusion`; what was
found and measured is in `docs/design.md`, "Ambient occlusion".*

The operator asked, with tasks running out, about the lighting other ports
add with ray tracing. Ray tracing doesn't fit this game: psyz's GPU sees
only screen-space polygons, the lighting is baked into vertex colours and
there are no lights to trace. Screen-space ambient occlusion (soft shade
where surfaces meet, from a depth buffer) was suggested instead; a preview
built offline from real Kyoto frames (polygon dumps rasterised in Python)
was shown, and the operator asked for it to be built and judged later.

Like every port option it defaults to the console's picture and changes
drawing only.

## Open

- D3D12 (Windows): its shaders need a DXC that runs here
  (`shaders/build_shaders.sh`; Microsoft's Linux release, a download the
  operator has to allow). Until then `NO_AO_SHADERS` keeps ambient
  occlusion off there.
- Whether to keep it, and the two strengths, are the operator's call
  after trying it.
- Possible later: a half-resolution pass if it costs too much at 8x, and
  sprites (which have no depth now).
