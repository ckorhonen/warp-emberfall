# Emberfall 1.1 verification

Xcode 27.3 built the Mac viewer, tvOS device and simulator Release targets from clean exports. The Mac screen saver and both apps use the same [Metal program](../Resources/Flight.msl).

| Check | Result |
| --- | --- |
| Mac screen saver | Developer ID signature, notarization and stapled ticket verified on the extracted universal arm64 and x86_64 bundle |
| Mac host | Preview and full-size views passed all 11 checks. The pause test waits for pending GPU work and injects a late animation tick before checking the frame count |
| Motion | Landscape and portrait renders remained animated across the 64-second shader clock boundary |
| Mac viewer | Three 960 × 540 PNG exports. The crosswind modes all gave distinct renders at 4.8 seconds |
| Apple TV simulator | The remote test passed for presets, crosswind, color, speed, embers, heat, brightness, sleep, wake, pause and restoration after relaunch |
| Apple TV 4K simulator | Two 3840 × 2160 captures of the Release build showed motion |

[Remote controls](controls.jpg) · [Default flight](preview.jpg)

Metal source SHA-256 `e923df4d950d721f9eb0b0c1d865e00e257c7fafbe5d2148cb9e8120ba928d42`

Rendered 600 frames at 1920 × 1080. Mean GPU time 1.167 ms. The timing covers GPU execution during offscreen capture on the development Mac. A physical Apple TV, a physical Siri Remote, installation through System Settings and the Mac save panel remain untested.
