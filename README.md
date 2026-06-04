# Electron Terminal Colors

Terminal colors based on the [Electron syntax theme](http://www.github.com/electron-highlighter/). Includes themes for Terminal.app as well as iTerm2 on macOS and Gnome terminal on Linux.

![Screenshot](/screenshot.png)

## Usage

Below you will find steps to install this theme in Terminal.app and iTerm2.

### Terminal.app

- Download this repo
- Open Terminal
- Open Preferences (or press `⌘ ,`)
- Click the Profiles tab
- Click the gear with the down arrow icon and choose "Import..."
- Select the `electron.terminal` file that you just downloaded
- To make it your default syntax, click the newly added `electron` theme from the list and click the "Default" button

### iTerm 2

- Download the repo
- Open iTerm 2
- Open preferences (`⌘ ,`)
- Navigate to the Profiles tab and select Colors
- Click on Load Presets > Import
- Select the `electron.itermcolors` file
- Click on Load Presets and choose the electron color scheme

## Electron Highlighter Day (light)

A light variant is available alongside the dark theme. Use the `electron-day.itermcolors`,
`gnome-terminal-day.sh`, and `linux-console-day.sh` files in this folder the same way you use
the dark ones. The Day files are generated from the `palette/` repo — edit the palette there
and run `npm run build` to regenerate.
