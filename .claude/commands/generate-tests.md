---
description: Generate test cases for one feature, several features, or a whole sprint (usage: /generate-tests SF-1234 | /generate-tests all in 2026 Sprint 14)
argument-hint: <SF-#### | "all in <Sprint name>" | "<QA name> in <Sprint name>">
---

Generate test cases for: $ARGUMENTS

Use the salesforce-test-cases skill and the rules in CLAUDE.md. Read MEMORY.md first. The feature must already be pulled under sprints/; if it is not, say so and offer to run /pull-sprint. If the skill is still a placeholder, stop and tell me. For a multi-feature request, list the features you will cover and the count, skip features that already have test cases unless I say to regenerate, and update the sprint index when done.
