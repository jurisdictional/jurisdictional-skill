---
description: "T10.2: an address that doesn't geocode gets the likely fix or a confirmed city match, never a silent empty answer."
tags: [gather, t10, error]
max_turns: 12
timeout_seconds: 240
allowed_tools: [Skill, Read, Grep, Glob]
---

/jurisdictional:gather 300 Hemlock Ave, Vacaville, CA
