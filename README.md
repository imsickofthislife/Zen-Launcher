# Zen Launcher

A simplified Minecraft: Java Edition launcher for iOS based on [Zenith Launcher](https://github.com) (and upstream [PojavLauncher](https://github.com)). Zen Launcher's goal is to strip away clutter and simplify the Minecraft: Java Edition launcher experience on iOS.

> [!WARNING]
> **TL;DR — Proof of Concept / Work in Progress:** This repository is an early WIP fork focused on UI simplification and experimentation. Expect incomplete features and frequent changes.

## What Zen Launcher Aims to Do

* **Simplified Interface:** Streamlining launcher screens into clean, uncluttered layouts for iPad and iPhone.
* **Core Compatibility:** Inheriting iOS runtime and renderer support from Zenith Launcher (Java 8, 17, 21, and 25, plus Zinc/Mesa, LTW, and Vulkan paths).
* **Lightweight Experience:** Keeping screens responsive and low-overhead without heavy visual effects.

## To-Do / Roadmap

- [x] Fork Zenith Launcher and set up repository documentation
- [x] Design simplified main menu UI layout
- [ ] Design secondary screens (Version Picker, Account Login, and Settings)
- [ ] Implement simplified main menu and version selection screens
- [ ] Refresh account and profile management views
- [ ] Reorganize settings and renderer configuration menus
- [ ] Optimize layout responsiveness across iPad and iPhone screen sizes

## Building & Testing

This repository inherits Zenith Launcher's GitHub Actions workflow for generating sideloadable `.ipa` and TrollStore `.tipa` packages:

1. Open the **Actions** tab in this repository.
2. Select the **Development** workflow and click **Run workflow** on the `main` branch.
3. Once the run finishes, download the build artifact matching your installation method.

## Credits & License

* Built on **[Zenith Launcher](https://github.com)** by [thenullastris](https://github.com) and **[PojavLauncher](https://github.com)**.
* Distributed under the **GNU General Public License v3.0** (see `LICENSE`).
