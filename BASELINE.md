# My Day-0 DORA Baseline

**Student:** Eric Jackson  
**Course:** ITNW-2329 – Application Development for the Cloud  
**Module:** M1L1 – Living Lab: Establishing the Baseline & Development Environment  
**Date:** 2025-04-17  

---

## Overview

This document captures an honest baseline of my current development workflow **before** any DevOps process improvements are introduced. It will serve as the starting point I compare against at the end of Domain 1.

---

## Day-0 DORA Metrics

### 1. Deployment Frequency
> *How often do I push code until it is "live"?*

**Baseline answer:** Rarely — typically once every 1–2 weeks, and only after a large batch of changes has accumulated. There is no regular cadence; pushes happen when a feature or assignment feels "done enough." Most code sits on local branches for days before being pushed to a remote repository.

---

### 2. Lead Time for Changes
> *How long from writing code to it being "live"?*

**Baseline answer:** 3–7 days on average. The lag comes from:
- Writing code locally without committing frequently
- Waiting to test manually before pushing
- No automated CI pipeline to validate changes
- Delayed reviews or self-review loops

---

### 3. Mean Time to Restore (MTTR)
> *What happens when something breaks? How long to fix?*

**Baseline answer:** When something breaks, the recovery process is mostly manual and ad hoc:
- Identify the issue by re-reading recent changes (no structured logging)
- Roll back by reverting files manually or using `git revert` if I remember to
- Estimated MTTR: 30 minutes to several hours depending on complexity
- No runbook, no automated rollback — purely reactive

---

### 4. Change Failure Rate
> *How often do my changes cause problems?*

**Baseline answer:** Roughly 20–30% of significant changes introduce something that needs a follow-up fix:
- Missed edge cases discovered after push
- Dependency version conflicts
- Config differences between local and target environments
- No automated test suite to catch regressions before commit

---

## Dev Environment Snapshot (Day 0)

| Tool         | Version / Status         |
|--------------|--------------------------|
| OS           | macOS (Apple Silicon)    |
| IDE          | VS Code + Cursor         |
| Git          | Installed, repo initialized |
| Node.js      | v16+ (installed)         |
| GitHub       | Connected, repo active   |
| TypeScript   | Installed via npm        |
| CI/CD        | None yet                 |

---

## Known Bottlenecks

1. **Infrequent commits** → large diffs, harder to review and rollback
2. **No automated tests** → manual verification slows down every push
3. **No CI pipeline** → changes go directly to main with no gate
4. **Local-only configs** → works on my machine, breaks elsewhere
5. **Context-switching** → no clear separation of environments for different tasks

---

## Commitment

By the end of Domain 1, I will revisit these numbers and document measurable improvements. The goal is not perfection — it is honest visibility into the baseline so growth can be tracked.

> "You can't improve what you don't measure." — DORA Research Framework
