# Privacy Policy — Fitness MCP

**Effective Date:** December 14, 2026  
**Application:** Fitness MCP (`com.fitnessmcp.app`)  
**Contact:** GitHub Issues at https://github.com/ophiry/fitness-mcp-releases/issues

---

## 1. Summary

Fitness MCP is designed around strict user ownership and data minimization:
- We **do not** operate any backend servers that collect, store, or process your health data.
- We **do not** sell, rent, share, or monetize your personal or health information.
- We **do not** include third-party advertising, tracking, or analytics SDKs.
- All health permissions requested by the app are **read-only**.

---

## 2. Information Accessed by the App

With your explicit runtime consent, Fitness MCP may read fitness and wellness data that you choose to grant from on-device health platforms (Android Health Connect and/or Samsung Health), including:
- Activity and exercise records (steps, distance, floors climbed, active/total calories, workout sessions, and workout telemetry such as heart rate, speed, cadence, and power)
- Heart and recovery metrics (heart rate, resting heart rate, heart rate variability, VO2 max, respiratory rate, blood oxygen, skin/body temperature, Energy Score)
- Sleep records (sleep duration, sleep score, and sleep stage timelines)
- Body composition and vitals (weight, height, body fat, lean/muscle/bone/water mass, basal metabolic rate, blood pressure, blood glucose)
- Hydration and nutrition entries

You may grant or revoke access to any individual data category at any time in your Android system settings (Health Connect / Samsung Health).

---

## 3. How Data Is Stored and Used

1. **Local On-Device Storage (Default):**  
   Collected records are stored solely in the app's private on-device SQLite (Room) database so you can inspect aggregates and query your personal wellness history.
2. **Optional User-Owned Remote Sync (Neon Postgres):**  
   If—and only if—you explicitly configure the optional **Neon** sync feature, the app transmits your collected records directly over HTTPS (TLS) from your Android device to **your own** personal Neon PostgreSQL database. Your Neon connection string is encrypted at rest on your device using hardware-backed **AndroidKeyStore (AES-256-GCM)**. The developer of Fitness MCP has no access to your Neon account, credentials, or synced database.
3. **Optional AI Assistant Access (MCP):**  
   If you connect your personal Neon database to an AI assistant (such as Claude, ChatGPT, or an IDE client) via Neon's MCP server, that connection is authorized directly by you under your own account with those services.

---

## 4. Health Connect & Samsung Health Compliance

- Fitness MCP's use of information received from Android Health Connect adheres to the **Health Connect Permissions policy**, including the **Limited Use** requirements.
- Fitness MCP's use of information received from Samsung Health is strictly limited to personal fitness and general wellness features requested by the user.
- Health data is never transferred to third-party data brokers, advertisers, or unauthorized services, and is never used for creditworthiness, insurance underwriting, or medical diagnosis.

---

## 5. Data Retention & Deletion

- **On-Device Data:** Tap **Clear** next to any source inside the **Sources** tab to permanently delete all locally stored records for that source, or uninstall the app to remove all local data and encrypted keys immediately.
- **User-Owned Neon Database:** Tap **Disconnect** on the **Neon** tab to erase the stored connection string from your device, and delete or drop your project/tables anytime in your Neon Console (`https://console.neon.tech`).

---

## 6. Children's Privacy

Fitness MCP is not directed to children under the age of 13 (or the equivalent minimum age in your jurisdiction) and does not knowingly collect personal data from children.

---

## 7. Changes to This Policy

Updates to this Privacy Policy will be published in this file with an updated Effective Date.
