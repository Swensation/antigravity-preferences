# Antigravity Preferences & Systems Thinking Rules

Personal, portable user preferences and operational invariants for Google Antigravity (AGY), maintained by Andrew Swenson (`Swensation`).

---

## What Lives Here

* **`plugin.json`**: Manifest declaring this bundle as an Antigravity plugin.
* **`rules/AGENTS.md`**: Global rules discovered and loaded by Antigravity across all workspaces on the machine:
  1. **Systems Thinking Update Matrix**: Enforces status updates formatted around Meadows' 4 dimensions (System Goal, Stock Transformed, Active Loop, Delays & Velocity).
  2. **Conceptual Reporting**: High-level headers (`Category: Concept`) over code plumbing; measured empirical wall-clock times.
  3. **Engineering Invariants**: State preservation (no `git reset --hard` on failure), dual-gate verification (anti-rule beating), and adaptive rate-limit pacing.

---

## Setup on a New Machine

To install these preferences on any new machine running Antigravity:

```bash
git clone https://github.com/Swensation/antigravity-preferences.git ~/.gemini/config/plugins/user-preferences-plugin
```

Antigravity will automatically detect and apply these rules to all active sessions.

