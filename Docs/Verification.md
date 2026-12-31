# Emberfall verification

The initial local builds used Xcode 27.3 and a Mac with Metal. The Apple TV tests ran on the tvOS 27.0 simulator at 1920 × 1080.

| Check | Result |
| --- | --- |
| Release app targets | tvOS device SDK, tvOS simulator and macOS compiled from a clean export |
| Screensaver | Universal arm64 and x86_64 bundle. Preview and full-size host tests passed resize, GPU completion, pause and resume |
| Motion | Landscape and portrait captures continued through the 64-second shader clock boundary |
| Mac viewer | Three offscreen PNG exports at 960 × 540. The effect modes also produced distinct GPU images at representative timestamps |
| TV controls | The simulated remote exercised preset changes, crosswind, color, speed, embers, heat, brightness, timer, wake, pause and relaunch |

[Simulator capture](controls.jpg) · [Default renderer frame](preview.jpg)

The Swift apps and the Objective-C saver load identical shader bytes. The SHA-256 of the initial Metal source is `8ec1f07b704c7d3a298b6a9de7d74bb6fd479eb4951f7dfda3194c8a4bb1b66f`.

Measured on the development Mac during offscreen capture, the renderer drew 360 frames at 1920x1080. The mean GPU time per frame was 0.648 ms. This measures GPU execution only. Physical Apple TV frame pacing, thermal behavior and Siri Remote use still need device testing. The saver host ran offscreen. Visible playback through System Settings and the Mac save panel were not exercised.
