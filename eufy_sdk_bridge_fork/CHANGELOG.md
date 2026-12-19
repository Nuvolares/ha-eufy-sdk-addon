# Changelog

## 1.4.8

- Bridge `93b646a`: camera sirens work behind the NVR S4. The SDK sent the siren command as a raw P2P
  message that the NVR's portal channel refuses ("p2p-int-string is not routable"), so no siren sounded.
  It now uses the portal form the SDK already uses behind a HomeBase S1 Pro.

## 1.4.7

- Bridge `5509994`: the eufyCam S4's second (PTZ) lens is back as its own camera. After the S4 was
  re-paired, the NVR sends only the main lens instead of both lenses stitched into one picture.
- New option `nvr_dual_lens_models` (default `T8172`): models whose second lens gets its own camera.

## 1.4.6

- Bridge `12b2cc8`: "Take screenshot" waits up to 55 s on its first try (it gave up after 20 s,
  before a camera behind the NVR had finished waking), and tries a second time only when a quick failure
  leaves time, all within the 75 s Home Assistant waits for the button.

## 1.4.5

- Bridge `75fc918`: cameras behind the NVR get 45 s (was 20 s) to send their first live frame. A
  battery camera woken through the NVR in the cold often needed longer, so "Take screenshot" did
  nothing and live view could fail. Change it with the `NVR_WARM_TIMEOUT_MS` environment variable.

## 1.4.4

- 1.4.3 still built bridge `5ad228a`: `build.yaml` kept the old `BRIDGE_REF`, and the Supervisor builds
  with it. Both pins now name `b8b35a9`, so "Take screenshot" really gets its second try.

## 1.4.3

- Bridge `b8b35a9`: "Take screenshot" gets a second, longer try (40 s keyframe wait) when the first
  times out. A camera slow to wake behind the NVR, such as the SoloCam S340, kept its old picture before.

## 1.4.2

- `nvr_extra_media_models` now defaults to `T8172,T8180`: the SoloCam E50 (T8180) paired to an S4 NVR
  gets live video through the NVR. Without it the camera stayed on "connecting" (P2P session to the NVR
  timed out). Only new installs get the new default: an existing install keeps its saved value, so add
  `T8180` there by hand. No bridge change.

## 1.4.1

- Bridge `5ad228a`: the second try of a battery camera's timed still waits 40 s for a clean picture
  instead of 20 s. An awake eufyCam S3 Pro behind the NVR often needs longer, so its refresh failed.

## 1.4.0

- Removed the option `nvr_extra_dual_lens`. The NVR sends the eufyCam S4's two lenses as one stitched
  picture, so the separate second lens only repeated it. The S4 is now one camera showing both lenses.
  The S4 Max PoE keeps its two lenses (the SDK's own list). Bridge `1f20c40`.

## 1.3.1

- Bridge `81b5a04`: the H.264 live view no longer fails on a picture whose scaled height is odd. The NVR
  sent the eufyCam S4 as one stitched frame of both lenses (1920x2171), and the encoder refused it.

## 1.3.0

- Bridge `42bc029`: a timed still refresh (`mode=live`) of a battery camera gets a second try, since a
  camera behind the NVR (S3 Pro) can take longer than the SDK's fixed 20 s to wake. Fewer log lines.
  Pair with integration 1.2.0, which also refreshes the second (PTZ) lens.

## 1.2.0

- New option `mains_powered_models` (default `T8214`): those models count as mains-powered although they
  report a battery, e.g. a doorbell on a transformer. They get normal live streams (HLS) without the
  45 s battery limit, and live stills. Their battery level sensor stays. Bridge `7a5e7c0`.

## 1.1.0

- Bridge `287a456`: a live still taken on request (`mode=live`) is kept, so the camera tile shows it.
  Needed by the integration's new "Refresh battery camera stills" option (integration 1.1.0).

## 1.0.0

- Own version numbers from here on (they no longer follow upstream's). Based on upstream add-on
  `dev` and Nuvolares/ha-eufy-sdk-bridge `f7a9ce2` (upstream bridge `dev` + fork changes), SDK `0.6.0-beta.72`.
- Regular add-on icon and logo instead of the dev ones.

## 0.9.0-fork.4

- New option `nvr_extra_dual_lens` (default on): the extra NVR models (T8172, eufyCam S4) also get their
  second, PTZ lens as its own camera, like the S4 Max PoE. Experimental.

## 0.9.0-fork.3

- H.264 copy (`_h264`) now transcodes from the bridge feed itself. Before, an H.265 camera opened
  cold for the first time could load forever: the copy locked onto the H.264 stand-in picture.

## 0.9.0-fork.2

- Fix install failing with "exit code: 127": the Supervisor built on its own base image (no Node)
  instead of build.yaml's `build_from`. The Dockerfile now has a fixed `node:24-alpine` base.

## 0.9.0-fork.1

- Fork of the upstream dev add-on, built locally from Nuvolares/ha-eufy-sdk-bridge (upstream `dev` +
  fork changes) with the eufy-sdk pinned to `0.6.0-beta.72`.
- New options: `nvr_extra_media_models` (default `T8172`), `h264_twin`, `h264_width`.
- `go2rtc_enable: false` now actually disables the bundled go2rtc.
