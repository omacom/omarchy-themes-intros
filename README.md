# Omarchy theme intros

The short intro videos that play before the built-in Omarchy themes' background stills. They ship as the `omarchy-themes-intros` package, which installs `<theme>/<name>.mp4` here to `/usr/share/omarchy/themes/<theme>/backgrounds/intros/<name>.mp4`.

An intro plays before the still with the same name in that theme in [omacom/omarchy-themes-backgrounds](https://github.com/omacom/omarchy-themes-backgrounds), so `lupine/01-cherry-blossom-bokeh.mp4` belongs to `lupine/01-cherry-blossom-bokeh.webp` there. See `docs/theming.md` in [omacom/omarchy](https://github.com/omacom/omarchy) for how intros play and how long they should be.

To add a panorama, keep the original intro and place `<name>@32x9.mp4` beside it in the same theme. OWE uses the companion on matching wide screens and the original everywhere else, including when the companion is missing. Both clips need the original still. The backgrounds package can release its `<name>@32x9.svg` independently.

Run `bin/check ../omarchy-themes-backgrounds` with FFmpeg installed. The companion must be 32:9 with square pixels, at most 5120×1440, with no audio track and the same duration, frame count and cadence as the original.

To add or change an intro, open a pull request here. Once it merges, cut a release tagged with the date, `vYYYY.MM.DD` (or `vYYYY.MM.DD.1` for a second one that day). [omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs) picks the release up and updates `omarchy-themes-intros` to it.
