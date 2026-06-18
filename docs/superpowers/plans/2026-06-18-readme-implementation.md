# Agri.PH README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish a maintainable, judge-friendly README that presents Agri.PH accurately as a Bountiful Harvest Hackathon submission and documents the existing Android application.

**Architecture:** Create a manually maintained root `README.md` that combines a product narrative, real screenshots, a Clean Architecture diagram, source-backed feature documentation, Android setup, limitations, and extension guidance. Keep legacy internal names confined to codebase and setup references.

**Tech Stack:** Markdown, Mermaid, Kotlin, Android, Jetpack Compose, Gradle, Git, GitHub

---

## File Structure

- Create `README.md`: public product, architecture, setup, and maintenance documentation.
- Modify `.gitignore`: exclude local `.superpowers/` brainstorming artifacts.
- Keep `docs/superpowers/specs/2026-06-18-readme-design.md`: approved README specification.
- Keep `docs/superpowers/plans/2026-06-18-readme-implementation.md`: implementation and verification record.
- Reuse `FloApp/flo_*.png`: existing application screenshots embedded by relative path.

### Task 1: Protect Local Design Artifacts

**Files:**
- Modify: `.gitignore`

- [x] **Step 1: Confirm `.superpowers/` is not ignored**

Run:

```bash
git check-ignore .superpowers/brainstorm/example.html
```

Expected: exit code `1`.

- [x] **Step 2: Add the ignore rule**

Append:

```gitignore
.superpowers/
```

- [x] **Step 3: Verify the rule**

Run:

```bash
git check-ignore -v .superpowers/brainstorm/example.html
```

Expected: `.gitignore` reports `.superpowers/` as the matching rule.

### Task 2: Create the Agri.PH Product README

**Files:**
- Create: `README.md`

- [x] **Step 1: Write the product header and hackathon context**

Add:

- `Agri.PH` as the H1 and consistent public product name
- A concise offline-first farming companion value proposition
- Android, Kotlin, Compose, and repository badges
- Attribution to the Bountiful Harvest Hackathon hosted by the Association of
  Computer Science Students UPLB

- [x] **Step 2: Write the product narrative**

Add independent sections for:

- Problem
- Vision
- Purpose

Focus on fragmented farm records, connectivity constraints, weather risk, and
accessible agricultural guidance without unsupported impact metrics.

- [x] **Step 3: Add the real screenshot gallery**

Embed selected existing screenshots using repository-relative paths:

```text
FloApp/flo_launch.png
FloApp/flo_running.png
FloApp/flo_weather2.png
FloApp/flo_screenshot.png
```

Use HTML image tags with constrained widths so the gallery renders compactly on
GitHub.

- [x] **Step 4: Document the architecture**

Add a Mermaid diagram with these boundaries:

```text
Jetpack Compose Screens -> ViewModels -> Domain Engines / Repository Interfaces
Repository Implementations -> Encrypted Room Database
Repository Implementations -> Open-Meteo / Gemini
WorkManager -> Repository Implementations
AI Manager -> Local Rule-Based Engine / Gemini Cloud Engine
```

Explain offline-first weather caching, encrypted persistence, AI routing, and
background work in source-backed prose.

- [x] **Step 5: Document implemented features**

Cover:

- Crop registration, stages, activity logs, and alerts
- Seven-day weather forecast and 30-day climatology
- Land and soil analysis from regional mock datasets
- Fertilizer receipt OCR through ML Kit
- Harvest yield, revenue, cost, and risk forecasts
- Local rule-based and Gemini cloud AI routing
- Four interface language options
- SQLCipher and Android Keystore
- WorkManager periodic jobs
- Splash screen and farmer profile

- [x] **Step 6: Document setup and operation**

Include exact values and commands:

- JDK 17
- Android SDK 35
- Minimum API 26
- `cd FloApp`
- `GEMINI_API_KEY` and `WEATHER_API_KEY` in `local.properties`
- `./gradlew assembleDebug`
- `./gradlew test`
- `./gradlew installDebug`

- [x] **Step 7: Document limitations and maintenance**

State clearly:

- Local ONNX inference is not integrated
- PDF receipt generation is a stub
- Land data is not live BSWM data
- Cebuano and Kapampangan translations require verification
- Profile actions and log totals contain placeholders
- Legacy `FloApp`, `Ani.PH`, and `Flo` identifiers remain in source

Add extension guidance, a roadmap, and a README maintenance checklist.

### Task 3: Validate the README and Android Project

**Files:**
- Validate: `README.md`
- Validate: `.gitignore`
- Validate: `FloApp/app/src/main/`
- Validate: `FloApp/app/build.gradle.kts`
- Validate: `FloApp/app/src/test/`

- [x] **Step 1: Check Markdown integrity and required content**

Run:

```bash
git diff --check
rg -n "Agri\\.PH|Bountiful Harvest Hackathon|Association of Computer Science Students UPLB" README.md
rg -n "GEMINI_API_KEY|WEATHER_API_KEY|JDK 17|SDK 35|API 26" README.md
rg -n "ONNX|rule-based|PDF|mock|Cebuano|Kapampangan" README.md
```

Expected: all branding, configuration, and limitation terms appear.

- [x] **Step 2: Verify claims against source**

Run:

```bash
rg -n "compileSdk = 35|minSdk = 26|jvmTarget = \"17\"|GEMINI_API_KEY|WEATHER_API_KEY" FloApp/app/build.gradle.kts
rg -n "SQLCipher|Keystore|PeriodicWorkRequestBuilder|TextRecognition|Gemini|Open-Meteo|rule-based|STUB" FloApp/app/src/main
rg -n "EnglishStrings|TagalogStrings|CebuanoStrings|KapampanganStrings" FloApp/app/src/main/java/com/floapp/agriflo/ui/theme/AppStrings.kt
```

Expected: every documented technical claim has a source match.

- [x] **Step 3: Run project verification**

Run from `FloApp/`:

```bash
./gradlew test
./gradlew assembleDebug
```

Expected: both commands exit with code `0`. If dependency resolution is blocked
by network access, rerun with network access and report any genuine project
failure separately.

- [x] **Step 4: Inspect final scope**

Run:

```bash
git status --short
git diff -- README.md .gitignore
```

Expected: README, ignore rule, and implementation plan are the only uncommitted
changes; `.superpowers/` does not appear.

### Task 4: Commit and Publish

**Files:**
- Commit: `README.md`
- Commit: `.gitignore`
- Commit: `docs/superpowers/plans/2026-06-18-readme-implementation.md`

- [ ] **Step 1: Commit the README**

Run:

```bash
git add README.md .gitignore docs/superpowers/plans/2026-06-18-readme-implementation.md
git commit -m "docs: add Agri.PH project README"
```

Expected: one focused documentation commit.

- [ ] **Step 2: Push `main`**

Run:

```bash
git push origin main
```

Expected: local `main` and `origin/main` resolve to the same commit.
