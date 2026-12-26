# How existing Android distros get installed

Research for [issue #4](https://github.com/hbfelizzola/mOS/issues/4). Checked 2026-12-26 against official guides, installer source code and issue trackers. Nothing was installed or flashed. This file gives facts and trade-offs; it does not pick a method for mOS.

## Short answer

- **All four projects now have a browser route, but only three offer a guided install.** GrapheneOS, CalyxOS and /e/OS walk the user through it on selected phones. LineageOS added browser flash tools in October 2026, but they are a toolbox: the per-device wiki guide is still the supported path.
- **A web installer removes the tools, not the phone's own steps.** It replaces adb, fastboot, file downloads and typed commands. The user must still back up, enable a hidden setting, press physical keys to approve the unlock, accept a full wipe and, where supported, approve a relock.
- **The brand of phone decides how hard it is.** On Pixels, unlocking is a switch plus a key press. Motorola adds a manufacturer website and waits of days. Xiaomi adds an account, a SIM, a Windows program and a wait of up to 30 days.
- **Relocking is the riskiest step and also the one that gives the security.** If the installed build is older than what the phone has recorded, relocking can brick it. /e/OS's installer currently leaves every phone unlocked for this reason; GrapheneOS and CalyxOS treat relocking as part of the install.
- **The common trouble spots are ordinary:** cables and ports, Windows drivers, Linux permissions, unsupported browsers, too little browser storage, and losing the USB connection when the phone reboots.
- **Reusable code exists under permissive licences.** GrapheneOS's installer, CalyxOS's installer and the fastboot.js family are MIT; CalyxOS's desktop flasher is Apache-2.0. /e/OS's installer is GPLv3 and covers the most brands.

## Comparison

| | GrapheneOS | CalyxOS | /e/OS | LineageOS |
|---|---|---|---|---|
| Main route | [Web installer](https://grapheneos.org/install/web), recommended for most users | [Web installer](https://install.calyxos.org), marked recommended where available | [Web installer](https://doc.e.foundation/os/installer) on some phones | [Wiki guide per device](https://wiki.lineageos.org/devices/), typed commands |
| Other routes | [Command line](https://grapheneos.org/install/cli) | [device-flasher](https://calyxos.org/install/devices/FP5/windows), a small program run on a computer | Command line; the desktop Easy Installer is [deprecated](https://doc.e.foundation/os/installer) | [Browser flash tools](https://wiki.lineageos.org/web_flash_tools.html), extra option only |
| Phones covered by the guided route | [25 Pixels, from the Pixel 6 on](https://github.com/GrapheneOS/grapheneos.org/blob/17c93fb/static/js/web-install.js) | [20 Pixels and 6 Motorolas](https://gitlab.com/CalyxOS/calyxos-webinstall/-/blob/e42fa1a/src/assets/releases.json); Fairphone and SHIFTphone [must use device-flasher](https://calyxos.org/news/2026/11/19/community-update/) | [30 of the 287 listed devices](https://doc.e.foundation/devices): Fairphone, Pixel, OnePlus, older Samsung, Murena, Teracube and others | None guided |
| Works from another Android phone | [Yes](https://grapheneos.org/install/web#prerequisites) | The [installer's README](https://gitlab.com/CalyxOS/calyxos-webinstall/-/blob/e42fa1a/README.md) says yes | [Yes](https://doc.e.foundation/os/installer), if it supports USB host mode | Not stated |
| Relocks the bootloader | [Yes, a guided step](https://grapheneos.org/install/web#locking-the-bootloader) | [Yes](https://calyxos.org/install/), except when a rollback risk is detected | [No, on any phone the installer supports](https://doc.e.foundation/os/installer); manual on [official builds](https://doc.e.foundation/devices/FP5/install) | [Unsupported and warned against](https://wiki.lineageos.org/faq) |
| Checks download integrity | HTTPS only in the [web code](https://github.com/GrapheneOS/grapheneos.org/blob/17c93fb/static/js/web-install.js); signature check in the [CLI guide](https://grapheneos.org/install/cli) | [SHA-256 in the installer](https://gitlab.com/CalyxOS/calyxos-webinstall/-/blob/e42fa1a/src/components/DownloadStep.vue); optional manual step for device-flasher | [Checksum in the installer](https://gitlab.e.foundation/e/devices/eos-installer/-/blob/ce02a9b/app/src/controller/downloader.manager.js) | Recovery [checks the package signature](https://wiki.lineageos.org/devices/oriole/install/) |
| Installer licence | [MIT](https://github.com/GrapheneOS/grapheneos.org/blob/17c93fb/LICENSE) | [MIT](https://gitlab.com/CalyxOS/calyxos-webinstall/-/blob/e42fa1a/LICENSE) (web), [Apache-2.0](https://gitlab.com/CalyxOS/device-flasher/-/blob/848f8bf/README.txt) (device-flasher) | [GPLv3](https://gitlab.e.foundation/e/devices/eos-installer/-/blob/ce02a9b/LICENSE) | [Apache-2.0](https://github.com/lineageos-infra/updater-client/blob/HEAD/LICENSE.md) (site), MIT (libraries) |

The /e/OS count comes from the install labels in the devices page's HTML; the GrapheneOS and CalyxOS counts come from the device lists in their installer code.

## Steps the phone forces

No installer can remove these. The user does them by hand on the phone, or the manufacturer controls them.

1. **Have an unlockable phone.** Some makers and carriers never allow it. Verizon Pixels are the [standard example](https://calyxos.org/install/verizon/), and GrapheneOS advises [avoiding carrier variants](https://grapheneos.org/install/web#prerequisites) altogether.
2. **Turn on "OEM unlocking" inside the original system.** Android's own design says the bootloader should [refuse to unlock](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking) until this is switched on in the hidden Developer options menu. Phones sold in carrier-locked versions also need [internet access](https://grapheneos.org/install/web#enabling-oem-unlocking) for a check.
3. **Pass any manufacturer gate** (see the table below).
4. **Approve the unlock on the phone.** The phone should [show a warning and wait for the user](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking). In practice this means volume and power keys.
5. **Lose all data at unlock.** Android requires a [factory reset](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking) here, so a backup has to come first.
6. **Approve the relock, and be wiped again.** GrapheneOS tells users to relock [before using the phone](https://grapheneos.org/install/web#flashing-factory-images) because locking wipes it too.
7. **See a warning at every start.** A relocked phone with a custom key shows a [yellow screen; an unlocked one shows orange](https://source.android.com/docs/security/features/verifiedboot/boot-flow). Each goes away after about ten seconds.
8. **Never go back below the recorded security level.** This is anti-rollback protection, covered under [Brick risks](#brick-risks).

Fairphones double part of this. They have a second, "critical" lock, so the [manual /e/OS guide](https://doc.e.foundation/devices/FP5/install) has two unlocks and two locks, and both unlocks reset the phone.

### Manufacturer gates

| Brand | Extra requirement | Can an installer hide it? |
|---|---|---|
| Google Pixel | None beyond the switch and key press. Carrier-locked units may be impossible | Nothing to hide |
| Fairphone | [Newer software needs no code](https://www.fairphone.com/bootloader-unlocking-code-for-fairphone), only the switch and a verification wait. Older software needs a code requested with the IMEI and serial number | Mostly gone on updated phones |
| Motorola | [Code requested from Motorola's site](https://calyxos.org/install/devices/devon/windows), which voids the warranty. Enabling the switch can need [up to 7 days online](https://wiki.lineageos.org/devices/devon/install/) | No. CalyxOS's tools leave it to the user |
| Xiaomi | [Mi account with phone number, SIM inserted, Windows program, wait of up to 30 days](https://wiki.lineageos.org/devices/renoir/install/), and yearly limits per account | No |
| Samsung | No code in the [LineageOS guide for the Galaxy A52](https://wiki.lineageos.org/devices/a52q/install/), but it uses Samsung's own "download mode" instead of fastboot and has more manual reboots | Partly; browser code for this mode now exists |

In the LineageOS wiki data ([revision f09fc38](https://github.com/LineageOS/lineage_wiki/tree/f09fc38/_data/devices)), 65 maintained phones were released between December 2021 and December 2023. By install method, 15 use the plain Pixel-style unlock, 17 are Xiaomi, 15 Motorola, 7 Samsung, 6 Sony, 4 Realme and 1 Fairphone. So roughly a quarter of phones in the target age range have the simplest unlock. This is my own count of that data, not a published figure, and carrier versions may differ.

## Steps an installer can remove or shorten

| Step | Who already removes it |
|---|---|
| Installing adb and fastboot | All three web installers; device-flasher [downloads and verifies them](https://gitlab.com/CalyxOS/device-flasher/-/blob/848f8bf/flasher.go) |
| Finding the right file for the exact model | GrapheneOS [asks the phone for its model](https://github.com/GrapheneOS/grapheneos.org/blob/17c93fb/static/js/web-install.js) and refuses unknown ones |
| Checking the download | CalyxOS and /e/OS web installers |
| Typing flash commands in order | All web installers and device-flasher |
| Matching firmware first | GrapheneOS [flashes current firmware itself](https://grapheneos.org/install/web#flashing-factory-images). LineageOS asks the user to [reach the right version alone](https://wiki.lineageos.org/devices/oriole/install/) |
| Recovery menu, format and sideload | Avoided by full factory images (GrapheneOS, CalyxOS, /e/OS on Fairphone). /e/OS's web installer [still needs it on Pixels](https://gitlab.e.foundation/e/devices/eos-installer/-/blob/ce02a9b/app/public/resources/panther.json) |
| Noticing a rollback risk before flashing | /e/OS [blocks the install](https://doc.e.foundation/os/installer) up front; CalyxOS [refuses to relock](https://calyxos.org/docs/guide/motorola-relock/) afterwards |
| Owning a computer | Web installers that run from a second Android phone |

Selling or handing over phones with the system already on them removes every step. [Murena sells phones with /e/OS](https://murena.com/), and Fairphone lists [/e/OS models](https://www.fairphone.com/bootloader-unlocking-code-for-fairphone) in its shop.

## What each route asks for

### GrapheneOS web installer

**Needs:** a computer or Android device with 2 GB of free memory and 32 GB of free storage, a good USB cable, and Chrome, Chromium, Edge, Brave or Vanadium in a normal (not private) window. Supported systems are Windows 10/11, macOS 15 to 27, several Linux versions, ChromeOS and certified Android 14 to 17 ([list](https://grapheneos.org/install/web#prerequisites)).

**Steps** ([guide](https://grapheneos.org/install/web)):

1. Update the phone, then enable Developer options and OEM unlocking.
2. On Linux, install device permissions and possibly stop the `fwupd` service. On outdated Windows, install a driver.
3. Restart while holding volume down until "Fastboot Mode" appears, then connect the cable.
4. Click *Unlock bootloader* and confirm on the phone.
5. Click *Download release*, then *Flash release*, and leave the phone alone.
6. Click *Lock bootloader* and confirm on the phone.
7. Start the phone and leave the "disable OEM unlocking" option checked.
8. Optionally, compare the key shown at startup or use the Auditor app.

The command-line route has the same phone steps, but the user installs the tools, checks a signature, unpacks the file and runs a script ([guide](https://grapheneos.org/install/cli)). It cannot run from an Android phone.

### CalyxOS

The web installer follows the same order: prepare, connect, download, unlock, install, lock ([source](https://gitlab.com/CalyxOS/calyxos-webinstall/-/tree/e42fa1a/src/components)). It adds removing the SIM and Google accounts first, asks Windows users to install Google's USB driver, and estimates 10 to 15 minutes for flashing.

device-flasher works on Windows, macOS and Linux. The user downloads two files into one folder, runs the program and follows its prompts. Extra obstacles are [Windows drivers and antivirus false alarms](https://calyxos.org/install/devices/devon/windows), [macOS Gatekeeper](https://calyxos.org/install/devices/devon/mac), which the guide says may have to be temporarily disabled, and [Linux permissions](https://calyxos.org/install/devices/oriole/linux).

CalyxOS had [paused releases in August 2025](https://calyxos.org/news/2025/08/01/a-letter-to-our-community/) and [returned in July 2026](https://calyxos.org/news/2026/07/01/calyxos-official-release-is-back/). Its older Motorolas (g32, g42, g52) and Pixels are due to [lose support in February 2027](https://calyxos.org/docs/guide/device-support/).

### /e/OS

The web installer needs a Chrome-based browser and, on Windows, a [manually chosen driver](https://doc.e.foundation/os/installer). Because it starts from Android rather than fastboot, the user must also enable USB debugging, and must do so again after each wipe. The [Fairphone 5 recipe](https://gitlab.e.foundation/e/devices/eos-installer/-/blob/ce02a9b/app/public/resources/FP5.json) shows this happening twice before flashing even starts.

The manual route varies by phone. On the [Fairphone 5](https://doc.e.foundation/devices/FP5/install) it means comparing security patch dates, typing unlock commands and running a script, in Git Bash on Windows. Relocking works on official builds only.

### LineageOS

The user installs adb and fastboot, confirms the exact model number, gets the original system to a required Android version, unlocks, flashes extra partitions and a recovery image, formats the phone from the recovery menu, and sideloads the system ([Pixel 6 example](https://wiki.lineageos.org/devices/oriole/install/)). Google apps, if wanted, must be added before the first start.

The new [flash tools](https://wiki.lineageos.org/web_flash_tools.html) replace the local tools for adb, fastboot, Samsung and Amlogic devices, but the user still picks files, partitions and commands. The [announcement](https://github.com/LineageOS/www/blob/HEAD/_posts/blog/2026-10-11-Changelog-32.md) says they do not replace the existing guides.

### Third-party desktop app

[OpenAndroidInstaller](https://github.com/openandroidinstaller-dev/openandroidinstaller) (GPL-3.0) is a graphical installer for LineageOS and similar systems, listing 88 supported devices. Its README says it is not actively maintained, and the latest release is from July 2025.

## Browser, cable and driver limits

- **Browser:** WebUSB, the feature web installers depend on, works in Chrome, Edge, Opera and Samsung Internet, but [not in Firefox or Safari](https://caniuse.com/webusb), including Safari on iPhone. So a Mac user needs a second browser, and an iPhone or iPad cannot be used for the install.
- **Clicks:** the browser's device picker [only opens after a user click](https://developer.mozilla.org/en-US/docs/Web/API/USB/requestDevice) on an HTTPS page. On Android, permission is [asked again on reconnection](https://developer.chrome.com/docs/capabilities/build-for-webusb), so a fully unattended install is not possible there.
- **Windows:** the browser can only reach the phone if the [WinUSB driver](https://developer.chrome.com/docs/capabilities/build-for-webusb) is loaded for it. GrapheneOS says current Windows 10 and 11 [handle this for the Pixel 4a (5G) and later](https://grapheneos.org/install/web#connecting-the-device). CalyxOS and /e/OS still tell Windows users to install a driver.
- **macOS:** [no driver or setup needed](https://developer.chrome.com/docs/capabilities/build-for-webusb).
- **Linux:** permission rules are often needed, and Snap or Flatpak browsers [cause failures](https://grapheneos.org/install/web#prerequisites).
- **Cable:** GrapheneOS calls bad cables and hubs the [most common source of install problems](https://grapheneos.org/install/web#prerequisites). Some cables [only charge](https://doc.e.foundation/devices/FP5/install).

## Where people get stuck

| Problem | Evidence |
|---|---|
| OEM unlocking is greyed out, or won't enable | [Verizon guide](https://calyxos.org/install/verizon/); a [Pixel 9a report](https://github.com/GrapheneOS/grapheneos.org/issues/1240) of Wi-Fi alone not being enough, which the developers put down to a filtered connection |
| Phone not found after it reboots | /e/OS issues [46](https://gitlab.e.foundation/e/devices/eos-installer/-/issues/46), [50](https://gitlab.e.foundation/e/devices/eos-installer/-/issues/50) and [51](https://gitlab.e.foundation/e/devices/eos-installer/-/issues/51), the last two still open |
| Browser storage runs out | On [CalyxOS](https://gitlab.com/CalyxOS/calyxos/-/work_items/3597) the progress bar simply stopped. Needed about 4.7 GB of browser quota |
| Download interrupted | GrapheneOS's installer [starts again from zero](https://github.com/GrapheneOS/grapheneos.org/issues/801) |
| Tablet used as the host | "Desktop site" mode [hides the reconnect button](https://github.com/GrapheneOS/grapheneos.org/issues/1149) |
| Page looks too technical | An [open GrapheneOS request](https://github.com/GrapheneOS/grapheneos.org/issues/1571) asks for numbered steps, plainer words and hidden Linux notes |
| Google account left on the phone | LineageOS describes [failed app installs and lock-screen errors](https://wiki.lineageos.org/faq) caused by factory reset protection |
| Calls or messages stop working | LineageOS says to [test them on the original system first](https://wiki.lineageos.org/devices/oriole/install/); some phones need Wi-Fi/4G calling used once beforehand |

## Brick risks

1. **Relocking over an older build.** The phone permanently remembers its security level. Fairphone says a locked phone that won't start is [typically the result of a failed flash or locking with a wrong or older image](https://www.fairphone.com/bootloader-unlocking-code-for-fairphone), and that self-recovery is usually impossible if OEM unlocking is off. CalyxOS found that some newer Motorolas [appear to brick immediately](https://gitlab.com/CalyxOS/calyxos/-/work_items/3549).
2. **Relocking after an incomplete flash.** A 2024 CalyxOS report describes device-flasher [asking the user to lock after an extraction error](https://gitlab.com/CalyxOS/calyxos/-/work_items/2068), leaving a bricked Fairphone 4. That issue is still open, but the [current code](https://gitlab.com/CalyxOS/device-flasher/-/blob/848f8bf/flasher.go) stops when flashing returns an error.
3. **Wrong model or wrong firmware.** CalyxOS warns that an image for another model [may brick the phone](https://calyxos.org/install/devices/devon/windows); LineageOS warns that wrong firmware can cause [permanent damage](https://wiki.lineageos.org/devices/oriole/install/).
4. **Modifying the system before relocking.** CalyxOS [does not support it](https://calyxos.org/install/devices/devon/windows) for this reason.

/e/OS shows the trade-off clearly. After phones got [stuck in the bootloader](https://gitlab.e.foundation/e/devices/eos-installer/-/issues/33), it decided to [skip relocking](https://gitlab.e.foundation/e/devices/eos-installer/-/issues/36) so users could recover. Users now ask for it back, citing [security and banking apps](https://gitlab.e.foundation/e/devices/eos-installer/-/issues/48). An up-to-date phone can also be refused until the next monthly release, as [this Fairphone 5 report](https://gitlab.e.foundation/e/devices/eos-installer/-/issues/47) shows.

What reduces the risk in existing tools: checking the model and patch level before flashing, verifying the download, stopping on any error, and offering the relock only after a confirmed complete flash. A distro that relocks also has to keep its builds at least as new as the maker's latest update.

## Reusable installer code

| Project | Licence | What it does | Devices | Notes |
|---|---|---|---|---|
| [GrapheneOS web installer](https://github.com/GrapheneOS/grapheneos.org/blob/17c93fb/static/js/web-install.js) | MIT | Unlock, download, flash, lock | Pixel 6 and later | One small script. Release address and device list are written into it |
| [CalyxOS web installer](https://gitlab.com/CalyxOS/calyxos-webinstall) | MIT | Full guided wizard, with rollback check before relock | Pixel, Motorola | Separate app with OS name and release list as configuration. Descends from [android-webinstall](https://github.com/kdrag0n/android-webinstall), last pushed 2023 |
| [CalyxOS fastboot.ts](https://gitlab.com/CalyxOS/fastboot.ts) | MIT per its npm metadata; no licence file in the repo | Browser fastboot library; reads CalyxOS `flash-all.sh` | As above | Active December 2026 |
| [fastboot.js](https://github.com/kdrag0n/fastboot.js) | MIT | Browser fastboot library | Any fastboot phone, in principle | Original last pushed 2024. Forks by [GrapheneOS](https://github.com/GrapheneOS/fastboot.js) and [LineageOS](https://github.com/lineageos-infra/fastboot.js) |
| [/e/OS web installer](https://gitlab.e.foundation/e/devices/eos-installer) | GPLv3 | Guided wizard driven by one JSON file per phone | 31 device files, several brands | [Documented process for adding a phone](https://gitlab.e.foundation/e/devices/eos-installer/-/blob/ce02a9b/CONTRIBUTING.md); has a simulated mode for testing without a phone |
| [LineageOS flash tools](https://github.com/lineageos-infra/updater-client) | Apache-2.0 | Manual adb, fastboot, Samsung and Amlogic tools | Broad | Samsung library [libmjolnir](https://github.com/lineageos-infra/libmjolnir) is MIT |
| [CalyxOS device-flasher](https://gitlab.com/CalyxOS/device-flasher) | Apache-2.0 | Desktop program | Pixel, Motorola, Fairphone, SHIFTphone | Handles Fairphone's second lock |

Google's own [Android Flash Tool](https://source.android.com/docs/setup/test/flash) is not an option to build on: the fastboot.js authors describe it as [closed source and limited to Google's images](https://github.com/kdrag0n/fastboot.js#why).

Trade-offs:

- MIT and Apache code can be adapted under almost any licence. Distributing a modified GPLv3 installer means publishing its source under the GPL.
- The GrapheneOS and CalyxOS installers expect a full factory image. The /e/OS format also supports the recovery-and-sideload style that LineageOS builds use.
- Every installer needs tested, per-model instructions. The library handles USB; it does not make an untested phone safe.

## Unconfirmed

- **Motorola's own terms.** Its unlock page returned an error to automated requests. The Motorola details here come from CalyxOS and LineageOS.
- **Xiaomi's own terms.** Its unlock page returned nothing usable. The details come from LineageOS.
- **Samsung.** Press reports from 2025 say [One UI 8 removes bootloader unlocking](https://www.androidauthority.com/samsung-bootloader-unlocking-disabled-one-ui-8-3581366). I found no official Samsung statement.
- **When rollback protection applies on Fairphones.** The [/e/OS guide](https://doc.e.foundation/devices/FP5/install) says only while locked. A comment in the [/e/OS installer code](https://gitlab.e.foundation/e/devices/eos-installer/-/blob/ce02a9b/app/src/controller/controller.manager.js) says a phone can get stuck regardless of lock state.
- **Success rates and real install times.** No project was found publishing them. Issue trackers show what goes wrong, not how often.
- **LineageOS flash tools run from an Android phone.** The documentation doesn't say.

## Open questions for the spec

1. Must a v0.1 install end with a relocked bootloader, or can it stop unlocked when relocking isn't safe? If it can, what is the user told?
2. Does ease of install limit the phone choice to brands without a manufacturer gate?
3. Is the primary user expected to install mOS alone, with a helper, or to receive a phone with it already installed?
4. Is a second Android phone an acceptable host, so that no computer is needed?
5. Can one spare-time maintainer keep builds at least as new as the manufacturer's updates, so that relocking stays safe?
6. Will mOS ship full factory images? The simplest installers depend on them.
7. What is the supported way back to the original system if the install fails or the user changes their mind?
