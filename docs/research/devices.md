# Which 3-5 year old phones can stay secure on a custom OS?

Research for [issue #3](https://github.com/hbfelizzola/mOS/issues/3). Facts checked on 2026-12-26. "3-5 years old" here means released about 2021-2023. This file compares phones; it does not pick one.

## Short answer

A phone can stay secure on a custom OS only if both of these hold:

1. **It relocks with our own key**, so verified boot keeps working.
2. **Its maker still ships firmware patches**, because no custom OS can write those itself.

| Group | Phones |
|---|---|
| Both hold, and a relocking distro already ships for it | Pixel 6a, 7, 7 Pro, 7a, 8, 8 Pro; Fairphone 4 and 5; moto g84 5G |
| Both hold, but relocking rests on one or two user reports | Motorola ThinkPhone, Nothing Phone (2) |
| Relocks, but firmware patches have ended | Pixel 5a, 6, 6 Pro; moto g32, g42, g52; Nothing Phone (1); Sony Xperia 1 V, 5 IV, 10 V |
| Ruled out: no working relock found | Samsung, Xiaomi/Redmi/POCO, OnePlus (2021 and later) |

- **Truly low-end phones are the gap.** The cheap relockable models (moto g32, g42, g52) stopped getting firmware patches in 2025. No low-end phone from 2021-2023 was found that passes both tests.
- **Most of the good group is short-lived.** Pixel 6a, Pixel 7, moto g84 and Nothing Phone (2) all lose maker patches between July and October 2027. Only Pixel 8 (October 2030) and Fairphone 5 (at least 2031) go well past 2028.
- **Relocking can fail or brick a phone** if our build has a lower anti-rollback number than the firmware already on it. This affects Motorola and Fairphone in particular, and it is a recurring release task, not a one-time setup step.

## Comparison

"Patches end" is the maker's date for firmware and security updates. Bases: **G** GrapheneOS, **C** CalyxOS, **L** LineageOS, **E** /e/OS, **I** iodéOS. A star means that base documents relocking on that phone. Specs come from the linked LineageOS page.

| Phone (release) | Unlock | Relock with own key | Patches end | Bases | RAM / storage | Refurbished price, approx. |
|---|---|---|---|---|---|---|
| [Pixel 8](https://wiki.lineageos.org/devices/shiba/) (Oct 2023) | Toggle, no code | Yes, official | Oct 2030 | G\* C\* L E\* I\* | 8 / 128-256 GB | €290 |
| [Pixel 7a](https://wiki.lineageos.org/devices/lynx/) (May 2023) | Toggle, no code | Yes, official | May 2028 | G\* C\* L E I\* | 8 / 128 GB | €230 |
| [Pixel 7](https://wiki.lineageos.org/devices/panther/) (Oct 2022) | Toggle, no code | Yes, official | Oct 2027 | G\* C\* L E\* I\* | 8 / 128-256 GB | €210 |
| [Pixel 6a](https://wiki.lineageos.org/devices/bluejay/) (Jul 2022) | Toggle, no code | Yes, official | Jul 2027 | G\* C\* L E I\* | 6 / 128 GB | €185 |
| [Fairphone 5](https://wiki.lineageos.org/devices/FP5/) (Aug 2023) | Toggle, needs internet | Yes, shipped by distros | At least 2031 | C\* L E\* I\* | 8 / 256 GB ([6 / 128 GB](https://www.refurbed.de/en-de/p/fairphone-5/) also exists) | €530 (a) |
| [Fairphone 4](https://wiki.lineageos.org/devices/FP4/) (Sep 2021) | Toggle, needs internet | Yes, but see test keys below | Goal of 2028 | C\* L E\* I\* | 6-8 / 128-256 GB | €240 (a) |
| [moto g84 5G](https://wiki.lineageos.org/devices/bangkk/) (Aug 2023) | Code from Motorola | Yes, shipped by CalyxOS | Aug 2027 | C\* L E | 8-12 / 256 GB | €110-240 (a) |
| [ThinkPhone](https://wiki.lineageos.org/devices/bronco/) (Jan 2023) | Code from Motorola | One user report | Jan 2028 | L E | 8-12 / 128-512 GB | €299 |
| [Nothing Phone (2)](https://wiki.lineageos.org/devices/Pong/) (Jul 2023) | Toggle, no code (b) | User report | Jul 2027 (b) | L (Android 16) E | 8-12 / 128-512 GB | €335 |
| [Pixel 6](https://wiki.lineageos.org/devices/oriole/) (Oct 2021) | Toggle, no code | Yes, official | **Ended** Oct 2026 | G\* (stopgap) C\* L E I\* | 8 / 128-256 GB | €168 |
| [moto g52](https://wiki.lineageos.org/devices/rhode/) (Apr 2022) | Code from Motorola | Yes, shipped by CalyxOS | **Ended** Apr 2025 | C\* L E I\* | 4-6 / 64-256 GB | €122 (a) |
| [moto g42](https://wiki.lineageos.org/devices/hawao/) (Jun 2022) | Code from Motorola | Yes, shipped by CalyxOS | **Ended** Jun 2025 | C\* L E I\* | 4-6 / 64-128 GB | Not found |
| [moto g32](https://wiki.lineageos.org/devices/devon/) (Aug 2022) | Code from Motorola | Yes, shipped by CalyxOS | **Ended** Aug 2025 | C\* L E I\* | 4-8 / 64-256 GB | €107 (a) |
| [Nothing Phone (1)](https://wiki.lineageos.org/devices/Spacewar/) (Jul 2022) | Toggle, no code (b) | User report | **Ended** Jul 2026 | L E | 8-12 / 128-256 GB | €275 |
| [Xperia 10 V](https://wiki.lineageos.org/devices/pdx235/) (Jun 2023) | Code from Sony | User report | **Ended** Jun 2026 (b) | L E | 6-8 / 128 GB | £150-205 (a) |
| [Galaxy A53 5G](https://wiki.lineageos.org/devices/a53x/) (Mar 2022) | Blocked from One UI 8 on | None found | Still on [Samsung's list](https://security.samsungmobile.com/workScope.smsb) | L | 4-8 / 128-256 GB | €170 |

**Prices** are the lowest refurbished offer on [refurbed.de](https://www.refurbed.de/en-de/) on 2026-12-26 for the default configuration, in Germany. Prices elsewhere will differ.

(a) Weaker price data, seen only in search results and not opened: netzwelt.de average (Fairphone 5, December 2026), one eBay.de listing (Fairphone 4, March 2026), undated listings (moto g84, g52, g32), a UK price tracker (Xperia 10 V). refurbed.de had no stock of the Fairphones or these Motorola models on the day.

(b) From secondary sources; see the details.

**Just outside the age window:** moto g34 5G (launched January 2024) and moto g 5G 2024 (March 2024) are the cheapest relockable phones still patched, with 4 GB RAM versions. Their patches end in [January and March 2027](https://en-us.support.motorola.com/app/software-security-update), probably before v0.1 ships.

## What makes a phone "stay secure"

### Relocking with our own key

- Android lets a maker offer a "user-settable root of trust": the owner installs their own signing key, and the locked phone then boots only software signed with that key or the maker's key. It is [optional, and Pixels support it](https://source.android.com/docs/security/features/verifiedboot/device-state).
- A phone relocked this way shows a [yellow warning at every start](https://source.android.com/docs/security/features/verifiedboot/boot-flow), for up to ten seconds. That is normal, but a non-technical owner will see it.
- [Google is the only maker that officially documents this](https://github.com/chenxiaolong/avbroot/issues/299). For all others the evidence is that a distro ships it or a user reported it working.
- LineageOS supports many of these phones but [warns against relocking](https://wiki.lineageos.org/faq/). Being on its device list says nothing about verified boot.

### Firmware patches from the maker

- Android's monthly bulletin has [two parts](https://source.android.com/docs/security/bulletin/2026/2026-11-01). The second includes closed-source chip components, such as Qualcomm's, which only the maker can ship.
- GrapheneOS says it can [fully patch a phone only while the maker still releases updates](https://grapheneos.org/faq#device-lifetime), and calls its extended releases a last resort.
- CalyxOS says the same: after the maker's last update, [firmware holes found later stay open](https://calyxos.org/docs/guide/device-support/).

### Anti-rollback: the trap

Phones refuse to boot software with a lower rollback number than they have already seen. That blocks old, vulnerable versions, but it also catches custom builds that lag behind the maker.

- CalyxOS warns that a Motorola phone whose previous firmware had a higher number [may not start if relocked](https://calyxos.org/motorola-relock/). Its installer now checks first and leaves the phone unlocked if the numbers don't fit.
- It had to [withdraw downloads](https://calyxos.org/install/antirollback-update-pending/) for affected phones after maker updates. The page lists none today.
- Fairphone warns that relocking with an [older patch level than before can brick the phone](https://support.fairphone.com/hc/en-us/articles/10492476238865-How-to-unlock-or-lock-your-Fairphone-s-bootloader).
- Users report that Motorola phones [do not reset the number when unlocked](https://github.com/chenxiaolong/avbroot/issues/299#issuecomment-3212803058), and that [setting it too high](https://github.com/chenxiaolong/avbroot/issues/299#issuecomment-3765728735) would block a return to the original software.
- Pixels have a version of this too: the May 2025 update for Pixel 6 and 8 series [raised the bootloader's number](https://developers.google.com/android/images), so older builds no longer boot. CalyxOS otherwise calls Pixels [safe to relock at any time](https://calyxos.org/docs/guide/security/bootloader-lock/).

## What is lost

**If the phone cannot relock:**

- Verified boot is off, so [any modified system image will start](https://doc.e.foundation/os/learn/bootloader-relocking/).
- Malware that gets in can survive restarts and even a factory reset, and encryption is less tied to an intact system (same source).
- Someone holding the phone can change its software. Android's own warning text says [not to keep sensitive data on it](https://source.android.com/docs/security/features/verifiedboot/boot-flow).

**If the maker's patches have ended:**

- The Android part and the open-source kernel can still be fixed. Bootloader, modem and other closed firmware cannot.
- CalyxOS says those parts being years out of date [does not meet its standard](https://calyxos.org/news/2026/11/19/community-update/), even if it ported a newer kernel. It plans to end support for moto g32, g42, g52 and Pixel 5a in February 2027.

**Even when both hold:** apps that demand Google's device check can still refuse to run. On Android 13 and later that check needs a locked phone running [a certified manufacturer image](https://developer.android.com/google/play/integrity/verdicts). Relocking does not change this.

## Details by brand

### Google Pixel

- **Unlock:** a settings toggle plus one command. Phones sold by Verizon [cannot be unlocked](https://calyxos.org/install/), and other carrier models may be blocked, so second-hand buyers must check.
- **Patch dates:** Google promises [5 years for Pixel 6a to 7a and 7 years from Pixel 8](https://support.google.com/pixelphone/answer/4457705?hl=en), and says Pixel 6 and older get no more updates. GrapheneOS lists the [end months](https://grapheneos.org/faq#device-lifetime).
- **Stronger hardware:** the Pixel secure chip limits PIN guessing in hardware ([Weaver](https://grapheneos.org/faq#encryption)). GrapheneOS only officially supports phones that have this. Pixel 8 is also the first to meet its full current requirements, including [memory tagging](https://grapheneos.org/faq#future-devices).
- **More work than before:** Google [stopped publishing Pixel device code](https://lineageos.org/Changelog-30/), so projects now maintain it themselves. CalyxOS says this can [delay Pixel firmware updates](https://calyxos.org/install/devices/panther/linux/).
- **Battery faults on used phones:** some Pixel 6a units [lose capacity after 400 charge cycles](https://support.google.com/pixelphone/answer/16340779?hl=en) by a mandatory safety update, and the free replacement scheme ended on 2026-07-08. Some Pixel 7a batteries [swell](https://support.google.com/pixelphone/answer/16043453?hl=en); that cover lasts 3 years from purchase.

### Fairphone

- **Unlock:** supported by the maker, and [no longer needs a code](https://www.fairphone.com/bootloader-unlocking-code-for-fairphone) on current software. It does not automatically void the hardware warranty.
- **Patch dates:** Fairphone 5 gets [at least eight years from August 2023](https://support.fairphone.com/hc/en-us/articles/9979180437393-How-long-will-my-Fairphone-receive-software-and-security-updates), with updates every two months since mid-2026. For Fairphone 4, 2028 is a goal, not a promise.
- **Fairphone 4 test keys:** in 2022, users found its original software [signed with publicly known test keys](https://forum.fairphone.com/t/bootloader-avb-keys-used-in-roms-for-fairphone-3-4/83448). Because a locked phone may accept the maker's key as well as ours, someone could in theory sign software that a relocked Fairphone 4 accepts. That last step is our inference. Whether it still applies, or affects Fairphone 5, is unconfirmed.
- **Base support is shrinking for Fairphone 4:** CalyxOS plans to [end full support in February 2027](https://calyxos.org/news/2026/11/19/community-update/).

### Motorola

- **Unlock:** needs a Motorola account and a code, accepts legal terms, and [voids the warranty](https://en-us.support.motorola.com/app/standalone/bootloader/unlock-your-device-a). Motorola says [most recent phones qualify, but not carrier models](https://en-us.support.motorola.com/app/answers/detail/a_id/87215) such as Verizon, AT&T and Tracfone. CalyxOS says the toggle can take [up to a week](https://calyxos.org/news/2025/05/28/new-motorola-device-support/) to appear on new phones.
- **Relock varies by model.** CalyxOS ships relocked builds for [g32, g42, g52, g84, g34/g45 and g 5G 2024](https://calyxos.org/install/), with a browser-based installer. iodéOS lists [Edge 30 and Edge 40 Pro as not lockable](https://community.iode.tech/t/editable-list-iodeos-official-unofficial-devices/1877). Do not assume any other model works.
- **Patch dates** come from [Motorola's update page](https://en-us.support.motorola.com/app/software-security-update), which calls them plans, not commitments. Phones not listed get nothing more; g32, g42 and g52 are not listed. Their end months come from [CalyxOS's device data](https://gitlab.com/CalyxOS/calyxos.org/-/blob/main/pages/_data/devices.yml).
- **Conflict on moto g84:** that same CalyxOS file says Motorola's support ended in September 2026, while Motorola's US page says August 2027. This file uses Motorola's date. CalyxOS was still picking up [new Motorola firmware for it in October 2026](https://calyxos.org/news/2026/10/30/october-feature-update/), and estimates its own support [until February 2027](https://calyxos.org/docs/guide/device-support/).
- **ThinkPhone:** one user got a relocked LineageOS build working, but only after [raising the rollback number by hand](https://github.com/chenxiaolong/avbroot/issues/494#issuecomment-3221394416).
- **GrapheneOS on Motorola** is planned for [future phones only](https://9to5google.com/2026/03/01/motorola-confirms-grapheneos-partnership-for-a-future-smartphone-porting-features/), so it does not help here.

### Nothing

- Phone (1) and (2) are [reported to relock with a custom key](https://github.com/chenxiaolong/avbroot/issues/299); Phone (2a) does not. No distro was found that officially ships relocked builds for them.
- Unlocking needs [no code](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame/blob/main/brands/nothing/README.md), according to a community tracker.
- Phone (1) got its [last update in July 2026](https://9to5google.com/2026/07/04/nothing-officially-ends-phone-1-software-updates-with-a-final-farewell/). Press reports put the end for Phone (2) at July 2027; no official page was found.

### Sony

- Sony [gives out unlock codes](https://opendevices.sony.net/aosp-on-xperia-open-devices/get-started/unlock-bootloader), but not for US versions of the Xperia 1 IV and 5 IV. It may void the warranty.
- Users report relocking on [Xperia 1 V, 5 IV and 10 V](https://github.com/chenxiaolong/avbroot/issues/299).
- **Not ruled out by locks, but by age:** every Xperia 1, 5 and 10 model from 2021-2023 has [passed its security end date](https://endoflife.date/sony-xperia), the last being Xperia 5 V in August 2026.

## Ruled out

| Brand | Why |
|---|---|
| **Samsung** | Press reports say One UI 8 (Android 16) [removed bootloader unlocking](https://www.gsmarena.com/samsung_restricts_bootloader_unlocking_on_one_ui_8_devices-news-68788.php), so an updated phone cannot be converted. No Samsung statement was found. US models were [already locked](https://9to5google.com/2025/07/26/samsung-galaxy-one-ui-8-bootloader-unlock/). LineageOS for Galaxy A53 needs the older [Android 15 firmware](https://wiki.lineageos.org/devices/a53x/). No model was found that relocks with a custom key, and unofficial software [permanently trips a hardware fuse](https://docs.samsungknox.com/admin/knox-admin-portal/kbas/kba-360039680233/). |
| **Xiaomi, Redmi, POCO** | Some models accept a custom key but [ignore it at boot](https://github.com/chenxiaolong/avbroot/issues/299); a relocked Xiaomi 13 [would not start](https://github.com/chenxiaolong/avbroot/issues/299#issuecomment-4296983515). Unlocking is limited to [one phone per year with a waiting period](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame/blob/main/brands/xiaomi/README.md), per a community tracker. Many 2021-2022 models are on Xiaomi's [no-more-updates list](https://trust.mi.com/misrc/updates/phone?tab=policy). |
| **OnePlus** | Unlocking works on global models, but relocking [stopped working with the Android 12 firmware](https://calyxos.org/news/2022/07/06/oneplus-android-12-relock-issue/), and CalyxOS dropped its OnePlus builds. Trying it can [brick a OnePlus 11](https://github.com/chenxiaolong/avbroot/issues/290). |
| **Realme, Oppo** | Unlocking depends on [model and region, through a special app](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame/blob/main/brands/oppo/README.md). No evidence of relocking was found. |
| **Phones with Unisoc chips** (many of the cheapest) | [No official unlocking](https://github.com/zenfyrdev/bootloader-unlock-wall-of-shame/blob/main/brands/motorola/README.md), per the same tracker. |

## Trade-offs for the device decision

- **Longest life:** Pixel 8 and Fairphone 5, at the highest prices in the list.
- **Lowest price with both tests passed:** Pixel 6a (6 GB RAM, about €185), with seven months of patches left and a battery risk. The moto g84 may be cheaper, with eight months left.
- **Middle:** Pixel 7a, with 17 months left, 8 GB RAM and a known battery-swelling fault in some units.
- **Closest to "low-end":** moto g32, g42 and g52 relock properly but cannot be called fully patched.
- **Least work for one person:** Pixels have the most bases and the most reliable relocking. Motorola and Fairphone need the rollback number checked against every maker update.

## Open questions

**Could not be confirmed:**

- Whether Fairphone 4 still uses public test keys, and whether Fairphone 5 ever did.
- Which end date is right for moto g84 (see Motorola above).
- Nothing's official patch end date for Phone (2).
- Sony's own support table, which refused access; the dates come from endoflife.date, which cites it.
- Whether Motorola models not listed above, especially those with MediaTek chips, can relock.
- Whether any 2021-2023 Samsung on older firmware can relock with a custom key. No evidence was found either way beyond distro lists saying no.
- Current prices for Fairphone 4 and 5 and the Motorola g series.

**For the spec:**

1. Does v0.1 require a minimum amount of maker support left at release, such as 12 or 24 months? Applied today, a 12-month rule removes Pixel 6a, Pixel 7, moto g84 and Nothing Phone (2); a later release date removes more.
2. When a supported phone's patches end, does mOS drop it, or keep it with a clear warning?
3. If no low-end phone passes both tests, does mOS accept a mid-range used phone as "low-end", or accept weaker security?
4. Who tracks anti-rollback numbers for each maker update, and should the installer refuse to relock when they don't match?
5. How do we help buyers avoid carrier-locked phones and faulty batteries before they start?
6. Is the yellow warning at every start acceptable, and how do we explain it?
