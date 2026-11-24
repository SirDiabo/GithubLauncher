# Github Launcher

[![.NET 9](https://img.shields.io/badge/.NET-9-512BD4)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/github/license/SirDiabo/GithubLauncher)](https://github.com/SirDiabo/GithubLauncher/blob/main/LICENSE)

> # Archived
>
> This launcher received its last release on June 26th, 2026.
>
> I originally started this project with a much more limited scope in mind. Over time, however, I found myself increasingly exhausted by the effort required to keep the app list up to date. I've also been working on several other projects in parallel, leaving me with less and less time to dedicate to this one.
>
> Because of this, I've decided to officially archive the project. **No further updates or maintenance are planned.**
>
> #### Looking for an alternative?
>
> ### [Quiver Launcher](https://github.com/tgeorgiadis/quiver-launcher) by tgeorgiadis
>
> Quiver Launcher was originally forked from this project and has since received continuous updates and maintenance. It's a great alternative if you enjoyed using GitHub Launcher, and one I personally recommend.
>
> #### Thank you!
>
> I genuinely appreciate all the feedback, support, and coverage this project has received from people across the internet, including [Video Game Esoterica](https://www.youtube.com/@VideoGameEsoterica) and many others.
>
> When I first started making this launcher, I never imagined it would receive this much attention. Seeing people use, enjoy, and talk about something I made has been an incredible experience. It's also been a little nerve-racking at times!
>
> Thank you to everyone who contributed, reported issues, shared the project, or simply used it.
>
> #### My current priorities
>
> I'm currently working on [SCP: Broken God](https://store.steampowered.com/app/2193200/SCP_Broken_God/) and developing my own game engine, [StarEngine](https://github.com/SirDiabo/StarEngine).
>
> If you'd like to support these projects or anything I work on in the future, feel free to visit [my Ko-fi page](https://ko-fi.com/sirdiabo).


>## Important
>### Migration from N64RecompLauncher to GithubLauncher
>
>This software was previously known as the "N64Recomp Launcher", but this had to be changed due to continued requests by the N64Recomp Tool Developers. If you are interested in a version of the launcher that is primarily for N64 Recompiled Games, then check out [this version](https://github.com/SirDiabo/GithubLauncher/releases/tag/v1.70).
>You can then go into the `update_check.json` and change the year in `LastCheckTime` to something like `9999` to disable self-updates.
>
>If you have an old version, and wish to update to the newer ones, you will have to update manually by dragging the new files into your launcher folder. You can then delete all files with "N64Recomp" in their names.
>Your settings will remain compatible.

![Github Launcher Screenshot](Assets/LauncherScreenshot.png)
A modern, user-friendly launcher application for managing and running GitHub-hosted applications. This tool streamlines the process of downloading, installing, and launching your favorite projects.

## Features

- **Automated Updates**: Seamlessly download and install the latest releases from GitHub
- **Version Management**: Stay up-to-date with automatic version checking and updates
- **App Management**: Easy-to-use interface for launching GitHub-hosted apps
- **Smart Integration**: Direct integration with GitHub releases for smooth updates

## Getting Started

### Prerequisites

- .NET 9 Runtime (get it [here](https://dotnet.microsoft.com/en-us/))
- Internet connection for updates and downloads

### Installation

1. Download the latest release from the [Releases](https://github.com/SirDiabo/GithubLauncher/releases) page
2. Extract the downloaded archive to your preferred location
3. Run the executable.

### macOS (Apple Silicon and Intel)

Choose `GithubLauncher-macOS-ARM64.zip` for Apple Silicon (M-series), or `GithubLauncher-macOS-x64.zip` for Intel. Extract the archive and open `GithubLauncher.app`. These packages include the .NET runtime and SDL2; no Homebrew packages or separate runtime installation are needed.

Development builds are ad-hoc signed, not Developer ID signed or notarized. macOS may require approval in System Settings > Privacy & Security. Only approve builds from a source you trust.

To build locally, install the .NET 9 SDK, Xcode Command Line Tools, and CMake, initialize the submodule with `git submodule update --init --recursive`, then run:

```bash
bash scripts/package-macos.sh osx-arm64
```

Use `osx-x64` for Intel. The script builds a pinned, checksum-verified SDL2, publishes a self-contained app, checks its architecture and ad-hoc signature, and creates the app and ZIP under `publish/`. GitHub Actions uses the same script for both architectures and uploads separate ZIP artifacts.

Launcher updates select the package matching the running process architecture, avoiding accidental replacement of an ARM64 installation with an Intel build.

## Usage

1. Launch the application
2. The launcher will automatically check for updates on startup
3. Browse your app library through the interface
4. Select an app and click "Download/Launch" to use it

## Configuration

### GitHub API Token
To avoid hitting GitHub's API rate limits, you can provide a personal access token.
Create a token with no special permissions needed and set it in the launcher settings.
You can create a token at ```GitHub Settings -> Developer settings > Personal access tokens > Tokens (classic) > Generate new token```
You don't need to give it any special permissions. Then paste that Token into your Settings field. Do not share your Token!

### apps.json Structure

The launcher uses an `apps.json` file to manage the available apps. Every entry is user-managed and editable; there are no built-in stable, experimental, or custom categories.

#### App Entry Properties

Each app entry requires the following properties:

- **`name`** - The display name of the app as it appears in the launcher
- **`repository`** - The GitHub repository in the format `username/repository`
- **`folderName`** - The folder name where the app will be downloaded and installed
- **`appIconUrl`** - URL of the app's icon image. If null, a default icon will be used.

#### Example Configuration

```json
{
    "apps": [
        {
            "name": "Example App",
            "repository": "username/example-app-repo",
            "folderName": "ExampleApp",
            "appIconUrl": null
        },
        {
            "name": "Another App",
            "repository": "anotheruser/another-app-repo",
            "folderName": "AnotherApp",
            "appIconUrl": "link/to/an/image.png"
        }
    ]
}
```

## Support

If you encounter any issues or have questions:
- Since this project is archived, issues may no longer receive a response. Existing issues remain available for reference.
- Existing issues may contain solutions to common problems.
