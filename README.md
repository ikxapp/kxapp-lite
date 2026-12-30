# iOS Workbench — Build, Run & Debug Xcode Projects in VS Code

**Build, run and debug Xcode projects in VS Code — powered by the Xcode you already have.**

[![Marketplace](https://img.shields.io/visual-studio-marketplace/v/kxapp.kxapp-lite?label=VS%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=kxapp.kxapp-lite)
[![Installs](https://img.shields.io/visual-studio-marketplace/i/kxapp.kxapp-lite)](https://marketplace.visualstudio.com/items?itemName=kxapp.kxapp-lite)
[![Open VSX](https://img.shields.io/open-vsx/v/kxapp/kxapp-lite?label=Open%20VSX)](https://open-vsx.org/extension/kxapp/kxapp-lite)

Open the folder with your `.xcodeproj` or `.xcworkspace`, pick a scheme and a simulator, press `Cmd+R`.
iOS Workbench builds with `xcodebuild`, installs and launches the app, and attaches Xcode's own debugger — no
Xcode window, no extra tools to install.

![Build, run and hit a breakpoint with Cmd+R](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/hero.gif)

## Why iOS Workbench

- **Visual editors for Xcode files.** Info.plist, entitlements, privacy manifests, asset catalogs,
  String Catalogs, Icon Composer icons and build settings — edited in VS Code the way Xcode shows them,
  saved the way Xcode writes them.
- **Nothing else to install.** A built-in build server gives SourceKit-LSP full code intelligence; debugging
  uses the `lldb-dap` that ships with Xcode. No xcode-build-server, no CodeLLDB, no Homebrew.
- **Works side by side with Xcode.** Same DerivedData, same index, same project files. Switch to Xcode for
  Interface Builder or Instruments and come back any time.
- **Compatible with KXApp, the cross-platform build system.** Build, run, debug and test on a device
  on any computer with KXApp installed.
- **Xcode keys.** `Cmd+R` runs, `Cmd+B` builds, `Cmd+.` stops.
- **Free, cross-platform, private.** No account; the extension itself sends no telemetry and makes no network
  calls. Works on Windows, Linux and macOS.

Works in VS Code and in VS Code–based editors such as Cursor and Windsurf (install from
[Open VSX](https://open-vsx.org/extension/kxapp/kxapp-lite)).

## Quick Start

1. Install **Xcode 16 or later** and select it: `sudo xcode-select -s /Applications/Xcode.app`
2. Open the folder that contains your `.xcodeproj` or `.xcworkspace` (CocoaPods workspaces included).
3. Pick the scheme, configuration and run destination in the status bar or the iOS Workbench side bar, then press
   `Cmd+R`.

## Features

### Build, run and debug

Build for any simulator or a connected iPhone/iPad, install, launch and attach the debugger in one step.
Breakpoints, conditional and log breakpoints, stepping, variables and `po` work as in Xcode. Run without
debugging, or attach to an app that is already running. Build errors and warnings land in the Problems panel.

![Scheme, configuration and destination in the status bar and side bar](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/build-targets.png)

### Code intelligence

Completion, go to definition, find references and diagnostics for Swift, Objective-C, C and C++ through
SourceKit-LSP, fed by iOS Workbench's built-in build server and sharing Xcode's index.

![Swift completion and go to definition](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/completion.gif)

### Property list editor

Info.plist, `.entitlements`, `.xcprivacy` and other plists in an Xcode-style tree: typed values, add / delete
rows, copy key paths, XML or binary save format. `.strings` files and provisioning profiles
(`.mobileprovision`) open in their own viewers.

![Info.plist in the property list editor](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/plist.png)

### Asset catalog editor

Browse and edit `.xcassets`: app icons, image sets, color sets, data sets and symbol images. Fill every app icon
size from one 1024×1024 image, add platforms, and check the catalog with Xcode's `actool`. Icon Composer
`.icon` documents preview with Xcode's own renderer.

![Filling an app icon from a single image](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/xcassets.gif)

### Localization

Edit String Catalogs (`.xcstrings`) and `.lproj` `.strings` / `.stringsdict` side by side, vary by plural or
device, and add a language — it is registered in the project for you.

![A String Catalog with several languages](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/xcstrings.png)

### Project settings

The General and Build Settings pages of `project.pbxproj`, with the resolved value at every level (target,
project, xcconfig, defaults) — like Xcode's Levels view. Edits keep the project file minimal and valid.

![Build Settings with levels](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/build-settings.png)

### Devices, simulators and tests

Boot and shut down simulators and see connected devices in the side bar. Run XCTest and Swift Testing tests
from the Test Explorer, with failures shown at the line that failed.

![Tests in the Test Explorer](https://raw.githubusercontent.com/ikxapp/kxapp-lite/main/images/tests.png)

## Requirements

- macOS: **Xcode 16 or later**, selected with `xcode-select` — build, run, debug and code intelligence
- Windows, Linux (or macOS without Xcode): KXApp installed — build, run, debug and test on a device
- Editing `project.pbxproj` (build settings, adding resources and languages) uses the `xcodeproj` Ruby gem:
  `gem install --user-install xcodeproj` (CocoaPods and KXApp users already have it)

## Keyboard shortcuts

| Key | Command |
| --- | --- |
| `Cmd+R` | Build & Run |
| `Cmd+B` | Build (in an editor of an Xcode project it takes over VS Code's Toggle Side Bar) |
| `Cmd+.` | Stop |

## Settings

| Setting | Default | |
| --- | --- | --- |
| `iosworkbench.defaultConfiguration` | `Debug` | Build configuration used when none is picked |
| `iosworkbench.build.allowProvisioningUpdates` | `true` | Pass `-allowProvisioningUpdates` to `xcodebuild` |
| `iosworkbench.build.extraArgs` | `[]` | Extra `xcodebuild` arguments |
| `iosworkbench.debug.killAppOnStop` | `true` | Terminate the app when the debug session stops |
| `iosworkbench.plist.defaultSaveFormat` | `preserve` | Save plists as XML, binary, or as they were |
| `iosworkbench.rubyPath` | | Ruby with the `xcodeproj` gem; empty uses `ruby` on PATH |

## FAQ

**Does Xcode need to be running?**
No. Xcode only needs to be installed. You can still open the same project in Xcode at the same time.

**What is the `buildServer.json` in my project folder?**
The first time code intelligence starts, iOS Workbench writes it so SourceKit-LSP can find the built-in build server.
Add it to `.gitignore` if you like. A `buildServer.json` that belongs to another build server (such as
xcode-build-server) is left alone.

**Do I need SweetPad, xcode-build-server or CodeLLDB?**
No. iOS Workbench has its own build server and uses Xcode's `lldb-dap`. Disable other iOS build extensions in the same
workspace to avoid duplicate key bindings and build servers.

**Is it free? Does it collect data?**
It is free. iOS Workbench sends no telemetry and makes no network requests; builds are done by Xcode or KXApp.

## Feedback

Report bugs and ask for features on [GitHub Issues](https://github.com/ikxapp/kxapp-lite/issues). Please include
your OS, Xcode or KXApp, and iOS Workbench versions and the output of the **iOS Workbench** and **iOS Workbench Build** channels in the Output panel.

[中文说明](https://github.com/ikxapp/kxapp-lite/blob/main/README_zh.md)

---

Xcode, iPhone, iPad and Swift are trademarks of Apple Inc. iOS Workbench is not affiliated with or endorsed by Apple.
