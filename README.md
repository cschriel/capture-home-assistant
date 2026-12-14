# Checkmate Capture Agent for Home Assistant

This repository packages the Checkmate Capture infrastructure monitoring agent as a Home Assistant OS app/add-on.

It exists because I wanted Checkmate to monitor my Home Assistant OS host, specifically an Odroid Home Assistant Blue. It has been tested there, it works there, and that is currently the full QA department. Very enterprise.

This repo is provided as-is for personal use. If it also works on your hardware, excellent. If it turns your add-on store into modern art, you get to keep both pieces.

## How It Works

Home Assistant builds the add-on locally. The Dockerfile starts from Alpine, downloads the official Checkmate Capture Linux release archive, picks the right binary for the Home Assistant architecture, and runs it with a small wrapper script that reads the add-on options.

Supported by the Dockerfile today:

- `aarch64`, tested on Odroid Home Assistant Blue
- `amd64`, included because it is easy and sensible, not because I tested it

Capture exposes its API on port `59232` so Checkmate can monitor the Home Assistant host.

## Install

1. In Home Assistant, go to **Settings > Add-ons > Add-on Store**.
2. Open the menu, choose **Repositories**, and add this repository URL.
3. Install **Checkmate Capture Agent**.
4. Set `api_secret` to the same secret you will enter in Checkmate.
5. Start the app.

## Connect Checkmate

In Checkmate, open **Infrastructure**, add a server, and use:

- Address: `http://<home-assistant-host>:59232`
- Secret: the `api_secret` configured in this app

## Changelog

### 0.1.8

- Update Checkmate Capture to 2.0.1 and Alpine to 3.25.
- Update Home Assistant builder and GitHub Actions dependencies.
- Fix build metadata handling for names and descriptions containing spaces.
- Capture 2 changes the SMART API response to a list of drives; current Checkmate versions remain compatible.

### 0.1.7

- Publish pre-built images on GHCR for both supported architectures.
- Install the add-on from the signed public image.

### 0.1.6

- Add a custom AppArmor profile to improve the Home Assistant security rating.
- Mount the add-on config directory read-only.

See the [full changelog](checkmate_capture/CHANGELOG.md) for earlier releases.

## Contributions

Improvements are welcome. If you get this working on other Home Assistant hardware, architectures, or setups, feel free to open an issue or PR with what changed. Bonus points for logs, because "works on my machine" is only a deployment strategy if the machine is mine.

## Notes

- This is a personal-use repo, not an official Checkmate or Home Assistant project.
- The only tested target is Odroid Home Assistant Blue running Home Assistant OS.
- S.M.A.R.T. disk health is not expected to work from the Docker-based Home Assistant app because Capture's own docs note that S.M.A.R.T. monitoring is not supported in Docker installs.
- Network monitoring does not show real host traffic. Capture runs inside the add-on container and can only see that container's network namespace, which is about as useful for host traffic as staring at your own shoes to predict the weather.
- Docker container monitoring from inside Home Assistant OS may be limited by Supervisor isolation.
