<p align="center"><img src=".github/assets/icon.png" width="112" alt="Record iDevice app icon"></p>

<h1 align="center">Record iDevice</h1>

<p align="center"><strong>Record your iPhone or iPad screen on your Mac, with your face in the corner.</strong></p>

<p align="center"><a href="https://github.com/thiernoyunus/record-idevice/releases/latest">Download for Mac</a> · macOS 15 or later</p>

![Record iDevice showing a phone app next to a camera bubble, with the timeline below](docs/images/editor.jpg)

## Plug in and record

Connect your phone with a cable, unlock it and tap **Trust This Computer** the first time. Your screen shows up right away, and your phone keeps working while you record. You can also go wireless: pick **Record iDevice** in **Control Center → Screen Mirroring** (no sound that way yet).

## Add your face

Turn on your Mac camera and you appear in a bubble next to the phone. Drag it anywhere and make it bigger or smaller. Choose a phone frame, a background, and a wide or vertical video.

## Polish it after

Cut the start and end, and add smooth zoom-ins where something matters. Your original footage is never changed. Press **⌘S** any time for a full-size screenshot.

## Get started

[Download the ZIP](https://github.com/thiernoyunus/record-idevice/releases/latest), unzip it, and move **Record iDevice** to **Applications**. The app updates itself when a new version comes out.

To build it yourself, install Xcode, run `brew install cmake pkg-config openssl@3 libplist`, then `./build.sh`.

Free and open source under [GPL-3.0](LICENSE). Wireless mirroring is built on [UxPlay](https://github.com/FDH2/UxPlay); see [THIRD_PARTY.md](THIRD_PARTY.md).
