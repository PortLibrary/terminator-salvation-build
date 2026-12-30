# Terminator Salvation for iPhone and iPad · Build your own IPA

Build **Terminator Salvation** (Xbox 360, 2009) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#TerminatorSalvationiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Terminator Salvation on PortLibrary](https://portlibrary.com/port/terminator-salvation-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/TerminatorSalvationiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Terminator Salvation already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 disc as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Field | Value |
| --- | --- |
| Media ID | `2B7F4651` |
| Title ID | `455607D5` |
| Version | 0.0.0.1 |
| Disc | 1 of 1 |

Other revisions are refused, because the file is checked by SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `TerminatorSalvationiOS`. This imports the port and creates a draft release.
3. **Get the game file.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#TerminatorSalvationiOS), tap **Choose ISO from Files** and pick your disc image. The page reads the image on your device and does not upload it. Save `default.xex` and keep that name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box and wait until the upload has finished. Then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took about two and a half minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your disc image into the app's Documents folder. Name it exactly `Terminator Salvation.iso`, with the space.
3. Open **Terminator Salvation** from the Home Screen.

Use a gamepad if you can, because you aim with the right stick. The touch controls work too: tap **Layout** to move the buttons.

## Status

These are the results ibuhs reports for the port. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| iPhone | The first five minutes on an iPhone Duo ran without a crash |
| Frame rate | About 55 FPS on average on an iPhone Duo, with a cap of 60 and 33 FPS in the slowest stretch |
| Campaign | All 18 levels were opened and played for over a minute each by a script on a Mac. Not played from start to end |
| Saves | Saving and Continue worked on a Mac |
| Two players | Not tried |

The app shows **Preparing shaders** on the first launch. An effect that was not prepared can pause the game the first time it appears. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| A file is missing in the guide | Choose the full ISO, not an archive or an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| The build stops at the file check | Check that `default.xex` is listed under the `game-input` release. Add it if it is missing, then choose **Re-run jobs** |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The app does not find the game | Check that the disc image is in the app's Documents folder and is named exactly `Terminator Salvation.iso` |

## Keep game files private

The `default.xex` file and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Terminator Salvation and all related names belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
