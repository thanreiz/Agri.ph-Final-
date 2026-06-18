# Agri.PH README Design

## Objective

Create a public-facing `README.md` that presents Agri.PH as a Bountiful Harvest
Hackathon submission, explains the product to judges and portfolio visitors, and
documents the Android architecture accurately for technical reviewers.

## Branding

- Public product name: **Agri.PH**
- Event: **Bountiful Harvest Hackathon**
- Host: **Association of Computer Science Students UPLB**
- Repository: `thanreiz/Agri.ph-Final-`

Current internal identifiers such as `FloApp`, `Ani.PH`, `Flo`, and
`com.floapp.agriflo` may appear in setup or repository documentation when needed
to match the codebase. They must not replace Agri.PH as the public product name.

## Audience

- Hackathon judges evaluating usefulness, execution, and technical design
- Filipino agriculture stakeholders reviewing the product concept
- Recruiters and portfolio reviewers
- Android developers maintaining or extending the application

## Design Direction

Use the previously approved hybrid structure:

1. **Product Story:** problem, vision, purpose, hackathon context, and screenshots.
2. **Architecture First:** system diagram, data flow, technical boundaries, setup,
   testing, limitations, and extension points.

The README should be manually maintainable through stable, independent Markdown
sections.

## Content Structure

1. Agri.PH title and concise value proposition
2. Android, Kotlin, offline-first, and repository badges
3. Bountiful Harvest Hackathon attribution
4. Problem
5. Vision and purpose
6. Existing screenshot gallery
7. System architecture with a Mermaid diagram
8. Current feature groups
9. Offline-first and AI-routing data flows
10. Technology stack
11. Repository structure
12. Android Studio and Gradle setup
13. `local.properties` configuration
14. Build and test commands
15. Security, privacy, and reliability notes
16. Current limitations
17. Extension guidance and roadmap
18. README maintenance checklist

## Source of Truth

Current-state claims must be supported by:

- `FloApp/app/src/main/` for product behavior and integrations
- `FloApp/app/build.gradle.kts` for SDK levels, build configuration, and
  dependencies
- `FloApp/gradle/libs.versions.toml` for dependency versions
- `FloApp/CHANGELOG.md` for feature history
- `FloApp/app/src/test/` for automated test coverage

## Current Features to Document

- Jetpack Compose Material 3 Android interface
- Crop registration, crop-stage computation, activity logs, and alerts
- Seven-day Open-Meteo forecast and 30-day historical climatology
- Weather interpretation and farming advisories
- Nueva Ecija land and soil analysis using regional mock datasets
- ML Kit OCR for fertilizer receipt capture and Room persistence
- Harvest yield, revenue, cost, and risk forecasting
- Split AI routing:
  - Local rule-based agronomic responses when offline or for simple queries
  - Gemini cloud responses for advanced queries when configured and online
- English, Tagalog, Cebuano, and Kapampangan interface options
- Encrypted Room database using SQLCipher and Android Keystore
- WorkManager background weather refresh and data sync
- Native Android splash screen and farmer profile

## Limitations to State Clearly

- The ONNX local language model is not integrated; local AI currently uses a
  rule-based knowledge base.
- PDF receipt generation is a stub and does not yet create a real PDF.
- Land data is generated from regional mock datasets rather than a live BSWM API.
- Cebuano and Kapampangan translations contain text that still requires native
  speaker verification.
- Some profile actions and profile log statistics remain placeholders.
- The source currently contains legacy `FloApp`, `Ani.PH`, and `Flo` names.

## Setup Requirements

Document:

- Android Studio with JDK 17
- Android SDK 35
- Minimum supported Android API 26
- Running Gradle from the `FloApp/` directory
- Optional `GEMINI_API_KEY` in `FloApp/local.properties`
- `WEATHER_API_KEY` as a supported build property even though basic Open-Meteo
  forecast access does not require it
- Debug build, unit test, and install commands using `./gradlew`

## Visual Style

- Clean, technical, and judge-friendly
- Strong product name and hackathon attribution in the first viewport
- Existing real screenshots rather than generated mockups
- Tables for stack, configuration, limitations, and repository structure
- One Mermaid architecture diagram
- Limited decorative badges

## Maintainability

The README maintenance checklist will map:

- Feature changes to **Current Features**
- Architecture changes to **System Architecture**
- API or key changes to **Configuration**
- Build changes to **Run Locally**
- Shipped limitations to their relevant implemented sections
- New pending work to **Roadmap**

## Security Requirements

- Never include real API key values.
- Explain that keys are loaded from ignored `local.properties`.
- Document SQLCipher and Android Keystore without implying that all external API
  traffic or user data is end-to-end encrypted.
- Avoid publishing personal data from hardcoded profile content as a system
  requirement.

## Acceptance Criteria

- Agri.PH is consistently presented as the public product.
- The hackathon and host are clearly credited.
- A reader can understand the product and architecture without reading source.
- Screenshots use files already present in the repository.
- Every implemented-feature claim is traceable to source.
- Unfinished functionality is clearly separated from shipped functionality.
- Setup commands match the nested `FloApp/` Gradle project.
- Markdown and Mermaid render correctly on GitHub.
