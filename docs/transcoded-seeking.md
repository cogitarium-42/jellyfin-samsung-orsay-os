# Seeking during transcoded playback

On a 2014 Samsung H7000, the viewer reports that seeking fails when
Jellyfin transcodes. The cause is unconfirmed. The goal is reliable forward
and backward seeking with accurate progress, subtitles and resume position.
Keep direct play working. Start with the Orsay client and stock Jellyfin
server over HTTP. DLNA and TV firmware changes are outside this experiment.

## Reproduce and isolate

1. Start with the [original 2.2.6 ZIP](../Jellyfin_2.2.6_Europe_20230928.zip).
   Extract it into a separate working directory and keep the ZIP for rollback.
   The player sources are under `app/javascript/Gui/GuiPlayer/`. Use ES5.
2. Record the server version and actual playback mode. Compare direct play,
   audio-only conversion, stream copy and full transcoding. For a controlled
   full transcode, try H.264 High 4.1, 8-bit, up to 1080p30, AAC stereo in
   MPEG-TS. Verify the output in the server's FFmpeg log.
3. At 10 minutes, skip forward 30 seconds, then back 10. Repeat after
   resuming. Record the actual scene, displayed time and delay to first frame.
   Correlate the requested offset, Samsung callbacks and raw playback clock
   with server requests and FFmpeg start times. Keep logs local. Omit URLs,
   tokens and device IDs.
4. Open the same transcode at 10:30 from a stopped player. Compare with a
   seek to 10:30 and with playback of the server response on another client.
   If the response starts at the wrong scene, check the request and server
   first. If only the in-play seek fails, inspect the stop/restart sequence.

## Client changes to evaluate

- **Mode selection.** `GuiPlayer_Transcoding.js` returns four modes.
  `GuiPlayer.js` lines 142–147 assign only two. Set the mode on every start
  so audio conversion and stream copy cannot inherit the previous mode.
- **Clock origin.** Lines 388–394 and 869–883 add a seek delta to the old
  offset. If Samsung restarts at zero, a jump from 10:00 to 10:30 leaves
  only 30 seconds of offset. Use the absolute target in milliseconds for
  a relative clock. Avoid adding it again if the clock is already absolute.
- **Restart.** Lines 184–195 and 869–883 report playback ended on each
  seek. Separate seeking from final stop, coalesce rapid presses and ignore
  stale callbacks. Request `Stream.ts` with the target in `StartTimeTicks`
  (milliseconds × 10,000). Handle buffering failures without losing control.

If reopening MPEG-TS remains unreliable, test HLS on the TV. Use a
preconverted file as a control. Consider a proxy only if a reproducible
server/player incompatibility remains.

## Acceptance on the TV

Verify forward, backward, rapid repeated and near-boundary seeks across
all four modes. Confirm the scene, progress bar and subtitles agree after
each seek, then stop and resume at the expected position. Record failures
and seek latency against the original ZIP.
