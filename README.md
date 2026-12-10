# aOS

A Scratch-like **simulated terminal** authored as FRACTCH source for Bilup/MistWarp. The shell uses the Mistium HTML Inputs extension for a real editable command prompt and a scrollable terminal screen overlay, instead of Scratch's `ask` question bubble.

## Run in Bilup / MistWarp

Open this FRACTCH project in Bilup's Git integration and run the project. Allow the project to load the custom extension when prompted. It is loaded from the raw GitHub source:

- HTML Inputs: <https://raw.githubusercontent.com/Mistium/extensions.mistium/refs/heads/main/featured/HTMLInputs.js>

The extension provides the on-stage prompt and terminal output screen. Type a command into the lower input and press Enter. The shell is simulated inside Scratch; it is not a host OS shell and does not execute operating-system commands.

## Commands

- `help` — list built-in commands
- `about` — describe aOS
- `clear` / `cls` — clear the terminal display
- `date`, `hostname`, `ls`, `pwd`, `uname`, `whoami` — basic shell-style commands
- `reboot` — restart the shell
- `shutdown` — halt the project shell

## Files

- `aOS/Stage/main.fractch` — terminal UI and command loop
- `aOS/Terminal/main.fractch` — hides the logo sprite behind the terminal overlay
- `aOS/Terminal/assets/logo.svg` — aOS logo asset

The project is intentionally plain FRACTCH files so Bilup's FRACTCH Git workflow can edit and sync it directly.
