---
name: duecare-journey-android
description: Offline-first Kotlin/Jetpack Compose Android companion running Gemma 4 E2B on-device via LiteRT with SQLCipher-encrypted Room journal, corridor RAG harness, PDF complaint-packet export, and 70% Default Usable Confidence analog calibration.
---

# duecare-journey-android

Use this skill when building, verifying, or extending the `duecare-journey-android` Kotlin/Compose Android app (`app/src/main/java/com/duecare/journey/`, `assets/duecare_harness_manifest.json`, `.github/workflows/build-apk.yml`).

## Quickstart (Gradle & APK Manifest Verification)

```bash
./gradlew :app:testDebugUnitTest --no-daemon --stacktrace
./gradlew :app:assembleDebug --no-daemon --stacktrace
adb install app/build/outputs/apk/debug/app-debug.apk
```

Every debug APK embeds `assets/duecare_harness_manifest.json` (`duecare.android.harness_manifest.v1`) verified in CI (`no_telemetry = true`, `4` prompt GREP rules, `4` RAG docs, `2` lookup functions, `16` report risk rules, `11` ILO indicators, `20` corridor profiles).

## Continuous 0-100% Analog Confidence Calibration (70% Default Usable Confidence)

- All sensitive worker journal entries stay local in an Android Keystore-backed SQLCipher Room database (`no_telemetry = true`).
- When scoring stage-tagged journal incidents against the `16` deterministic risk rules, `11` ILO forced-labor indicators, and `20` corridor profiles, express evidentiary completeness and statutory match strength on a continuous `0-100%` (`0-100`) Analog Confidence scale centered on **`70%` (`70/100`) Default Usable Confidence** (`default_usable_confidence_0_100 = 70`), keeping sub-`70%` or partial receipts/notes visible in the exported PDF packet with explicit follow-up prompts for trusted human caseworkers.

## Multi-Silo Analog 0-100 Org Brain Pipeline & Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator): MIT pure-stdlib Multi-Silo Org Brain workspace generator (`v0.8.0`), `0-100` analog contention engine, SCD2 bi-temporal deltas, and STDIO/HTTP MCP server.
- [duecare-ai.com](https://github.com/Amarel-Taylor-Scott/duecare-ai.com): Companion zero-PII public coordination hub for signed knowledge-pack metadata and public-source corridor updates.
- [GitHub Portfolio Org Brain Playground](https://amarel-taylor-scott.github.io/playgrounds/github-portfolio-org-brain/): Interactive browser playground for `0-100` analog confidence and contention exploration.
- [GitHub Multi-Silo Org Brain Example](https://teleionlabs.com/examples/github-org-brain): Reference architecture fusing domain knowledge packs with CodeGraph and DocGraph silos.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader): Live `0-100%` analog confidence and epistemic contention grader (`70%` Default Usable Confidence).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents. [One price.](https://teleionlabs.com/pricing) $49 a month. Customer support. 30-day refund, no questions asked. That's it.
