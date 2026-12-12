**Pinch to Full Screen: pinch open hides the controls and fits the window, a further pinch zooms, pinch closed steps back (2026-12-12, branch `pinch-to-fill` from `rebuild/upstream-0.7` at 7327a7a).**

Andrew uses the App Store Sill on his iPhone and missed one thing from his fork (0d2fd09, c7e4eb4): pinch out
to go full screen (hide the bar, fill the screen, size the Mac window to the device), then a further pinch
zooms; pinch closed steps back, out of the zoom first, then the bar returns. Built on upstream's Pinch
(PinchRouting, StreamZoom.Stroke) and Full Screen (FullScreenPolicy), not a replacement of either.

What it does:
- Settings › This ‹device›: a switch, Pinch to Full Screen, under Pinch, off unless turned on
  (`Sill.pinchFills`, `-Sill.pinchFills 1`). It is a step in front of whichever Pinch choice is set, so a
  switch rather than a third segment.
- PinchRouting.screenStep, the one pure rule: with the switch on and nothing zoomed, a pinch open fills while the
  controls show, a pinch closed shows them while they are hidden; otherwise the pinch zooms as before.
- StreamZoom.Stroke takes `screenOn` at its first finger: a pinch the asked way (spacing changed more than the
  fingers turned) is `Owner.screen`, said once (`screenPinched`), and zooms nothing and sends the Mac nothing.
- The input view reads it, and StreamScreen's `screenPinched` runs Full Screen's own hide and show
  (`hideChrome`, `showChrome`: same guards, hint and VoiceOver). A fill sets a window's Aa to 1× when it was
  never set, so the Mac fits the window to the full-screen viewport and follows the device from then on
  (Andrew's "each window starts at 1×"). The Desktop only hides the bar.
- Zoom on ‹Mac›: the app's zoom is not reported back, so the input view keeps an estimate (`macZoom`, the net
  magnify sent since the fill); over 1×, a pinch closed goes to the app before it brings the controls back.

Not done: the old two-finger double-tap keyboard (not asked for); a pad or connected trackpad's pinch never
fills (fingers on the picture only).

Verified: `Tests/checks/pinch-routing/run.sh` and `stream-zoom/run.sh` pass with the new checks; their mutants
(4 new in pinch-routing, 5 in stream-zoom) are all caught; the iOS app builds for the simulator (CI's command); `Tests/checks/run-all.sh`.

Untested, for a real device: the feel of the threshold (12 pt, upstream's) between a fill and a zoom; the Mac
window's resize as the controls hide and come back; `macZoom`'s estimate against an app that stops zooming
before the fingers do (Maps, Safari); the iPhone Duo's poses and VoiceOver's announcements.
