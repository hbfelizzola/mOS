# Building, signing and updating an Android distro alone

Research for [issue #6](https://github.com/hbfelizzola/mOS/issues/6). Checked on 2026-12-26. All prices were read that day and exclude VAT unless noted. This note gives facts and trade-offs; the choices belong to other tickets.

"Base" means the existing Android codebase mOS is built from. "OTA" means an over-the-air update. Items marked **estimate** are my arithmetic, not a source's figure. Items marked **unconfirmed** could not be checked.

## Short answer

- **It is feasible for one person if the base does the heavy work.** Building, signing and hosting are documented and cheap. The limit is steady attention: patches arrive most months, and kernel and firmware fixes depend on others.
- **Machine:** plan for 64-bit x86 Linux, 64 GB of RAM and 400 GB of free SSD space. AOSP no longer supports building on macOS. A Mac can edit code, control a rented machine and flash phones, but should not be counted on as the build machine.
- **Cost:** renting a 32 vCPU machine by the hour comes to roughly €7-20 per release month (**estimate**, 10 machine hours), plus about $40 if a cloud disk is kept all month. An always-on rented server is about €100-260 a month. A suitable local PC is about €2,200 or more plus storage.
- **Keys:** the maintainer's private keys decide what phones accept. If they are lost, installed phones cannot take further updates and must be reinstalled, which wipes them. Tested backups matter as much as secrecy.
- **Updates:** a static HTTPS file host is enough. A full update is about 1.4-1.8 GB per phone, so bandwidth pricing matters more than storage.
- **Patch work:** Google publishes bulletins monthly but full source only twice a year. The size of a month varies wildly: 0 fixes in July 2026, 212 in November 2026.

## Local versus rented builds

Assumptions for "per release month": 10 machine hours, covering download, a clean build for one or two phones, signing or transfer, and one rebuild. That is an **estimate**, to be replaced by a measured build.

| Option | Specification | Price on 2026-12-26 | Per release month | Main trade-offs |
|---|---|---|---|---|
| Existing Apple silicon Mac, Linux VM | Varies | No new spend | Electricity only | Not supported by AOSP. Needs 64 GB of RAM and 400 GB free. See [Can a Mac be used?](#can-a-mac-be-used) |
| Local Linux PC, example: [Framework Desktop, 64 GB](https://frame.work/products/desktop-diy-amd-aimax300/configuration/new) | Ryzen AI Max+ 395, 64 GB | €2,209 including VAT on an EU page (varies by region), plus SSD: €150 for 500 GB | Electricity only | Keeps source and keys at home. Upfront cost and upkeep. Memory cannot be upgraded. Stock status **unconfirmed** |
| Hourly cloud, [Hetzner CCX53](https://www.hetzner.com/cloud/general-purpose/) | 32 vCPU, 128 GB, 600 GB disk included | €0.7267/hour, capped at €453.49/month | about €7.30 | Cheap. Deleting it stops charges but means downloading source again. The page also carried an "unavailable" message, so stock is **unconfirmed** |
| Hourly cloud, [AWS m7a.8xlarge](https://aws.amazon.com/ec2/pricing/on-demand/) (N. Virginia) | 32 vCPU, 128 GB | $1.8547/hour, plus [gp3 disk](https://aws.amazon.com/ebs/pricing/) at $0.08/GB-month | about $19, plus $40 if a 500 GB disk is kept all month | Easy to start and stop with a kept disk. Outbound data costs extra |
| Hourly cloud, [Azure D32as v5](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dasv5-series) (East US) | 32 vCPU, 128 GB | [$1.376/hour, or $0.29 as spot](https://prices.azure.com/api/retail/prices?$filter=armRegionName%20eq%20%27eastus%27%20and%20armSkuName%20eq%20%27Standard_D32as_v5%27) | about $14, or $3 as spot, plus disk | Spot machines can be taken back mid-build |
| Always-on refurbished server, [Hetzner auction](https://www.hetzner.com/sb/) | Core i9-9900K (8 cores), 64 GB, 2x 1 TB SSD | €150.70/month, no setup fee | €150.70 | Source and cache stay in place. Older CPU. Cheaper listings from €84.70 have slow disks, less RAM or little SSD space |
| Always-on new server, [Hetzner AX line](https://www.hetzner.com/dedicated-rootserver/matrix-ax/) | AX42: 8 cores, 64 GB, 2x 512 GB. AX102: 16 cores, 128 GB, 2x 1.92 TB | €99/month + €49 setup. €259/month + €129 setup | €99 or €259 | Same as above, faster. One 512 GB disk alone is tight |
| [GitHub standard runner](https://docs.github.com/en/actions/reference/runners/github-hosted-runners) | 4 CPU, 16 GB, 14 GB disk | Free for public repositories | Not usable | Far below the disk and RAM needs |
| [GitHub larger runner](https://docs.github.com/en/actions/reference/runners/larger-runners) | 32 CPU, 128 GB, 1,200 GB disk | [$0.082/minute](https://docs.github.com/en/billing/reference/actions-runner-pricing) | about $49 | Needs a Team or Enterprise plan, and is not free for public repositories |

AWS figures come from the price feeds behind its own pages ([compute](https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ec2-ondemand-without-sec-sel/US%20East%20%28N.%20Virginia%29/Linux/index.json), [disk](https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/ec2/USD/current/ebs.json)), published 2026-12-24.

## Build requirements

| Source | Disk | RAM | System |
|---|---|---|---|
| [AOSP](https://source.android.com/docs/setup/start/requirements) | 400 GB (250 source + 150 build) | 64 GB minimum | 64-bit x86, Linux |
| [LineageOS 21 and later](https://wiki.lineageos.org/devices/bluejay/build/) | 400 GB, more with a cache or several phones | 64 GB | x86_64. Tested only on Ubuntu 20.04 |
| [GrapheneOS](https://grapheneos.org/build) | At least 136 GiB source (90 GiB lightweight) + 100 GiB build | 32 GiB or more | x86_64 Linux. Supports Debian 12, Ubuntu 24.04 and 24.10, Arch |

GrapheneOS supports building only for its own Pixel list and an emulator, so its lower figures do not carry over to every phone.

**Build times**

- AOSP quotes about 40 minutes on 72 cores and about 6 hours on 6 cores, both with 64 GB of RAM ([source](https://source.android.com/docs/setup/start/requirements)).
- From those two points, a 16-core machine (32 vCPU) would need about 2-3 hours and an 8-core machine about 4.5-6 hours. This is an **estimate** and assumes AOSP means physical cores.
- Eight official LineageOS builds on 2026-12-26 took between about 2.5 and 7.7 hours from start to finish ([build log](https://buildkite.com/lineageos/android/builds)). This may include waiting on shared machines.
- LineageOS says a compiler cache can cut a typical one-hour build to about 20 minutes, using 25-50 GB for one phone ([source](https://wiki.lineageos.org/devices/bluejay/build/)).
- GrapheneOS advises clearing old build output before a production build ([source](https://grapheneos.org/build)). Release builds should therefore be planned at full length.

**The browser engine is a separate build.** Chrome ships security refreshes weekly and a new major version every two weeks ([source](https://chromium.googlesource.com/chromium/src/+/main/docs/process/release_cycle.md)). Building it needs another 100 GB or more ([source](https://chromium.googlesource.com/chromium/src/+/main/docs/android_build_instructions.md)). Using a prebuilt WebView from the base avoids that build, but ties mOS to how quickly the base updates it.

### Can a Mac be used?

- **Directly: no.** AOSP dropped macOS as a build host in June 2021 ([source](https://source.android.com/docs/setup/start/requirements)). The LineageOS wiki still lists macOS, but says its steps are tested only on Ubuntu ([source](https://wiki.lineageos.org/devices/bluejay/build/)).
- **Linux VM with Intel translation: possible, unsupported.** Apple supports running Intel Linux programs inside an ARM Linux VM, and macOS 27 builds this in ([source](https://developer.apple.com/documentation/virtualization/running-intel-binaries-in-linux-vms)).
  - One developer measured 19-29 minutes for a single module and estimated 4-8 hours for a full build, calling it impractical ([source](https://personaldevblog.web.app/en/blog/running-aosp-builds-on-mac-with-apple-container-en/)).
  - Another had to disable the build sandbox to proceed ([source](https://shumxin.github.io/2024/04/05/build-aosp-in-mackbook-pro-m3-max/)).
  - These are personal blogs, not primary sources. No confirmed full build of a current release was found.
- **Native ARM Linux: emerging.** The Android 17 QPR2 branch now recognises ARM Linux hosts ([source](https://android.googlesource.com/platform/build/+/360f010cd9)) and includes ARM Linux compilers in its [manifest](https://android.googlesource.com/platform/manifest/+/refs/heads/android17-qpr2-release/default.xml). They are absent from the [first Android 17 release](https://android.googlesource.com/platform/manifest/+/refs/tags/android-17.0.0_r1/default.xml), which [LineageOS 24.0 uses](https://github.com/LineageOS/android/blob/lineage-24.0/default.xml). AOSP's requirements page still asks for x86. Whether a full phone build works this way is **unconfirmed**.
- **After macOS 27:** Apple says general Rosetta support ends with that version ([source](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment)). The future of Intel translation for Linux VMs is **unconfirmed** in Apple's documentation.

## Signing keys

### What the keys do

- **App keys.** An app or system component can be replaced only by one signed with the same key ([source](https://source.android.com/docs/core/ota/sign_builds)).
- **Update key.** The running system and recovery both reject packages not signed with a key they already hold. Sideloading does not bypass this ([source](https://source.android.com/docs/core/ota/sign_builds)).
- **Verified boot key.** On phones that support a custom key, a locked bootloader starts only systems signed by the built-in key or that custom one ([source](https://source.android.com/docs/security/features/verifiedboot/device-state)). The phone shows a warning at each start ([source](https://source.android.com/docs/security/features/verifiedboot/boot-flow)).

A default build uses public test keys, which anyone can sign with, so a release must be re-signed ([source](https://source.android.com/docs/core/ota/sign_builds)). There are many keys: the LineageOS manual process lists 11 general keys plus one for each of dozens of system modules. Its newer template generates them all, including a verified boot key, but **without passwords** ([source](https://wiki.lineageos.org/signing_builds)). GrapheneOS generates a set per phone model and recommends a passphrase ([source](https://grapheneos.org/build)).

### Where to keep them

| Approach | Benefit | Cost |
|---|---|---|
| Keys on the rented builder | Simplest, can be automated | Anyone who controls that machine can copy them |
| Rent the build, sign on a separate machine | Keys never reach the rented machine | Several GB to transfer. The signing tools come out of a Linux build, so signing on a Mac likely needs a Linux VM (**unconfirmed**) |
| Hardware security module (HSM) | Keys are very hard to copy | Extra tooling. Example: [Nitrokey HSM 2, €109](https://shop.nitrokey.com/shop/nkhs2-nitrokey-hsm-2-7) |

- Signing is already a separate step: the build produces a "target files" package, which is then re-signed ([source](https://source.android.com/docs/core/ota/sign_builds)). AOSP mentions air-gapped storage as one option. CalyxOS documented copying that package and the tools to another folder, and creating keys preferably offline ([source](https://calyxos.org/docs/development/build/sign/)).
- Signing at home does not make a compromised builder safe. It would sign whatever the builder produced. GrapheneOS describes how to rebuild and compare results apart from signatures ([source](https://grapheneos.org/build)).
- CalyxOS found no ready-made HSM solution, had to change several signing tools, and found that a small HSM could not hold all its keys. It keeps an encrypted key set outside, unlocked by a key inside the HSM ([source](https://calyxos.org/news/2026/02/10/calyxos-hsm-signing/)).

### If keys are lost or stolen

- **Lost:** new updates cannot be signed in a way existing phones accept. GrapheneOS states keys cannot be changed without flashing factory images again, which resets the phone ([source](https://grapheneos.org/build)). Setting a new verified boot key requires an unlocked bootloader, and every lock or unlock wipes user data ([source](https://source.android.com/docs/security/features/verifiedboot/device-state)).
- **Stolen:** the thief can sign builds or apps that phones trust. CalyxOS notes that a copied key file can be misused indefinitely, with no way to stop it ([source](https://calyxos.org/news/2026/02/10/calyxos-hsm-signing/)).
- **Planned change while the old keys still exist:** LineageOS documents migration builds and a script, but warns that those builds are insecure and should be installed as briefly as possible ([source](https://wiki.lineageos.org/signing_builds)). This does not solve a lost key, and is not a process for non-technical users.
- **Real example:** CalyxOS paused updates in August 2025 to replace its keys after a leadership change. It did not suspect a compromise ([source](https://calyxos.org/news/2025/08/01/a-letter-to-our-community/)). It expected four to six months and returned on 2026-07-01, about eleven months later. Users of older releases needed a clean install ([source](https://calyxos.org/news/2026/07/01/calyxos-official-release-is-back/)).
- **Backup pattern:** CalyxOS splits its backup key into five shares, any three of which restore it ([source](https://calyxos.org/news/2026/02/10/calyxos-hsm-signing/)). For a single maintainer, the open point is who could continue if they became unavailable.

## Over-the-air updates

### On the phone

- **A/B phones** write the update to an unused slot while the phone is in use, then restart into it. If the new system does not start, the phone returns to the old one ([source](https://source.android.com/docs/core/ota/ab)). For non-technical users this is a strong safety property.
- **Virtual A/B** does the same with temporary space instead of a full second copy. Google's Pixel example needs 2.1 GB of free user storage with compression and 3.8 GB without ([source](https://source.android.com/docs/core/ota/virtual_ab)). That matters on low-storage phones.
- **Streaming** installs while downloading and needs only about 100 KiB for metadata ([source](https://source.android.com/docs/core/ota/ab)). LineageOS's updater now streams by default ([source](https://lineageos.org/Changelog-32/)).
- Rollback protection can stop a phone from starting an older, vulnerable version ([source](https://source.android.com/docs/security/features/verifiedboot/verified-boot)). Where it is enforced, a bad release needs a newer fixed release, not a return to the old one.

A distro must supply its own updater app, since Google's client is part of Play services ([source](https://source.android.com/docs/core/ota/ab)). Both candidates can be pointed at another server:

- **LineageOS Updater** reads a JSON list with date, file name, checksum, size, link and version ([source](https://github.com/LineageOS/android_packages_apps_Updater/blob/lineage-23.2/README.md)). A static file can provide that.
- **GrapheneOS Updater** uses a static web server with small channel files such as beta and stable. Builds signed with other keys must change the server address, because leaving it unchanged overloads the project's servers ([source](https://grapheneos.org/build)).

### Hosting

Measured file sizes on 2026-12-26:

| File | Size |
|---|---|
| [LineageOS 24.0, Pixel 6a](https://download.lineageos.org/devices/bluejay/builds), full update | 1.44 GB |
| [GrapheneOS 2026121600](https://grapheneos.org/releases), Pixel 6a and 9a, full update | 1.81 and 1.76 GB |
| Same release, update from the previous one | 100 and 89 MB |
| Same release, update from two releases back | 195 and 173 MB |
| Same release, install package | 2.31 and 2.25 GB |

Difference-only updates are far smaller, but each works only from one exact earlier build, and the signed "target files" of that build must be kept ([source](https://source.android.com/docs/core/ota/tools)).

At 1.44 GB per full update, 100 phones download about 144 GB per release and 1,000 phones about 1.4 TB (**estimate**).

| Host | Terms on 2026-12-26 | 1,000 phones, one full update |
|---|---|---|
| [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) | Files under 2 GiB, no stated bandwidth limit | Free. The full updates above fit; the 2.25-2.31 GB install packages do not. Whether each updater works with its download links is **unconfirmed** |
| [Cloudflare R2](https://developers.cloudflare.com/r2/pricing/) | 10 GB free, then $0.015/GB-month, rising to $0.0185 from 2027-01-01 for new customers. No download fee | Free or cents |
| [Hetzner object storage](https://www.hetzner.com/storage/object-storage/) | €6.49/month with 1 TB storage and 1 TB traffic, then about €1/TB | about €7 |
| [AWS](https://aws.amazon.com/ec2/pricing/on-demand/) | 100 GB/month free, then [$0.09/GB](https://b0.p.awsstatic.com/pricing/2.0/meteredUnitMaps/datatransfer/USD/current/datatransfer.json) | about $121 |

The host does not need to be trusted with keys, because phones check signatures. It can still withhold updates or go offline, so the update address and hosting account also need protecting.

### Release testing

GrapheneOS recommends releasing first to an internal channel, then beta, then stable. It also recommends testing that the new release can itself update to a later one, before publishing ([source](https://grapheneos.org/build)). That needs at least one real phone per supported model.

## Monthly security work

### What Google publishes

- **Source code twice a year.** From 2026, Google publishes AOSP source in Q2 and Q4 ([source](https://source.android.com/docs/setup/start/requirements)). Android 17 QPR2 was published in early December 2026 ([source](https://developer.android.com/blog/posts/android-17-qpr-2-is-live-in-aosp)). CalyxOS noted in November that QPR1 source had not been officially published ([source](https://calyxos.org/news/2026/11/19/community-update/)).
- **Bulletins monthly**, normally on the first Monday. The [overview page](https://source.android.com/docs/security/bulletin/asb-overview) says platform fixes reach AOSP 24-48 hours after the *quarterly* bulletins (March, June, September, December). In practice, October and November 2026 also carried many fixes.

| 2026 bulletin | Distinct CVEs listed | AOSP links added |
|---|---:|---|
| [January](https://source.android.com/docs/security/bulletin/2026/2026-01-01) | 1 | Not listed |
| [February](https://source.android.com/docs/security/bulletin/2026/2026-02-01) | 0 | - |
| [March](https://source.android.com/docs/security/bulletin/2026/2026-03-01) | 107 | 2 days later |
| [April](https://source.android.com/docs/security/bulletin/2026/2026-04-01) | 2 | 2 days |
| [May](https://source.android.com/docs/security/bulletin/2026/2026-05-01) | 1 | 3 days |
| [June](https://source.android.com/docs/security/bulletin/2026/2026-06-01) | 114 | 2 days |
| [July](https://source.android.com/docs/security/bulletin/2026/2026-07-01) | 0 | - |
| [August](https://source.android.com/docs/security/bulletin/2026/2026-08-01) | 0 | - |
| [September](https://source.android.com/docs/security/bulletin/2026/2026-09-01) | 171 | 7 days |
| [October](https://source.android.com/docs/security/bulletin/2026/2026-10-01) | 25 | 3 days |
| [November](https://source.android.com/docs/security/bulletin/2026/2026-11-01) | 212 | 4 days |
| [December](https://source.android.com/docs/security/bulletin/2026/2026-12-01) | 21 | 2 days |

I counted CVE numbers on each page as it stood on 2026-12-26. Older bulletins keep changing: March, September and November were all revised in December.

- **The December 2026 bulletin** was published on 2026-12-07. Its two patch levels are 2026-12-01 (platform) and 2026-12-05 (adding Arm, Imagination and Qualcomm fixes). Claiming a level means including every fix listed for it and all earlier ones ([source](https://source.android.com/docs/security/bulletin/2026/2026-12-01)).
- **Platform fixes now cover Android 14 to 17** ([source](https://source.android.com/docs/security/bulletin/2026/2026-12-01)). LineageOS still backports to its Android 11-13 branches, but does not raise their patch level, because Google provides no verifiable list for them ([source](https://lineageos.org/Changelog-32/)).
- **A small project gets fixes later than partners.** Google tells partners at least a month before publication ([source](https://source.android.com/docs/security/bulletin/2026/2026-12-01)). GrapheneOS, which has early access, had fixes from the January to June 2027 bulletins in a mid-December 2026 preview release ([source](https://grapheneos.org/releases)). It may ship them early only without source ([source](https://discuss.grapheneos.org/d/27068-grapheneos-security-preview-releases)). An open-source solo project should expect to wait for publication.

### Who fixes what

| Layer | Comes from | What a solo maintainer can do |
|---|---|---|
| Android platform | AOSP, usually merged by the base | Take the base's merge, resolve conflicts with mOS changes |
| Linux kernel | Upstream, chip maker, device maintainer | Take updates if someone maintains that phone's kernel |
| Firmware, modem, closed drivers | Phone or chip maker only | Repackage new versions while the maker still ships them. Nothing afterwards |
| Browser engine | Chromium, weekly | Take the base's build, or build it separately |

LineageOS separates the Android patch level from the vendor patch level, and says it cannot update firmware on its own ([source](https://wiki.lineageos.org/faq)). A recent Android patch level on an old phone therefore does not mean the whole phone is patched.

### What the routine looks like

1. Watch for the bulletin, the base's merge, and vendor firmware and browser updates.
2. Update the source and resolve conflicts with mOS's own changes.
3. Do a clean release build for each phone.
4. Sign it, then create full and optional difference updates.
5. Install it as an update on a real phone. Test calls, data, Wi-Fi, camera, unlock and a further update.
6. Publish to testers, then everyone, with notes and matching source.
7. Archive the signed "target files" and check the key backup.

How other projects pace this:

- **LineageOS** publishes weekly builds. For the Pixel 6a, the 5 December build carried the November patch level and the 12 December build carried December's, five days after the bulletin ([source](https://download.lineageos.org/devices/bluejay/builds)).
- **GrapheneOS** made 58 regular releases in 2026 by my count of its [release page](https://grapheneos.org/releases). That is a team's pace, not a solo target.
- **CalyxOS**, a small team, shipped November's platform fixes to its fast channel on 6 November and stable on 9 November. A second release with kernel fixes followed on 10-12 November ([source](https://calyxos.org/news/2026/11/10/november-security-updates/)). It says extra manual steps are now needed because of Google's changes, such as requesting kernel sources ([source](https://calyxos.org/news/2026/07/01/calyxos-official-release-is-back/)).

No source gave hours per month for a single maintainer. My **estimate** is one to two days in a quiet month with an actively maintained base and few changes of its own. Large bulletins and the twice-yearly source releases will take longer. The fewer changes mOS makes to the base, the smaller this stays.

## Trade-offs for the other tickets

- **Base (#10):** following a base that already merges patches turns monthly work into merging and testing. Following AOSP directly makes mOS responsible for all of it.
- **Phones (#11):** each phone model adds a build, a key set, kernel and firmware tracking, and a test device. A/B support and a working custom boot key affect update safety directly. LineageOS warns that few phones allow relocking and that it can make a phone unusable ([source](https://wiki.lineageos.org/faq)).
- **Security promise (#13):** a promise of "days after the bulletin" depends on the base, on vendor firmware and on one person being available.
- **Updates (#15):** full updates are simple but large. Difference updates suit limited data plans, but add archives and tests.
- **Build and signing (#16):** rent-and-sign-at-home keeps keys off rented machines at the cost of a manual step. Automatic signing is faster but exposes the keys or needs an HSM.

## Open questions

**Unconfirmed facts**

1. Does a full Android 17 phone build work on an Apple silicon Mac, either through Intel translation or with the new ARM Linux tools, and how long does it take?
2. How long do clean and cached builds take on the rented machines above?
3. Do the LineageOS and GrapheneOS updaters work with GitHub Releases links, including streaming?
4. Can the signing step run in an ARM Linux VM on a Mac?
5. Are the listed Hetzner cloud machines and the Framework PC in stock?
6. How many hours a month does one maintainer really spend? Only a trial over one or two bulletins would show this.

**Questions for the spec**

1. If the maintainer is unavailable for a month or permanently, who can ship a fix, and who holds a key backup?
2. What should a phone tell its owner when updates stop, whether for a week or for good?
3. How quickly after a bulletin does mOS promise an update, and does the promise cover firmware and the browser engine?
4. When a phone's maker stops shipping firmware, does mOS end support for it?
5. Does mOS state the Android and vendor patch levels separately in plain language?
6. Is a key change that forces a full reinstall acceptable after v0.1? If not, key handling must be settled before the first public install.
