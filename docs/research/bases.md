# Which bases could mOS v0.1 be built on?

Research for [issue #2](https://github.com/hbfelizzola/mOS/issues/2). Checked on 2026-12-26.

This file gives facts and trade-offs. It does not pick a base; that is [issue #10](https://github.com/hbfelizzola/mOS/issues/10).

Terms used here:

- **Base**: the existing Android codebase mOS is built from.
- **Older phone**: released 2021-2023, so roughly 3-5 years old.
- **Relock**: install the OS, then lock the bootloader again so the phone only boots software signed with the OS's own key.
- **Vendor code**: the closed firmware and drivers that only the phone's maker can fix.

## Short answer

- **Four bases are realistic: LineageOS, CalyxOS, GrapheneOS and /e/OS.** iodéOS is a fifth, with less clear reuse terms. Plain AOSP is realistic only if mOS writes its own phone support.
- **The main split is phone choice against security.** GrapheneOS has the strongest security and patch speed, on Pixels only. LineageOS covers by far the most older phones, but its official builds do not enforce verified boot. CalyxOS sits between them: 11 older devices that still get maker updates, all relockable, including two Motorolas and a Fairphone.
- **LineageOS can be relocked if you build it yourself.** Its docs describe a verified-boot switch and custom key, and the code for some Pixel, Motorola and Fairphone models already supports it. LineageOS does not support users who relock, so mOS would own the testing.
- **Google now publishes AOSP source twice a year (Q2 and Q4).** Security patches still arrive in between. Google also stopped publishing Pixel device code with Android 16, so Pixels are no longer the easy target they were.
- **Every base except AOSP already absorbs that Pixel work.** A derivative inherits it, and also inherits the risk of that project slowing or stopping. CalyxOS paused releases from August 2025 to July 2026.
- **No base can patch vendor code after the maker stops.** Phone age limits security more than the choice of base does.
- **A derivative must re-release every month.** It signs with its own keys, so it cannot pass on the base's updates. It needs its own builds, signing and update server.
- **Naming is simple.** GrapheneOS and /e/OS require changed versions to use their own name and logo; LineageOS bars using its logos on another ROM. Building needs a 64-bit x86 Linux machine with 32-64 GB RAM and roughly 250-500 GB of disk.

## Comparison

| | AOSP | LineageOS | GrapheneOS | CalyxOS | /e/OS | iodéOS |
|---|---|---|---|---|---|---|
| Current version | Android 17 QPR2 | 24.0 (Android 17) | Android 17 QPR2 | 8.0.5.x (Android 17) | 4.6.1 (Android 16 and 15 builds) | 8 (Android 17) |
| Built on | - | AOSP | AOSP | AOSP, sharing Pixel work with LineageOS | LineageOS | LineageOS |
| Older phones supported | None ready to use | 109 | 8 Pixels, plus Pixel 6/6 Pro as a last resort | 11 with maker updates, 7 more past maker support | 8 devices with official, lockable builds; many more community builds | 13 relockable, plus others that are not |
| Relocked, verified boot | You build it | Off in official builds; possible in your own | Yes, all phones | Yes, all phones | Official builds generally yes, community builds generally no | Yes on about half the list |
| Latest patch level seen | 2026-12-05 | 2026-12-01 | 2026-12-05, plus early access to later patches | November 2026 bulletin | 2026-12-01 | Not confirmed |
| Update size, Pixel 7a | - | 1.56 GB | 1.69 GB | 1.99 GB | Not confirmed | Not confirmed |
| What to remove for "light" | Little, but basics must be added | A handful of media apps | Very little | microG, app stores and several apps | Most: Murena apps and cloud services | Not confirmed |
| Name and logo rules | "Android" is restricted | Logos not allowed on other ROMs | Must rebrand | None found | Must rename and use own update server | None found |
| Build machine | 64 GB RAM, 400 GB disk | 64 GB RAM, 400 GB disk | 32 GB RAM, about 236 GB disk | 32 GB RAM (64 advised), 500 GB disk | No current official figure found | Not confirmed |

Sources for each cell are in the sections below.

## What Google changed, and what it means

### Source now comes twice a year

- Google's AOSP site says that from 2026 it [publishes source in Q2 and Q4](https://source.android.com/), and that builders should use the `android-latest-release` branch.
- That branch [currently points to Android 17 QPR2](https://source.android.com/docs/whatsnew/site-updates#aosp-changes), published as [`android-17.0.0_r2` with patch level 2026-12-05](https://source.android.com/docs/setup/reference/build-numbers).
- The in-between quarterly releases (QPR1 and QPR3) reach Pixels but not AOSP. CalyxOS says this [leaves its Pixel builds unable to take new vendor code promptly](https://calyxos.org/news/2026/10/01/android-17-is-here/) until matching source appears.
- LineageOS has [moved to a six-month cycle](https://github.com/LineageOS/www/blob/078b6689a3ce6c41423a8fa60379aa1283850233/_posts/blog/2026-02-08-Changelog-31.md) to match, and says its process is otherwise not much changed.

### Security patches are uneven

- Google still posts a [bulletin every month](https://source.android.com/docs/security/bulletin/asb-overview), but the contents vary a lot. Counting CVE IDs on each 2026 bulletin page gives:

| Jan | Feb | Mar | Apr | May | Jun | Jul | Aug | Sep | Oct | Nov | Dec |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 107 | 2 | 1 | 114 | 0 | 0 | 171 | 25 | 212 | 21 |

- These are my own counts and include chipmaker entries. [July](https://source.android.com/docs/security/bulletin/2026/2026-07-01) says outright that it has no vulnerabilities; [November](https://source.android.com/docs/security/bulletin/2026/2026-11-01) is the largest.
- Google's overview page still says platform fixes reach AOSP [after the quarterly bulletins](https://source.android.com/docs/security/bulletin/asb-overview), yet the [October](https://source.android.com/docs/security/bulletin/2026/2026-10-01) and November bulletins also list AOSP fixes. Plan for a release in any month.
- Phone makers get patches early. GrapheneOS said in October 2025 that the new system gives [about three months of early access](https://discuss.grapheneos.org/d/27068-grapheneos-security-preview-releases), with permission to ship binaries but not source until the embargo ends.
- Current bulletins list fixes for [Android 14, 15, 16, 16 QPR2 and 17](https://source.android.com/docs/security/bulletin/2026/2026-12-01). An older Android version can therefore still be patched, for now.

### Pixel device code is gone from AOSP

- LineageOS reported in October 2025 that Pixel kernels come only as [history-stripped archives on request, with no device trees, hardware layers or configs](https://github.com/LineageOS/www/blob/078b6689a3ce6c41423a8fa60379aa1283850233/_posts/blog/2025-10-11-Changelog-30.md). It concluded that Pixels are now no easier to support than other brands.
- Asked directly, a Google engineer [pointed people to the Cuttlefish virtual device and generic images](https://groups.google.com/g/android-building/c/z-aNfgBfFM4) and did not say whether Pixel code would return.
- CalyxOS says it [maintains base Pixel device trees together with LineageOS](https://calyxos.org/news/2026/04/01/calyxos-progress-update-3/). GrapheneOS maintains its own [tool that generates Pixel vendor files](https://grapheneos.org/build).

| Base | Effect of these changes |
|---|---|
| AOSP | Worst hit. There is no ready-made phone target. |
| LineageOS | Pixels are no longer guaranteed early support. Other brands never relied on Google's Pixel code. |
| GrapheneOS | Absorbs the work itself. Shipped QPR2 on 4 December and has early access to patches. |
| CalyxOS | Vendor updates on Pixels can lag. Its team is small. |
| /e/OS and iodéOS | Inherit whatever LineageOS achieves, later. iodé says [Pixels are affected far more than its Qualcomm phones](https://blog.iode.tech/?p=5854). |

## Limits that apply to every base

- **Vendor code.** CalyxOS says that once a maker stops updating a phone, [some firmware holes stay open](https://calyxos.org/docs/guide/device-support/). GrapheneOS says its extended releases [cannot give full security patches](https://grapheneos.org/faq) and are a last resort.
- **Kernel age.** kernel.org's long-term list now [starts at version 6.1](https://www.kernel.org/category/releases.html). In [LineageOS's device data](https://github.com/LineageOS/lineage_wiki/tree/f09fc3896481b5f9c2f468c6c374b502b2806691/_data/devices), 98 of the 109 older phones run something older. Pixels 6 to 8 run 6.1, listed until December 2027. Google keeps its own Android kernels going longer in some cases, for example [5.10 until after April 2027](https://source.android.com/docs/whatsnew/site-updates).
- **Custom keys depend on the phone.** Relocking with your own key needs a phone that accepts a [user-set root of trust](https://source.android.com/docs/security/features/verifiedboot/device-state). Such phones show a notice at every boot. Locking or unlocking wipes the phone.
- **Generic images are not a shortcut.** Google's [generic system image](https://source.android.com/docs/core/tests/vts/gsi) needs an unlocked phone and is meant for testing. LineageOS [does not ship official ones](https://github.com/LineageOS/www/blob/078b6689a3ce6c41423a8fa60379aa1283850233/_posts/blog/2026-10-11-Changelog-32.md) because results vary by maker, and [iodé's cannot be relocked](https://iode.tech/iodeos-official-supported-devices/).

## Each base in detail

### AOSP

- **Phones:** no ready-made target for a retail phone. mOS would write and maintain device support itself, or borrow it from LineageOS.
- **Patches:** the source of everyone else's patches. The [tags](https://android.googlesource.com/platform/manifest/+refs) show separate monthly security releases for Android 14 to 17.
- **Licence:** the project [prefers Apache 2.0](https://source.android.com/license); some parts, such as the kernel, are GPLv2.
- **Name:** "Android" on devices, packaging or marketing is [limited to compatible devices](https://developer.android.com/distribute/marketing-tools/brand-guidelines), and it cannot be part of a product name.
- **Build:** [64 GB RAM and 400 GB disk](https://source.android.com/docs/setup/start/requirements). Google quotes about 6 hours on a 6-core machine and 40 minutes on 72 cores.
- **Trade-off:** the cleanest start and the most work.

### LineageOS

- **Phones:** 302 maintained phone models, 109 of them from 2021-2023, and 104 of those already on 24.0. This is my count from the project's [device data](https://github.com/LineageOS/lineage_wiki/tree/f09fc3896481b5f9c2f468c6c374b502b2806691/_data/devices). Xiaomi (29) and Motorola (28) lead. It includes low-end phones with 2-4 GB RAM, such as the moto g pure and Redmi 12C.
- **Verified boot in official builds:** not enforced. The project's rules [require system verification to be disabled on userdebug builds](https://github.com/LineageOS/charter/blob/c1d68396a32eca92abfc0d12e5cb4bdd8ba18394/device-support-requirements.md#verity), and submitted devices [must use that build type, which leaves debugging features in](https://github.com/LineageOS/lineage_wiki/blob/f09fc3896481b5f9c2f468c6c374b502b2806691/pages/submission_expectations.md).
- **Relocking:** the FAQ [warns that few phones allow it and that it can leave a phone unusable](https://github.com/LineageOS/lineage_wiki/blob/f09fc3896481b5f9c2f468c6c374b502b2806691/_data/faq.yml), and gives no support for it.
- **Verified boot in your own builds:** the [signing guide](https://github.com/LineageOS/lineage_wiki/blob/f09fc3896481b5f9c2f468c6c374b502b2806691/pages/signing_builds.md) explains how to make a key and switch on `WITH_AVB`. Device code that handles the switch includes the [moto g32/g42/g52 family](https://github.com/LineageOS/android_device_motorola_sm6225-common/blob/lineage-24.0/BoardConfigCommon.mk) and [Fairphone 4](https://github.com/LineageOS/android_device_fairphone_FP4/blob/lineage-24.0/BoardConfig.mk), plus the Pixel 6, 7 and 8 families. I have not tested any of them.
- **Patches:** official moto g52 builds [carried the 2026-12-01 level](https://download.lineageos.org/devices/rhode/builds) from 12 December, against a 7 December bulletin. That level covers Android itself, not the 2026-12-05 chipmaker fixes. Kernel fixes are only a ["should" in the project rules](https://github.com/LineageOS/charter/blob/c1d68396a32eca92abfc0d12e5cb4bdd8ba18394/device-support-requirements.md#cve), so they depend on each phone's maintainer.
- **QPR2:** a [`lineage-24.2` branch](https://github.com/LineageOS/android/tree/lineage-24.2) is active. The builds I checked are still 24.0.
- **Footprint:** no Google apps. The [app list](https://github.com/LineageOS/android_vendor_lineage/blob/lineage-24.0/config/common_mobile_full.mk) adds a calendar, music player, recorder, camera, PDF viewer, backup and audio effects to the basics. It also ships ["mini" and low-RAM "go" configurations](https://github.com/LineageOS/android_vendor_lineage/tree/lineage-24.0/config), which suit a light build.
- **Licence and name:** its own code is mostly [Apache 2.0](https://github.com/LineageOS/android_vendor_lineage/blob/lineage-24.0/LICENSE). The [brand guide](https://docs.google.com/presentation/d/1VmxFrVqkjtNMjZbAcrC4egp8C_So7gjJR3KuxdJfJDo/edit) says not to use its logos to brand another ROM or imply endorsement.
- **Build:** [64 GB RAM and 400 GB disk](https://github.com/LineageOS/lineage_wiki/blob/f09fc3896481b5f9c2f468c6c374b502b2806691/_includes/templates/device_build_before_init.md) for current versions. Vendor files are extracted from a phone or an install package.
- **Trade-off:** the widest choice of cheap older phones, but mOS has to add and prove the security that LineageOS leaves off.

### GrapheneOS

- **Phones:** [Pixels only](https://grapheneos.org/faq). Older ones with full support, and the maker's minimum end date:

| Phone | Support ends |
|---|---|
| Pixel 6a | July 2027 |
| Pixel 7, 7 Pro | October 2027 |
| Pixel 7a | May 2028 |
| Pixel Fold, Pixel Tablet | June 2028 |
| Pixel 8, 8 Pro | October 2030 |

- Pixel 6 and 6 Pro passed their end date in October 2026 and [were not moved to QPR2](https://grapheneos.org/releases). The project recommends Pixel 8 or later, which add hardware memory tagging.
- **Other brands:** Motorola support is [reported for 2027 flagships](https://www.androidauthority.com/grapheneos-motorola-partnership-announced-3645710), not older or cheap phones. I saw this in search results only. The FAQ says the code [can be built for other phones](https://grapheneos.org/faq), but that most cannot reach its security bar.
- **Verified boot:** required, with rollback protection. The [build guide](https://grapheneos.org/build) covers making your own keys.
- **Patches:** the fastest here. It shipped [QPR2 with the full 2026-12-05 level on 4 December](https://grapheneos.org/releases). Optional preview builds carry patches from bulletins months ahead.
- **What a derivative loses:** the source for those early patches is [private until the embargo ends](https://discuss.grapheneos.org/d/27068-grapheneos-security-preview-releases). mOS would get the regular releases only.
- **Footprint:** [only essential apps and no Google apps](https://grapheneos.org/features). Google Play is an optional install with no special privileges.
- **Licence and name:** [open source and permissive, with no GPLv3 code](https://grapheneos.org/faq). The name and logo are trademarks. Changed versions must be rebranded and described as a separate OS based on GrapheneOS.
- **Build:** [32 GB RAM, about 136 GB for source and 100 GB per build](https://grapheneos.org/build). The guide also covers the update server, which can be plain static hosting.
- **Trade-off:** the least security work for mOS, on the narrowest set of phones. mOS would also need a clear reason to exist beside GrapheneOS itself.

### CalyxOS

- **Status:** back after a break. It [paused in August 2025](https://calyxos.org/news/2025/08/01/a-letter-to-our-community/), [returned on 1 July 2026](https://calyxos.org/news/2026/07/01/calyxos-official-release-is-back/) with new signing hardware, and has [released regularly since](https://calyxos.org/news/).
- **Phones:** from its [support page](https://calyxos.org/docs/guide/device-support/). Dates marked * are the project's estimates.

| Older phone | Security updates until |
|---|---|
| Pixel 6a | July 2027 |
| Pixel 7, 7 Pro | October 2027 |
| Pixel 7a | May 2028 |
| Pixel Fold, Pixel Tablet | June 2028 |
| Pixel 8, 8 Pro | October 2030 |
| Fairphone 5 | September 2031* |
| moto g84 5G | February 2027* |
| moto g34 5G | January 2027* |
| Past maker support: Pixel 5a, 6, 6 Pro, Fairphone 4, moto g32, g42, g52 | February 2027 |

- **Verified boot:** [custom-key verified boot on every supported phone](https://calyxos.org/install/devices/FP4/linux/). This is the best evidence that some Motorolas and Fairphones accept a third party's key.
- **Patches:** it applies bulletins monthly, but non-Pixel phones get vendor fixes [a month or two behind](https://calyxos.org/news/2026/10/01/android-17-is-here/). The latest security release I found is [10 November](https://calyxos.org/news/2026/11/10/november-security-updates/), followed by a [feature update on 1 December](https://calyxos.org/news/2026/12/01/november-feature-update/). I found no post for the December bulletin.
- **QPR2:** the project's [`android17-qpr2` branch](https://gitlab.com/CalyxOS/platform_manifest/-/blob/android17-qpr2/default.xml) still referenced the June source when I checked.
- **Footprint:** heavier. The [app list](https://gitlab.com/CalyxOS/vendor_calyx/-/blob/android17/config/common.mk) includes microG (an open replacement for Google services), its own Chromium, a firewall, a text-to-speech engine and backup. More apps are [offered during setup](https://calyxos.org/docs/guide/apps/).
- **Licence and name:** I found no trademark policy or single software licence statement.
- **Build:** [32 GB RAM minimum, 64 GB advised, about 500 GB disk](https://calyxos.org/docs/development/build/). Its [signing guide is out of date](https://calyxos.org/docs/development/build/sign/) since the hardware-key change.
- **Trade-off:** relocking already works beyond Pixels, but the team is small, has stopped once, and several of its cheap phones leave support in early 2027.

### /e/OS

- **Status:** active. [Version 4.6.1](https://gitlab.e.foundation/e/os/releases/-/releases) came out on 25 December 2026 with patches to 1 December. Its Android 16 build is based on LineageOS 23.0, behind LineageOS's current 24.0.
- **Phones:** [251 listed](https://doc.e.foundation/devices/). About 25 have official builds. Among 2021-2023 devices, eight are official and lockable: Fairphone 4 and 5, Pixel 7, 8 and Tablet, Murena One and Two, and Teracube 2e.
- **Verified boot:** the list marks official builds as generally lockable and community builds as generally not. The Pixel 7a, for example, is [community, not lockable](https://doc.e.foundation/devices/lynx/).
- **Update types:** [official and community builds are both monthly](https://doc.e.foundation/os/build-status/); community builds need a manual reinstall to change Android version.
- **Footprint:** the most to remove. [Release notes](https://gitlab.e.foundation/e/os/releases/-/releases) show its own store, browser, mail and cloud sync, password manager, parental controls and privacy tools, plus microG.
- **Name:** [clear rules](https://doc.e.foundation/os/advanced/build/). A changed version must drop the /e/OS name and logo, say it is a fork, and run its own update server.
- **Trade-off:** aimed at a similar user to mOS, but it adds a layer on top of LineageOS that mOS would mostly strip out.

### iodéOS

- **Status:** active. [Version 8](https://blog.iode.tech/all) is based on Android 17 and LineageOS 24.
- **Phones:** its [device list](https://iode.tech/iodeos-official-supported-devices/) says plainly which can be relocked. From 2021-2023 those are Fairphone 4 and 5, Pixel 6, 6 Pro, 6a, 7, 7 Pro, 7a, 8 and 8 Pro, and moto g32, g42 and g52. OnePlus, Samsung, Sony and Xiaomi models cannot.
- **Licence:** the company says [all of it is open source](https://blog.iode.tech/iodeos-is-open-source/), but I found no single licence, name policy or build guide.
- **Trade-off:** more useful as proof that LineageOS can be relocked on these phones than as a base.

### Looked at and set aside

- **DivestOS** hardened LineageOS for old phones and [ended in December 2024](https://en.wikipedia.org/wiki/DivestOS). It was one person's project, which makes it a useful warning for mOS.
- **AXP.OS** continues that work. Its [public GitHub mirrors](https://github.com/AXP-OS) were last updated in mid-2026, and the main code server needs a login. I could not confirm its phones or patch level.

## What a derivative has to do to keep up

1. Merge the base's changes and the bulletin fixes each month, including months with very large bulletins.
2. Pull updated vendor code for each phone when its maker releases it.
3. Build, test on a real phone, sign and publish. Users cannot move between a base's builds and mOS builds without new keys, which for a relocked phone means a wipe.
4. Move to the new AOSP release every six months.
5. Keep the signing keys safe for good. GrapheneOS notes that [changing keys means reflashing and wiping](https://grapheneos.org/build).

The fewer changes mOS makes to its base, the smaller steps 1 and 4 are.

## Not confirmed

- Whether relocking works on LineageOS-based builds signed by mOS. The code supports it; nobody has tried it here.
- Installed size and memory use. The Pixel 7a figures are compressed update sizes, and the projects may not bundle the same firmware, so treat them as a rough guide. Sources: [GrapheneOS](https://releases.grapheneos.org/), [LineageOS](https://download.lineageos.org/devices/lynx/builds), [CalyxOS](https://calyxos.org/get/ota/).
- CalyxOS's status for the December bulletin, its software licence and any trademark policy.
- /e/OS's current build machine needs. Its documentation page links to forum posts instead.
- iodéOS's patch level, licence and build steps.
- GrapheneOS's Motorola plans, which I saw only in press coverage.
- Whether Google will ever publish Pixel device code again.

## Open questions for the spec

1. Must v0.1 have a relocked bootloader? If yes, LineageOS stays in only on phones where mOS proves custom-key boot itself.
2. How much vendor support must a v0.1 phone have left? Several cheap candidates end in early 2027, possibly before v0.1 ships.
3. Does mOS accept a phone whose kernel is no longer maintained upstream? Most non-Pixel older phones are in that group.
4. What does mOS offer that its base does not? On a Pixel, GrapheneOS is already minimal, secure and [installable from a browser](https://grapheneos.org/install/web).
5. What happens to users if the base pauses, as CalyxOS did for 11 months?
6. How quickly must mOS ship after a bulletin, given one spare-time maintainer?
7. Does "light" mean fewer apps, lower memory use, or a smaller download? The bases differ clearly on the first and only slightly on the last.
