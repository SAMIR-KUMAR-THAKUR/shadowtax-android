# ShadowTax — Native Android App (Kotlin + Jetpack Compose)

A native Android port of **ShadowTax — AI Cost & Dependency Intelligence**, built with **Kotlin**, **Jetpack Compose**, and **Material 3**.

## Screens & Features
- **Overview**: Hero thesis, interactive Core Doctrine quote carousel, The Blind Spot comparison, FinOps 2024→2026 growth bars, 5-stage pipeline, and Contact dialog.
- **Tokens**: Live simulated spend/latency KPIs, 60-second burn sparkline, 22-model pricing matrix (OpenAI, Anthropic, Google, Hugging Face, Voice & Audio) with provider filter chips, and interactive Model Swap Simulator with stacked bar chart (USD & INR at editable FX rate).
- **Blast Radius**: 7-layer concentric shockwave radar, scenario switcher (Model Deprecation, 2× Rate Hike, Prompt Bloat), and downstream cascade tree.
- **Dev Lab**: Sample selector (`support_triage.py`, `doc_summarizer.js`, `retry_worker.py`), Unified vs Before/After diff viewer, copy & Android ShareSheet `.patch` export, 3-gate verification drawer, Live Prompt Waste Compressor, CI/CD GitHub Action YAML, and live PII/key masking.
- **Scan**: Android Photo Picker integration for real invoice/code screenshots plus 3 built-in samples with animated laser sweep and findings report.
- **Pricing & Billing**: Monthly / Annual (−20%) toggle, Solo Free / Startup Pro / Enterprise cards, and GST (18%) billing preview.
- **AI Copilot & Voice Agent**: Floating button opens a bottom sheet with Chat & Voice tabs, model selector (Hugging Face open-weight, Frontier, Realtime Voice), session token/INR meter, one-tap voice commands, and native Android Text-to-Speech (`TextToSpeech`).
- **Engine Connector**: Top-bar connector dialog to save a FastAPI backend URL/WSS endpoint locally.

## How to Open & Build in Android Studio
1. Unzip `ShadowTax-Android-App.zip`.
2. Open the `ShadowTaxAndroid/` folder in **Android Studio** (Ladybug or newer recommended).
3. Let Gradle sync (requires JDK 17 and Android SDK 35; Android Studio downloads dependencies automatically).
4. Click **Run** on an emulator or physical Android device (Android 7.0 / API 24+).

> Note: This sandbox does not have the Android SDK or Gradle installed, so the project is delivered as ready-to-build source code rather than a pre-compiled `.apk`.
