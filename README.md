# aOS

A small command-driven operating-system demo for Scratch, authored in [FRACTCH](https://github.com/Mistium/FRACTCH). It borrows the idea of a friendly desktop shell and built-in apps from [originOS](https://github.com/Mistium/Origin-OS), while being designed to run as a Scratch project inside this repository.

## Build and run

Requires Node.js 18+.

```sh
npm install -g fractch
fractch check aOS
fractch aOS.sb3 from aOS
```

Open the generated `aOS.sb3` in Scratch or [MistWarp](https://warp.mistium.com/), then click the green flag. The terminal accepts commands in the Scratch ask box:

- `help` — list commands
- `about` — show aOS information
- `apps` — list the included mini-apps
- `notes` — save a note for the current run
- `calc` — add two numbers
- `settings` — store a theme choice for the current run
- `reboot` — restart the shell
- `shutdown` — stop the project

## Project layout

- `aOS/Stage/main.fractch` boots the shell.
- `aOS/Terminal/main.fractch` contains the terminal and mini-app command handlers.
- `aOS/Terminal/assets/logo.svg` is the terminal sprite costume.

The FRACTCH source is the editable source of truth; regenerate the `.sb3` after changing it. This is a lightweight Scratch OS concept, not a standalone computer operating system or a full port of originOS.
