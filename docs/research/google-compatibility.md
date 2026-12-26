# What works and breaks without Google Play Services

Research for [ticket #5](https://github.com/hbfelizzola/mOS/issues/5). Sources were checked on 2026-12-26. Nothing was tested on a phone.

This page compares three options for v0.1: no Google at all, microG, and sandboxed Google Play. It doesn't pick one; that belongs to [ticket #12](https://github.com/hbfelizzola/mOS/issues/12). The licensing section reports what the terms say and **is not legal advice**.

Statements marked *Inference* are conclusions drawn from the linked sources. The sources don't say them directly.

## Short answer

- **No option makes mOS a Google-certified phone.** On Android 13 and later, the "device" verdict from Play Integrity requires a locked bootloader and a certified manufacturer image ([Google](https://developer.android.com/google/play/integrity/verdicts)). Apps that insist on that verdict fail with all three options, and so does Google Wallet tap-to-pay.
- **The options differ on everything else.** With no Google, many apps lose background notifications, embedded maps and Google sign-in. microG restores much of that. Sandboxed Google Play restores nearly all of it.
- **Many banking apps don't need the strict verdict.** It depends on the bank, so the only reliable check is to test the user's actual apps.
- **microG can be shipped preinstalled under its own licence. Google's apps can't be shipped without a licence from Google.** GrapheneOS ships only its compatibility layer, and the user chooses to install Google Play.
- **Sandboxed Google Play is not a standalone app.** It needs a large, frequently updated set of changes inside the operating system. microG needs a much smaller change.
- **microG on LineageOS has a catch.** LineageOS allows the signature spoofing microG needs only on debuggable builds. A production-style build needs a different patch.
- **Google's developer verification rules don't apply to mOS.** They cover certified devices only. They could still shrink the supply of apps that mOS users rely on.

## Comparison

Each cell is explained and sourced in the sections below. The microG entries lean on its status page, which may lag behind recent releases.

| | No Google | microG | Sandboxed Google Play |
|---|---|---|---|
| **What it is** | Plain Android with no Google code or substitute | Open-source reimplementation of Play services | Google's own apps, run as ordinary apps without special privileges |
| **Banking apps** | Only those that need neither Play services nor Play Integrity | More work; apps needing the "device" or "strong" verdict fail | Widest coverage of the three; apps needing "device" or "strong" still fail |
| **Push notifications** | Only from apps with their own connection | Yes, through Google's servers | Yes, through Google's servers |
| **Maps inside other apps** | Break if the app uses Google's Maps SDK | Mostly work | Work |
| **Tap-to-pay with Google Wallet** | No | No | No |
| **Sign in with Google** | Not through Play services; a browser login may work | Partial | Works |
| **In-app purchases** | No Google billing | Partial, needs a Google account | Works, needs a Google account |
| **Best Play Integrity result** | None: the check returns an error | "Basic", after several manual steps | "Basic" |
| **Security cost** | Lowest: nothing added | Signature spoofing, plus a privileged or widely permitted component | No privileged Google code, but a large OS patch set to maintain |
| **Privacy cost** | Lowest | Some contact with Google; less without an account | Google's own code runs, limited by app permissions |
| **Download size** | 0 | About 113 MB | About 300 MB |
| **What the base must provide** | Nothing | Restricted signature spoofing | GrapheneOS's compatibility layer |
| **Preinstall it?** | Nothing to license | Its licence allows it | Layer: yes. Google's apps: not without a Google licence |

A fourth route exists: the user flashes a Google apps package, as LineageOS documents. It is covered [below](#the-route-not-in-the-ticket-flashing-google-apps).

## Which everyday things break

### Banking apps

Banking apps can fail for several separate reasons:

- **They need Play services.** GrapheneOS says most have extensive dependencies on it, and that installing sandboxed Google Play is enough for many of them ([GrapheneOS](https://grapheneos.org/usage#banking-apps)).
- **They check Play Integrity.** See [the next section](#how-play-integrity-treats-each-option).
- **They run other checks.** CalyxOS lists root detection, build type, licence checks, install source, and which other apps are installed ([CalyxOS](https://calyxos.org/docs/guide/app-compatibility/)).

CalyxOS, which uses microG, says many of its users have no trouble because their banks don't use Play Integrity ([CalyxOS](https://calyxos.org/docs/guide/app-compatibility/)).

A crowd-sourced list for GrapheneOS had about 945 banking app entries on the day it was checked. Of those, 62 were struck through as generally incompatible ([PrivSec.dev](https://privsec.dev/posts/android/banking-applications-compatibility-with-grapheneos/)). That is not a success rate: people choose what to report, GrapheneOS doesn't vouch for the list, and it applies only to GrapheneOS on Pixel phones.

For microG, CalyxOS points to [Plexus](https://plexus.techlore.tech/), another crowd-sourced list.

### Push notifications

- **No Google.** Google's push service, Firebase Cloud Messaging, requires a device with the Play Store app ([Firebase](https://firebase.google.com/docs/cloud-messaging/android/get-started)). Apps that rely on it often get no background notifications. Apps can keep their own connection open instead; Signal and FairEmail do ([GrapheneOS](https://grapheneos.org/faq#notifications)). [UnifiedPush](https://unifiedpush.org/) is an open alternative, but each app has to support it.
- **microG.** Its status page lists cloud messaging as fully implemented ([microG](https://github.com/microg/GmsCore/wiki/Implementation-status)). No Google account is needed ([microG](https://github.com/microg/GmsCore/wiki/Helpful-Information)). Device registration and cloud messaging must be switched on ([LineageOS](https://wiki.lineageos.org/microg/)).
- **Sandboxed Google Play.** Works. The user should exempt Play services from battery optimisation ([GrapheneOS](https://grapheneos.org/usage#sandboxed-google-play-installation)).

### Maps and location

- **No Google.** Google's Maps SDK for Android needs Play services on the device ([Google](https://developers.google.com/maps/documentation/android-sdk/config)). Apps that embed Google maps are therefore likely to show no map or refuse to run.
- **microG.** The current Maps API is listed as mostly working with minor glitches. Geofencing is listed as missing ([microG](https://github.com/microg/GmsCore/wiki/Implementation-status)). It can also find the phone's position from Wi-Fi and mobile networks using non-Google services ([LineageOS](https://wiki.lineageos.org/microg/)).
- **Sandboxed Google Play.** Works. Location requests go to GrapheneOS's own location service by default, not to Google ([GrapheneOS](https://grapheneos.org/usage#sandboxed-google-play)).

### Payments

Google Wallet doesn't run on phones that are rooted, use a custom ROM or have an unlocked bootloader ([Google](https://support.google.com/wallet/answer/12200245?hl=en)). This rules out Google's tap-to-pay with all three options.

Some banks and wallets have their own tap-to-pay. The PrivSec.dev list marks several as working on GrapheneOS, including Curve and Klarna ([PrivSec.dev](https://privsec.dev/posts/android/banking-applications-compatibility-with-grapheneos/)). Whether they work with microG is unconfirmed.

For in-app purchases, microG added more billing support during 2026, and reports billing as unavailable if no Google account is added ([microG 0.3.19](https://github.com/microg/GmsCore/releases/tag/v0.3.19.252432)). Sandboxed Google Play supports in-app purchases with an account ([GrapheneOS](https://grapheneos.org/usage#sandboxed-google-play)).

### Sign-in

- **microG.** Account sign-in is listed as partial. For Firebase, email, phone, anonymous and custom-token logins are supported, but Google sign-in is not ([microG](https://github.com/microg/GmsCore/wiki/Implementation-status)). Passkeys work through Android's Credential Manager since 0.3.14, without syncing to Google ([microG](https://github.com/microg/GmsCore/releases/tag/v0.3.14.250932)).
- **Sandboxed Google Play.** Works. An account is optional except for features that need one, such as the Play Store ([GrapheneOS](https://grapheneos.org/usage#sandboxed-google-play-installation)).

### Getting apps

- **No Google and microG.** There is no official Play Store. [F-Droid](https://f-droid.org/) covers open-source apps. Aurora Store can fetch free Play apps, but it relies on a reverse-engineered interface, can't download paid apps, and warns that its anonymous login service has outages ([Aurora Store](https://gitlab.com/AuroraOSS/AuroraStore/-/blob/master/README.md)).
- **Sandboxed Google Play.** The real Play Store works, including automatic updates ([GrapheneOS](https://grapheneos.org/usage#sandboxed-google-play)). An app's developer can still hide it from devices that fail Play Integrity ([LineageOS](https://lineageos.org/PlayIntegrity/)).

### WhatsApp

WhatsApp has a help page saying it doesn't support custom ROMs ([WhatsApp](https://faq.whatsapp.com/649203676836357/)). The wording comes from a search result, because the page body didn't load when fetched. Whether WhatsApp works in practice with each option is unconfirmed.

### Safety features a non-technical owner may assume are there

- **Emergency location.** Google's Emergency Location Service sends the caller's position to emergency services in supported countries ([Google](https://support.google.com/android/answer/9319337?hl=en)). /e/OS says its microG does this by SMS ([/e/OS](https://doc.e.foundation/os/apps/microg)). Without Google or microG, expect to need a replacement; the mobile network may still supply a location. Whether it works under sandboxed Google Play is unconfirmed.
- **Malware scanning.** Google Play Protect checks apps on installation and scans the device periodically ([Google](https://support.google.com/googleplay/answer/2812853?hl=en)). It is part of Google Play, so the first two options don't have it.
- **Theft lock.** GrapheneOS has no Factory Reset Protection, because the standard version needs an online account ([GrapheneOS](https://grapheneos.org/faq)).

## How Play Integrity treats each option

Play Integrity is the Google service apps use to ask whether a phone can be trusted. The app's developer decides what to do with the answer.

| Verdict | What Google requires on Android 13 and later | Can mOS get it? |
|---|---|---|
| Basic | Hardware attestation that traces back to Google. The bootloader may be unlocked and the device uncertified | Possibly |
| Device | Locked bootloader and a certified manufacturer image | No |
| Strong | Everything in "device", plus security updates from the last year | No |

Source: [Google's verdict documentation](https://developer.android.com/google/play/integrity/verdicts).

Two details matter for mOS:

- **"Basic" is optional and conditional.** On Android 13 and later, Google returns it only if the app itself was installed or updated by Google Play ([Google](https://developer.android.com/google/play/integrity/verdicts)). Developers must also opt in to receive it.
- **Locking the bootloader with mOS's own key isn't enough.** CalyxOS runs with a locked bootloader and still can't pass "device" ([CalyxOS](https://calyxos.org/docs/guide/app-compatibility/)).

How each option fares:

- **No Google.** The library reports that no official Play Store app was found, so the app gets an error rather than a verdict ([Google](https://developer.android.com/google/play/integrity/error-codes)).
- **microG.** /e/OS and CalyxOS both report "basic" as the ceiling ([/e/OS](https://doc.e.foundation/os/apps/microg), [CalyxOS](https://calyxos.org/docs/guide/app-compatibility/)). On CalyxOS this takes a Google account, two settings changes, reinstalling the app through Aurora Store with the same account, and a reboot. It also downloads a proprietary Google program. That is a lot to ask of a non-technical owner.
- **Sandboxed Google Play.** GrapheneOS says it passes the basic check but fails certification, and it won't try to fake the result ([GrapheneOS](https://grapheneos.org/usage#banking-apps)). That page still describes the older SafetyNet checks, so the equivalent Play Integrity result is an *inference*. It lists apps that block it for this reason, including McDonald's in some countries, Authy, Strava, Singpass and Brazil's gov.br ([GrapheneOS](https://grapheneos.org/articles/attestation-compatibility-guide)).

**Faking a pass.** Tools for this exist, but LineageOS forbids altering Play Integrity responses on its devices ([LineageOS charter](https://github.com/LineageOS/charter/blob/main/device-support-requirements.md#play-integrity)) and warns that bypasses could lead Google to block custom systems altogether ([LineageOS](https://lineageos.org/PlayIntegrity/)).

**The legitimate alternative.** Android has its own hardware attestation, which lets an app's developer approve a specific alternative system by its signing key ([GrapheneOS](https://grapheneos.org/articles/attestation-compatibility-guide)). It requires a locked bootloader with mOS's key, and each app's developer has to add mOS. *Inference:* a new one-person project is unlikely to be added by many.

## What each option costs

### Security

**No Google** adds no code and no privileges. The trade-off is losing Play Protect.

**microG**

- It has to impersonate Google Play services, which requires the system to allow "signature spoofing". Early patches let any app do this. CalyxOS and LineageOS limit it to microG alone ([CalyxOS](https://calyxos.org/docs/guide/microg/), [LineageOS source](https://github.com/LineageOS/android_frameworks_base/blob/lineage-24.0/core/java/com/android/internal/content/MicrogUtils.java)).
- **On LineageOS, that code works only on debuggable builds** ([same file](https://github.com/LineageOS/android_frameworks_base/blob/lineage-24.0/core/java/com/android/internal/content/MicrogUtils.java)). CalyxOS ships production-style "user" builds with microG, and says most custom ROMs use "userdebug" builds, which some banking apps detect ([CalyxOS](https://calyxos.org/docs/guide/app-compatibility/)). So microG on a production build is possible, but needs its own patch.
- It needs prompt updates:
  - Version 0.3.19, released on 2026-12-21, fixes critical and high severity vulnerabilities found in a review by Quarkslab ([microG](https://github.com/microg/GmsCore/releases/tag/v0.3.19.252432)).
  - Version 0.3.17, released in September, fixed a flaw that let a network attacker with a suitable certificate read or inject push messages ([advisory](https://github.com/microg/GmsCore/security/advisories/GHSA-x2rq-7fvw-448r)).
  - microG said it knew of no attacks using these flaws.

**Sandboxed Google Play**

- Google's apps get no special privileges and follow the same permission rules as any other app ([GrapheneOS](https://grapheneos.org/usage#sandboxed-google-play)).
- The cost is upkeep. The layer spans [the core framework](https://github.com/GrapheneOS/platform_frameworks_base/tree/17-qpr2/core/java/com/android/internal/gmscompat) and [a separate app](https://github.com/GrapheneOS/platform_packages_apps_GmsCompat), which had at least 100 commits in 2026. GrapheneOS describes it as actively developed and extended case by case.
- *Inference:* falling behind would break apps when Google updates Play services, and fixing that would fall to the maintainer.

### Privacy

- **No Google.** No Play services traffic. Other parts of Android may still contact Google, for example for connectivity checks; that depends on the base.
- **microG.** With push enabled, it registers the device daily and keeps a connection open to Google. It strips or randomises hardware identifiers ([microG](https://github.com/microg/GmsCore/wiki/Google-Network-Connections)). Without an account, Google still receives the IP address and device model at registration ([CalyxOS](https://calyxos.org/docs/guide/microg/)).
- **Sandboxed Google Play.** Google's own closed-source code runs on the phone. It sees only what app permissions allow, and only within the profile where it is installed ([GrapheneOS](https://grapheneos.org/usage#sandboxed-google-play)).

With either of the last two, push messages pass through Google. Some apps put message content in them ([CalyxOS](https://calyxos.org/docs/guide/microg/)).

### Footprint

| | Size | Basis |
|---|---|---|
| microG | About 113 MB | Services (108.6 MB) plus Companion (4.2 MB), [version 0.3.19](https://github.com/microg/GmsCore/releases/tag/v0.3.19.252432) |
| Sandboxed Google Play | About 300 MB | Play services (about 224 MB) plus Play Store (about 74 MB), for one language and one screen density |
| Flashed Google apps package | 544 MB | [MindTheGapps for Android 17, arm64](https://github.com/MindTheGapps/17.0.0-arm64/releases) |

The sandboxed figure was added up from file sizes in [GrapheneOS's app repository metadata](https://apps.grapheneos.org/metadata.1.0.sjson). These are package sizes, with 1 MB counted as 1,000,000 bytes; installed size will be larger.

No first-party figures for memory or battery use were found. CalyxOS says microG reduces both, without numbers. For low-end phones this needs measuring.

## Which bases each option works with

| Base | No Google | microG | Sandboxed Google Play |
|---|---|---|---|
| Plain Android (AOSP) | Yes | Needs a signature spoofing patch | Needs the whole layer ported |
| LineageOS | Yes, the default | Supported on debuggable builds; not preinstalled | Not included; needs porting |
| CalyxOS, /e/OS, iodéOS | microG can be switched off on CalyxOS; others not checked | Preinstalled | Not checked |
| GrapheneOS | Yes, the default | Not offered | Built in |

Sources: [microG's list of systems](https://github.com/microg/GmsCore/wiki/Signature-Spoofing), [LineageOS](https://wiki.lineageos.org/microg/), [CalyxOS](https://calyxos.org/docs/guide/microg/), [GrapheneOS](https://grapheneos.org/faq#google-services).

- **GrapheneOS as a base** brings sandboxed Google Play with it, but it officially supports only Pixel phones and tablets, from the Pixel 6 on (the Pixel 6 and 6 Pro are already in extended support past end of life). It rejects broad device support on security grounds ([GrapheneOS](https://grapheneos.org/faq#supported-devices)).
- **Porting the layer is possible.** VoltageOS carries it in its Android 17 [framework code](https://github.com/VoltageOS/frameworks_base_new/tree/17/core/java/com/android/internal/gmscompat). How well that port works was not assessed.
- **LineageOS improved microG support recently.** Changes in [August](https://github.com/LineageOS/android_frameworks_base/commit/03da1783cb) and [November 2026](https://github.com/LineageOS/android_frameworks_base/commit/1f46fb30f5) let its location and passkey features work when it is installed as an ordinary app.
- **The phone matters too.** *Inference:* because "basic" now relies on hardware attestation, a phone with missing, broken or revoked attestation keys may not get even that. GrapheneOS notes that some low-quality devices shipped broken attestation ([GrapheneOS](https://grapheneos.org/articles/attestation-compatibility-guide)).

## Can it be shipped preinstalled?

Not legal advice.

### No Google

There is nothing from Google to license.

### microG

- It is under the Apache 2.0 licence, which permits redistribution with conditions such as keeping notices ([microG](https://github.com/microg/GmsCore/blob/master/README.md)).
- CalyxOS, /e/OS, iodéOS and LineageOS for microG already preinstall it ([microG](https://github.com/microg/GmsCore/wiki/Signature-Spoofing)).
- The DroidGuard program used for Play Integrity is proprietary. microG downloads it from Google when that feature is on ([CalyxOS](https://calyxos.org/docs/guide/app-compatibility/)), so mOS wouldn't be shipping it.
- **Unsettled:** Google's API terms say its APIs may be accessed only in the documented way ([Google](https://developers.google.com/terms)). Whether those terms reach microG or a system that ships it was not established.

### Google's own apps, sandboxed or not

- Google says its mobile services aren't part of open-source Android and are available only under a licence ([Google](https://www.android.com/intl/en_us/gms/)).
- Only Play Protect certified devices are eligible to include Google's apps. Google calls copies on other devices unlicensed ([Google](https://support.google.com/googleplay/answer/7165974?hl=en)).
- The Google Play terms cover Play services too. They bar redistribution and limit use to personal, non-commercial purposes ([Google Play terms](https://play.google.com/intl/en-us_us/about/play-terms/)).
- In 2009, after contacting the developer of a custom Android build, Google said unauthorised distribution of its apps harms it, even when well meant ([Google](https://android-developers.googleblog.com/2009/09/note-on-google-apps-for-android.html)).
- LineageOS says licensing prevents it from preinstalling them ([LineageOS](https://wiki.lineageos.org/gapps/)).

### The sandboxing layer alone

- The separate app is under the MIT licence ([GrapheneOS](https://github.com/GrapheneOS/platform_packages_apps_GmsCompat/blob/HEAD/LICENSE)). GrapheneOS says its changes to upstream projects keep the upstream licences ([GrapheneOS](https://grapheneos.org/faq#copyright-and-licensing)).
- GrapheneOS never bundles Google's apps. Its app store offers a mirror of them that the user can choose to install ([GrapheneOS](https://grapheneos.org/features)).
- **Unsettled:** no statement was found on what permission, if any, that mirror relies on. mOS shouldn't assume it could host a similar one.

## Developer verification for sideloaded apps

Google now requires apps to be registered to a verified developer before they install on certified Android devices.

**Where it stands**

- From 2026-09-30 it covers seven participating stores, including Google Play and Samsung's, in Brazil, Indonesia, Singapore and Thailand ([Google](https://support.google.com/android/answer/17065026?hl=en)). Direct sideloading was left out of that phase ([Google](https://developer.android.com/developer-verification/guides/faq)).
- Google plans to expand it worldwide, to all apps on certified devices, in 2027 ([Google](https://developer.android.com/developer-verification/guides)). Its pages give no exact date. Some news sites say January, which was not confirmed.
- Users can opt out through a one-time process that includes a 24-hour wait. Installing from a computer with ADB is exempt ([Google](https://developer.android.com/developer-verification/guides/faq)).

**What it means for mOS**

- **It doesn't apply directly.** Google says open-source Android and non-certified devices are exempt ([Google](https://support.google.com/android/answer/17065026?hl=en)). LineageOS says it is unaffected ([LineageOS](https://lineageos.org/Developer-Verification/)).
- **Android's code is neutral by default.** The system has a slot for a verification app, and it is empty in the open-source release of [Android 17](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android17-release/core/res/res/values/config.xml). Certified phones fill it with a separate Google app, `com.google.android.verifier`.
- **microG and sandboxed Google Play shouldn't change this.** *Inference:* enforcement needs the system to name a verifier, and neither option does so. LineageOS notes that Google could move the check into Play services, and says it would disable it.
- **The indirect risk is app supply.** F-Droid said in 2025 that the rules would end the project as it exists, because it can neither make developers register nor register for them ([F-Droid](https://f-droid.org/en/2025/09/29/google-developer-registration-decree.html)). Google has since added the opt-out and a [route for open-source repositories](https://developer.android.com/developer-verification/guides/open-source-app-registration). The effect on F-Droid's catalogue isn't known yet.
- **It would apply to any mOS app for ordinary phones.** For example, an installer or companion app that runs on the owner's existing phone would be covered.

## The route not in the ticket: flashing Google apps

LineageOS users can add a Google apps package from recovery, straight after installing the system and before first boot. Doing it later requires a factory reset ([LineageOS](https://wiki.lineageos.org/gapps/)).

It keeps the distribution from shipping Google's apps, but it gives them the privileged access that sandboxing avoids, and it doesn't bring certification. The extra step is also hard for a non-technical owner.

## Open questions

### For the spec

1. Which specific apps must work for the primary user, by bank and country? Without that list, no option can be judged on banking.
2. Must v0.1 be a production ("user") build? If so, microG on a LineageOS base needs a custom patch.
3. How quickly can mOS ship a microG security fix? Can microG update separately from the system?
4. Is a Google account acceptable? "Basic" integrity and purchases need one with microG.
5. If mOS uses sandboxed Google Play, where would users get Google's apps?
6. Does v0.1 promise that emergency calls send the phone's location?
7. How will mOS tell people, before they install, that Google Wallet and some banking apps will stop working?

### Unconfirmed

- Whether any particular bank, WhatsApp or other app works with each option on the phones mOS might support.
- Whether emergency location works under sandboxed Google Play.
- Memory and battery use of microG and sandboxed Google Play on low-end phones.
- How microG reaches "basic" on Android 13 and later. Google says the verdict needs hardware attestation, but microG [blocks that by default](https://github.com/microg/GmsCore/blob/master/play-services-base/core/src/main/kotlin/org/microg/gms/settings/SettingsProvider.kt).
- How well VoltageOS's port of the sandboxing layer works.
- What the Quarkslab review found in detail. The report itself wasn't located.
- When in 2027 developer verification expands worldwide.
- How Google's API terms apply to microG, and what GrapheneOS's Google Play mirror relies on. Both need a lawyer if they affect the decision.
