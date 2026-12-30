# Contributing

Bug reports and pull requests are welcome. Laptop hardware differs a lot, so reports from machines the maintainer does not own are especially useful.

## Reporting a bug

Open an issue with:

- Laptop model and Omarchy version
- Output of `upower -e` and `upower -i <battery path>`
- What you expected and what happened

## Developing

Edit the installed copy in `~/.config/omarchy/plugins/io.github.aryan-techie.battery/`, then run `omarchy-shell shell rescanPlugins` if the change does not show up.

## Pull requests

- One fix or feature per pull request.
- Say which hardware you tested on.
- Hardware-specific features must stay hidden on machines that do not support them.
- Add a line to `CHANGELOG.md` for changes users will notice.
