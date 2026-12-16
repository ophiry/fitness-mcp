<p align="center">
  <img src="assets/app-icon.jpg" alt="Fitness MCP Logo" width="128" />
</p>

<h1 align="center">Fitness MCP</h1>

<p align="center">
  <strong>Personal fitness & wellness data bridge for AI assistants on Android.</strong><br/>
  Read-only · Privacy-first · User-owned data · Modular multi-source design
</p>

<p align="center">
  <a href="https://github.com/ophiry/fitness-mcp/releases/tag/latest"><strong>⬇️ Download Latest Release (Android APK)</strong></a>
  &nbsp;·&nbsp;
  <a href="PRIVACY_POLICY.md">Privacy Policy</a>
  &nbsp;·&nbsp;
  <a href="skills/fitness-mcp/SKILL.md">AI Agent Skill</a>
  &nbsp;·&nbsp;
  <a href="https://ko-fi.com/ophiryoktan">☕ Support on Ko-fi</a>
</p>

---

## Overview

**Fitness MCP** (`com.fitnessmcp.app`) is an Android companion application designed for personal **general fitness and wellness** tracking. It collects read-only activity, workout, sleep, and body-composition metrics from on-device health platforms and lets users analyze their own trends using AI assistants via the **Model Context Protocol (MCP)**.

### Data Sources & Roadmap
Fitness MCP keeps every data source strictly separate (never fusing or double-counting records across providers):
- **Android Health Connect (Available Now):** Steps, workouts, heart rate, resting heart rate, HRV, VO2 max, sleep sessions & stages, smart-scale body composition (weight, body fat, lean mass, bone mass, body water, BMR, height), blood oxygen, respiratory rate, hydration, and nutrition.
- **Direct Samsung Health Integration (Planned — Not Yet Shipped):** Direct read-only integration with the Samsung Health Data SDK (including high-resolution workout telemetry, sleep stages, body composition, and Energy Score) is **not yet included in the current public release** and is planned pending official Samsung Health Partner Program review and release approval.
  - *In the meantime, Samsung Health users can sync their fitness data through Android Health Connect (**Samsung Health → Settings → Health Connect**).*
- **Modular Architecture:** Designed so additional fitness and wearable providers can be plugged in independently without altering existing sources.

---

## Privacy & Data Ownership

- **Read-Only Access:** Fitness MCP never modifies, overwrites, or deletes data in Health Connect or any connected health platform.
- **On-Device by Default:** All collected records are stored locally on your Android device in an isolated app database.
- **User-Owned Cloud Sync (Optional):** To query your fitness history from web or desktop AI assistants (Claude, ChatGPT, Gemini CLI, Cursor, etc.), you may optionally connect your own personal **Neon PostgreSQL** database directly from the app. Your data flows directly from your phone to **your** Neon account—never through any developer-operated server.
- **Zero Tracking or Ads:** No third-party analytics, advertising SDKs, or telemetry.
- **Full Privacy Policy:** See [PRIVACY_POLICY.md](PRIVACY_POLICY.md).

> **General Wellness Notice:** Fitness MCP is intended strictly for personal fitness, activity, and general wellness insights. It is **not** a medical device and is not intended to diagnose, treat, cure, or prevent any disease or medical condition.

---

## Download

- **Latest Release (Android APK — Health Connect Edition):** https://github.com/ophiry/fitness-mcp/releases/tag/latest
- Requires **Android 10 (API 29) or higher**.
- Includes a built-in update checker (**Updates** icon in the top bar) to stay up to date automatically.

---

## Quick Start

1. **Install Fitness MCP** from the [Latest Release](https://github.com/ophiry/fitness-mcp/releases/tag/latest).
2. **Grant Read-Only Permissions** on the **Sources** tab for the metrics you want to inspect.
3. **Collect & Inspect Locally:** Tap **7d / 30d / 90d / 1y** on the **Sources** tab and inspect your per-metric coverage under **Show All Metrics (Data Transparency)**.
4. **Optional — Connect to AI Assistants via Neon Remote MCP:**
   - Open the **Neon** tab and tap **Create & Claim Neon Database (One Click)** (or connect an existing Neon database).
   - Tap **Sync Now** (and optionally enable background hourly sync).
   - Open the **Connect MCP** tab to copy the Remote MCP URL (`https://mcp.neon.tech/mcp`) and pre-filled AI instructions.

---

## AI Agent Skill

To help AI assistants immediately understand the `health_data` PostgreSQL schema—including pre-built coaching views (`v_daily_dashboard`, `v_weekly_trends`, `v_workouts`, `v_workout_telemetry`, `v_sleep_sessions`, `v_body_composition`) and lossless `raw_payload` fields—use the included Agent Skill:

- **[skills/fitness-mcp/SKILL.md](skills/fitness-mcp/SKILL.md)**

---

## Support

Fitness MCP is free, private, ad-free, and built as an independent personal wellness project. If you find it useful and want to support ongoing development:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ophiryoktan)

Feedback and issue reports are always welcome in [Issues](https://github.com/ophiry/fitness-mcp/issues)!
