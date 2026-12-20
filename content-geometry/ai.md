# Kodi content geometry: setup data for AI assistants

Source guide: https://malard.github.io/xbmc/content-geometry/
Applies to: Kodi v23 (master after xbmc/xbmc#30686). The `fillandclip` view mode needs xbmc/xbmc#31485.

## What it is

Kodi measures where the picture sits inside the video frame (the "content geometry"), so black bars
encoded in the video are known and removed, and the view mode is applied to the real picture.
It replaced the Zoom view modes, the zoom amount slider and "Minimise black bars". All of it is
off by default, and the settings are at the Advanced settings level.

## Ask the user one question

"Is this a TV or monitor, or a projector on a screen wider than 16:9 (a scope screen)?"
Then ask, for a TV: "Would you rather see the whole picture (some bars) or never see bars
(edges trimmed)?" Default to the whole picture (`normal`).

## Recipe: TV or monitor

Settings (JSON-RPC `Settings.SetSettingValue`, or the GUI path given):

| Setting id | Value | GUI |
|---|---|---|
| videoscreen.rasteraspect | 0 | Screen aspect ratio = Same as the display |
| videoscreen.extractcontentgeometry | true | Detect content aspect ratio |
| videoscreen.livecontentgeometry | true | Rescale the picture as its aspect ratio changes |
| videoscreen.contentgeometryonscan | true (optional; recommended on Android) | Measure titles away from playback |

GUI path for all of these: Settings > System > Screen & aspect ratio (settings level Advanced).

View mode (per playback over JSON-RPC: `Player.SetViewMode {"viewmode": "<value>"}`; as the
default for every video: in the GUI only, during playback: Video settings > View mode, then
"Set as default for all media"):

| User wants | viewmode value | GUI label |
|---|---|---|
| Whole picture, no unneeded bars (recommended) | normal | Normal |
| Never any bars, edges trimmed exactly as needed | fillandclip | Fill and clip |
| Lose thin bars by a small stretch, never crop | stretchtofill | Stretch to fill |

`stretchtofill` stretches only when the mismatch is within `videoplayer.stretchtofill`
(integer percent, 0-20, default 10; Settings > Player > Videos > Stretch to fill limit). A 2.40
film on a 16:9 screen needs ~35%, so it is left alone: use `fillandclip` for that.

Example calls:

```json
{"jsonrpc":"2.0","id":1,"method":"Settings.SetSettingValue","params":{"setting":"videoscreen.extractcontentgeometry","value":true}}
{"jsonrpc":"2.0","id":2,"method":"Settings.SetSettingValue","params":{"setting":"videoscreen.livecontentgeometry","value":true}}
{"jsonrpc":"2.0","id":3,"method":"Player.SetViewMode","params":{"viewmode":"fillandclip"}}
```

## Recipe: projector on a scope (2.40) screen

| Setting id | Value | GUI |
|---|---|---|
| videoscreen.rasteraspect | 240 (the screen ratio x 100: 185, 200, 220, 235, 240, 255, 276...) | Screen aspect ratio |
| videoscreen.extractcontentgeometry | true | Detect content aspect ratio |
| videoscreen.livecontentgeometry | true | Rescale the picture as its aspect ratio changes |
| videoscreen.contentgeometryonscan | true | Measure titles away from playback (masking then knows the shape before the first frame) |
| videoscreen.osdplaying | 1 if the screen has masking or an anamorphic lens, else 0 | Lay the OSD out against: 1 = The picture, 0 = The whole screen |
| videoscreen.variablecontentgeometry | 0 = Use envelope ratio + bars (never crop), 1 = Use dominant ratio + clip | Variable aspect ratio content |
| videoscreen.guikeepshape | true only for a skin with a single 16:9 layout | Maintain original OSD aspect ratio |

First have the user run Settings > System > Screen & aspect ratio > Screen alignment and align
the projector optically to the 2.40 frame. With a screen ratio set, only `normal` (and custom)
view modes apply; others act as Normal, and `videoplayer.stretchtofill` / `videoplayer.stretch43`
are disabled.

Automation (masking, lens memory): subscribe to `Player.OnContentGeometryChange` over the TCP
JSON-RPC interface; `Player.SetGeometry`, `Player.SetDeclaredAspectRatio`,
`VideoLibrary.RefreshContentGeometry`. Reference: https://malard.github.io/xbmc/screen-aspect-ratio/

## Retired modes -> replacement

| Retired | Replacement |
|---|---|
| Zoom (to fill a widescreen film) | fillandclip |
| Zoom (to fix a small picture boxed in bars on all sides) | normal with detection on |
| Zoom amount slider / custom zoom | fillandclip |
| Zoom 110% width, Zoom 120% width | normal or fillandclip (no partial mode, by design) |
| Wide zoom, Stretch 16:9 non-linear | normal, or stretch16x9 |
| Minimise black bars (videoplayer.errorinaspect) | stretchtofill |

## Troubleshooting

- Settings not visible: settings level must be Advanced (Expert for lead-in/out and
  `videoscreen.livegeometrynarrow`).
- Live detection reads software-decoded, DXVA (Windows) and VideoToolbox (Apple) frames only.
  On Android with hardware decoding it does not run: set `videoscreen.contentgeometryonscan` true
  so library titles are measured ahead of playback.
- Ahead-of-time measurement skips DVDs and internet streams, and needs the item in the library.
- Picture briefly shrinks on dark scenes: raise `videoscreen.livegeometrynarrow` (frames, 1-10).
- A channel with squashed/stretched people sends the wrong shape: use `stretch16x9` or
  `stretch4x3` for it; there are no bars to measure.
- A title measured wrongly: `VideoLibrary.RefreshContentGeometry` with depth thorough, or pin it
  with `Player.SetDeclaredAspectRatio`.
