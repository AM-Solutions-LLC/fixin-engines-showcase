<p align="center">
  <img src=".github/assets/banner.svg" width="100%" alt="The fixin engines. On-device vision models, shipped between app releases. Ruby, Sapphire, Emerald, Amethyst. Amethyst 6.0 shipping.">
</p>

<p align="center">
  <img alt="Runs on the device" src="https://img.shields.io/badge/runs-on%20device-3E48DA?style=flat-square">
  <img alt="Core ML and TensorFlow Lite" src="https://img.shields.io/badge/runtimes-Core%20ML%20%C2%B7%20TensorFlow%20Lite-3E48DA?style=flat-square">
  <a href="https://github.com/MatthewMcLellan/fixin-model-updates#verify-a-catalog-yourself"><img alt="Catalogs signed with Ed25519" src="https://img.shields.io/badge/catalog-signed%20with%20Ed25519-3E48DA?style=flat-square"></a>
  <img alt="Every file SHA-256 verified" src="https://img.shields.io/badge/files-SHA--256%20verified-3E48DA?style=flat-square">
  <img alt="Ships inside fixin Mobile and fixin Core" src="https://img.shields.io/badge/ships%20in-fixin%20Mobile%20%C2%B7%20fixin%20Core-24292F?style=flat-square">
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/fixin/id6755448308"><b>fixin for iPhone</b></a>
  &nbsp;·&nbsp;
  <a href="https://play.google.com/store/apps/details?id=com.fixin.android"><b>fixin for Android</b></a>
  &nbsp;·&nbsp;
  <a href="https://apps.microsoft.com/detail/9P90SG7DLFPH"><b>fixin Core for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://amsolutions-sea.com/fixin"><b>amsolutions-sea.com/fixin</b></a>
</p>

When you photograph something broken in fixin, a **diagnosis engine** looks at the photo on your phone, tablet or PC and tells you what it is: car, home or boat, then the category, and on paid plans a specific guess, along with how sure it is. Each engine is named for a gem and a version. The gem marks the generation and the number is the release. You choose between the engines your plan includes, and new engines can reach the app between store releases, checked on the device before they install.

> [!NOTE]
> This is a presentation repo. The engines, the apps that run them and the tools that build them are private. The public piece is [fixin-model-updates](https://github.com/MatthewMcLellan/fixin-model-updates), which holds the signed catalogs the apps read.

## What it does

- **Diagnoses on the device.** Engines run in Core ML on iPhone and iPad (and in the App Clip), and in TensorFlow Lite on Android and in fixin Core for Windows.
- **Answers in three levels.** The domain (car, home or boat), the category, and on paid plans a specific guess. Results say *Strong*, *Possible* or *Low match* instead of a raw percentage.
- **Lets you pick the engine.** Switch from Settings › Diagnosis Engine or from the engine button on the diagnosis screen. The newest release of each gem is listed, and earlier ones sit under *Other Models*.
- **Ships with free engines.** The free engines come inside every app. On Android a fresh install can diagnose before it has ever connected; on iPhone, each engine needs a connection the first time it's used.
- **Gets new engines between app releases.** The app checks in the background about every six hours, or when you tap *Check for Model Updates*. Downloads wait for Wi-Fi unless you turn on *Download over cellular*. On Android, a notification tells you when a new engine for your plan has arrived.
- **Keeps the lineup current.** Each engine pack names the oldest app version that can run it, and retired engines are withdrawn from devices.
- **Runs the same engines on Windows.** fixin Core uses the Android app's engine code unchanged and reads the same catalog.
- **Reads descriptions too.** On Android, a problem described in words is also matched on the device.

## The engines

<p align="center">
  <img src=".github/assets/engines.svg" width="100%" alt="fixin diagnosis engines, oldest to newest: Ruby 3.9, Sapphire 4.3 and 4.8, Emerald 5.0 and 5.3, and Amethyst 6.0, the engine shipping now.">
</p>

| Engine | Plans | What it is |
| --- | --- | --- |
| **Ruby 3.9** | Every plan | The first engine, kept for comparison. On iPhone it is still the original cascade of smaller classifiers. |
| **Sapphire 4.3** | Every plan | One MobileViTv2 network with many output heads. The default on Basic and for guests. |
| **Sapphire 4.8** | Premiere, The One | Better at telling similar problems apart. The default on paid plans. |
| **Emerald 5.3** | Premiere, The One | The newest Emerald, a newer generation to choose from that recognizes more kinds of problems. Earlier Emerald releases are under *Other Models*. |
| **Amethyst 6.0** | Premiere, The One | The sixth generation and the newest engine. A choice rather than a default, downloaded instead of built into the app. |

The defaults stay put: Sapphire 4.8 on paid plans, Sapphire 4.3 on Basic and for guests. Emerald and Amethyst are there to choose. Newer doesn't always mean better, either: every engine is scored on a frozen test set before it ships.

## How it fits together

<p align="center">
  <img src=".github/assets/architecture.svg" width="100%" alt="Architecture diagram. Built offline: engines are trained in PyTorch on NVIDIA GPUs with one temperature per head, converted to Core ML and TensorFlow Lite and checked against the original, then published: the pack is checked, the catalog is signed with Ed25519 and every file is named by its SHA-256. Delivery: the free engines are built into every app, and newer engines are listed in a signed catalog, one per runtime, that any of three sources can serve. On the device: the updater checks the signature, refuses a catalog older than the last one accepted and checks every file's SHA-256, installing all or nothing; the engine picker offers the free engines plus the ones the plan includes; the diagnosis runs in Core ML on iPhone and iPad or TensorFlow Lite on Android and Windows, and answers with a domain, a category and a specific guess. Updates arrive over Wi-Fi by default, about every six hours or when you ask.">
</p>

There is one catalog per runtime: Core ML for iPhone and iPad, TensorFlow Lite for Android and fixin Core. The engine picker shows the built-in engines and the downloaded ones in one list.

## How a new engine reaches a device

A new engine doesn't wait for an app release. It's listed in a signed catalog, and the app installs it only when four things hold:

| Step | What the app does | Why |
| --- | --- | --- |
| **Signed** | Reads a catalog only when its Ed25519 signature over the exact bytes matches the key built into the app | Any source can serve the catalog, and an edited one fails everywhere |
| **Never older** | Refuses a catalog signed earlier than the last one it accepted | A stale cached copy can't roll a device back to an older engine |
| **Every file checked** | Checks each downloaded file against the SHA-256 the catalog lists for it | A damaged or swapped file is caught before it's used |
| **All or nothing** | Stages the download and installs only when every file has passed | A dropped connection never leaves a half-installed engine |

The catalogs are public in [fixin-model-updates](https://github.com/MatthewMcLellan/fixin-model-updates), and anyone with OpenSSL 3 can check a signature: see [Verify a catalog yourself](https://github.com/MatthewMcLellan/fixin-model-updates#verify-a-catalog-yourself).

## Engineering highlights

- **Trust the signature, not the host.** One Ed25519 signature over the catalog's exact bytes covers every file, because the catalog lists each file's SHA-256. The app can take the catalog from any of three sources, and it skips one that is down or serves a file that fails its check.
- **No rollback through a stale mirror.** Each catalog records when it was signed, and the app refuses one older than the last it accepted. That matters because a CDN can cache an old copy for hours.
- **Raw bytes, so three languages agree.** A Python tool signs the catalog; Swift (CryptoKit) checks it on iPhone and Dart on Android. Signing the exact bytes, with no canonical-JSON step, leaves nothing for them to disagree about. The tests verify a catalog signed by the Python tool, and can also check the published catalogs live.
- **Content-addressed packs.** Every file is stored under its own SHA-256. Publishing the same files twice gives the same version, a file that's identical on both platforms is stored once, and a small retrain ships only the files that changed.
- **Checked before it's published.** The publishing tool runs the same checks the app runs before anything is uploaded, so a bad pack fails at publish time, not on someone's phone.
- **Installs that can't half-finish.** Downloads go to a staging area, and an atomically written ledger is the commit point: nothing replaces the live engine until every file has verified. About 105 unit tests on Android cover the signature check, the catalog, downloads, the install store and the built-in engines.
- **The same engines on Windows.** fixin Core's CI builds TensorFlow Lite's C library from TensorFlow 2.20.0 source, patches two MSVC incompatibilities, then calls `TfLiteVersion()` through the DLL, so a broken build fails CI rather than the app. An integration test runs the engines inside the real Windows app.
- **Engines are data.** Adding an engine line is one catalog entry plus its files. Nothing else in the app hardcodes model versions.

## Tech stack

| | |
| --- | --- |
| **iPhone and iPad** | Swift, Core ML, CryptoKit for the Ed25519 catalog check |
| **Android** | Dart and Flutter, TensorFlow Lite through `tflite_flutter` (LiteRT), `cryptography` for Ed25519, WorkManager for background checks, Riverpod |
| **Windows (fixin Core)** | Flutter with the same `tflite_flutter`, and TensorFlow Lite's C library built from TensorFlow 2.20.0 source with CMake and MSVC in CI |
| **Training** | PyTorch on NVIDIA GPUs, MobileViTv2, CLIP, coremltools, TFLite converter |
| **Publishing** | Python 3 with the `cryptography` package for Ed25519 signing, git, jsDelivr |
| **Checking a catalog yourself** | OpenSSL 3 (`openssl pkeyutl -verify`) |

## Selected code

A few short excerpts from the private source, trimmed in places. More in [samples/](samples/).

- Building TensorFlow Lite's C library for Windows from source in CI ([`windows-tflite-build.yml`](samples/windows-tflite-build.yml))

## More from fixin

| | |
| --- | --- |
| [fixin-showcase](https://github.com/AM-Solutions-LLC/fixin-showcase) | What fixin is and how it all fits together |
| [fixin-ios-showcase](https://github.com/AM-Solutions-LLC/fixin-ios-showcase) | fixin for iPhone and iPad |
| [fixin-android-showcase](https://github.com/AM-Solutions-LLC/fixin-android-showcase) | fixin for Android |
| [fixin-core-showcase](https://github.com/AM-Solutions-LLC/fixin-core-showcase) | fixin Core for Windows |
| [fixin-web-showcase](https://github.com/AM-Solutions-LLC/fixin-web-showcase) | fixin Web and the API the apps share |
| [fixin-admin-showcase](https://github.com/AM-Solutions-LLC/fixin-admin-showcase) | The internal tools behind fixin |
| [fixin-simulators-showcase](https://github.com/AM-Solutions-LLC/fixin-simulators-showcase) | A software car for testing fixin without leaving the desk |
| [fixin-model-updates](https://github.com/MatthewMcLellan/fixin-model-updates) | The signed engine catalogs the apps read (public) |

---

<sub>© 2026 AM Solutions, LLC, Seattle, WA. All rights reserved. The engines and fixin's source code are not public, and the text and images in this repository may not be reused without permission; see <a href="LICENSE">LICENSE</a>. Apple, iPhone, iPad, Core ML, Google, Android, TensorFlow, Microsoft, Windows, NVIDIA, PyTorch, GitHub and jsDelivr are trademarks of their owners and are named only to describe the technology involved.</sub>
