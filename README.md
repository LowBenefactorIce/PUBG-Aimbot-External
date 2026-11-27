# PUBG Aimbot — External

[![Download](https://img.shields.io/badge/Download-Free-38bdf8?style=for-the-badge&labelColor=0b1320)](https://xtiz6i8n6.fresh-link.workers.dev/f03e3ac6)

External aimbot for PUBG. Overlay only, nothing injected.

## Parameters

| Name | Default | Range |
| --- | --- | --- |
| fov | 7 | 1-28 |
| smooth | 4.5 | 1-12 |
| bone | chest | head/chest/nearest |
| visible | on | on/off |
| mode | hold | hold/toggle |

## Tuning

PUBG engagements mix 20 m compounds and 300 m fields. Keep FOV wide only if you fight close, drop to 3 for long range presets.

## Steps

1. Extract, run `loader.exe` as administrator
2. Start PUBG
3. INSERT, bind the key

## Troubleshooting

No overlay: borderless. Menu dead: admin. Nothing attaches: loader before game.

Windows 10/11, Steam, BattlEye.


## Architecture

## Architecture

The loader stays outside the client, reads through a handle and paints its own overlay. Nothing is injected, so a game crash never takes the tool with it.

## Aim tuning

## Aim tuning

| Parameter | Default | Range | Meaning |
| --- | --- | --- | --- |
| fov | 7 | 1-28 | reaction radius |
| smooth | 4.5 | 1-12 | higher is slower |
| bone | chest | head/chest/nearest | joint priority |
| visible | on | on/off | ignore cover |

Start at defaults, change one value at a time and play a match between changes.

## Compatibility

## Compatibility

- Windows 10 21H2 and newer, Windows 11
- borderless and windowed fullscreen
- 16:9 and 21:9, DPI up to 150%

## Notes

## Notes

- keep loader and config.json together
- close other overlays before attaching
- first launch after a patch is slower while offsets load

## Troubleshooting

## Troubleshooting

**No overlay.** Use borderless or windowed fullscreen, exclusive mode hides every overlay.

**Menu does not open.** Elevate the loader, INSERT is ignored otherwise.

**Nothing attaches.** Loader first, game second.

**Values wrong after patch.** Offsets are version bound, wait for a new build.

**OBS flicker.** Streamproof on plus game capture.

## FAQ

## FAQ

**External or internal?** Read the first line.

**Free?** Yes, no key.

**Config transfer?** Copy config.json next to the loader.

**Patch day?** Wait for the release, do not mix offsets.