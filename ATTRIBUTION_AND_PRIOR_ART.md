# Attribution and Prior Art

`duecare-journey-android` is a clean-room MIT-licensed Kotlin and Jetpack Compose Android application built on open-source mobile, cryptographic, and on-device ML components:

1. **On-Device Language Model & Runtime**: Built for Google Gemma 4 E2B (`google/gemma-4-e2b-it`) executed locally via Google AI Edge LiteRT (`https://ai.google.dev/gemma/terms`); model weights are distributed separately under the Gemma Terms of Use and are not embedded in Git source history.
2. **Encrypted Local Storage**: Uses Android Jetpack Room with SQLCipher full-database encryption backed by hardware-isolated keys in Android Keystore.
3. **Android Modern App Architecture**: Kotlin, Jetpack Compose Material 3, Dagger Hilt dependency injection, and Android PdfDocument generation.
4. **Public Labor & Migration Standards**: Deterministic corridor profiles and risk indicators reference publicly published International Labour Organization (ILO) Indicators of Forced Labour and statutory labor-attaché / NGO complaint channels.

## Related Open-Core & Hosted Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator) (MIT): Multi-Silo Org Brain generator with continuous `0-100%` analog confidence calibration (`70%` Default Usable Confidence), SCD2 bi-temporal deltas, and MCP server.
- [duecare-ai.com](https://github.com/Amarel-Taylor-Scott/duecare-ai.com) (MIT): Companion zero-PII public coordination hub.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader) and [Vault Plans](https://teleionlabs.com/pricing): Continuous `0-100%` confidence/contention grading and Free Sandbox + Pro/Team/Agency Multi-Silo Org Brain vaults.
