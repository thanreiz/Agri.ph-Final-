# Agri.PH

<p align="center">
  <strong>An offline-first Android farming companion for crop planning, weather intelligence, farm records, and practical agricultural guidance.</strong>
</p>

<p align="center">
  <a href="https://developer.android.com/"><img alt="Android" src="https://img.shields.io/badge/platform-Android%208.0%2B-3DDC84?logo=android&logoColor=white"></a>
  <a href="https://kotlinlang.org/"><img alt="Kotlin" src="https://img.shields.io/badge/language-Kotlin%202.1-7F52FF?logo=kotlin&logoColor=white"></a>
  <a href="https://developer.android.com/compose"><img alt="Jetpack Compose" src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white"></a>
  <a href="https://github.com/thanreiz/Agri.ph-Final-/commits/main"><img alt="Last commit" src="https://img.shields.io/github/last-commit/thanreiz/Agri.ph-Final-?label=last%20commit"></a>
</p>

> **Bountiful Harvest Hackathon submission**<br>
> Hosted by the **Association of Computer Science Students UPLB**.

> **Branding note:** Agri.PH is the public product name. The current source still
> contains legacy names such as `FloApp`, `Ani.PH`, `Flo`, and
> `com.floapp.agriflo`; those identifiers are documented where they affect setup
> or maintenance.

---

## Problem

Smallholder farmers often manage crop schedules, receipts, weather decisions,
and field observations across paper notes, memory, and disconnected tools.
Internet access can also be unreliable in agricultural areas, making
cloud-dependent applications less useful when decisions must be made in the
field.

Agri.PH brings these workflows into one mobile application. It keeps essential
farm records available locally, interprets weather for agricultural action,
tracks crop cycles, scans fertilizer receipts, and provides practical guidance
with an offline fallback.

## Vision

Make farm decision support understandable, locally relevant, and usable even
when connectivity is limited.

Agri.PH is designed as a farmer-facing operational tool rather than a generic
data dashboard. Technical details such as encrypted storage, weather caching,
AI routing, and background synchronization work behind a mobile interface built
for repeated field use.

## Purpose

Agri.PH helps a farmer:

- Register active crops and track their current growth stage
- Record farm activities against a crop cycle
- Review weather forecasts and agriculture-specific advisories
- Inspect regional soil profiles and fertilizer guidelines
- Scan fertilizer receipts using on-device OCR
- Estimate harvest yield, costs, revenue, and risk
- Ask common agronomic questions with an offline fallback
- Use the interface in English, Tagalog, Cebuano, or Kapampangan

---

## Application Preview

The screenshots below come from the current Android build. Some screens still
show the legacy **Flo / Agri-Flo** branding that remains in the source.

<p align="center">
  <img src="FloApp/flo_launch.png" width="210" alt="Agri.PH legacy launch screen" />
  <img src="FloApp/flo_running.png" width="210" alt="Agri.PH crop dashboard" />
  <img src="FloApp/flo_weather2.png" width="210" alt="Agri.PH weather forecast" />
  <img src="FloApp/flo_screenshot.png" width="210" alt="Agri.PH application screen" />
</p>

---

## System Architecture

```mermaid
flowchart TD
    UI["Jetpack Compose Screens"] --> VM["Hilt ViewModels"]
    VM --> Domain["Domain Engines and Repository Interfaces"]

    Domain --> CropEngine["Crop Cycle Engine"]
    Domain --> WeatherEngine["Weather Interpreter"]
    Domain --> HarvestEngine["Harvest Prediction Engine"]
    Domain --> Repositories["Repository Implementations"]

    Repositories --> Room["Encrypted Room Database"]
    Room --> SQLCipher["SQLCipher + Android Keystore"]

    Repositories --> WeatherAPI["Open-Meteo Forecast and Archive APIs"]
    WorkManager["WorkManager Jobs"] --> Repositories

    VM --> AIManager["AI Manager"]
    AIManager --> LocalAI["Local Rule-Based Knowledge Base"]
    AIManager --> CloudAI["Gemini Cloud AI"]

    VM --> OCR["ML Kit Text Recognition"]
    OCR --> Room
```

### Architectural Boundaries

| Layer | Responsibility |
| --- | --- |
| UI | Compose screens, navigation, display state, and user interaction |
| ViewModel | Lifecycle-aware state, coroutine orchestration, and use-case coordination |
| Domain | Framework-independent crop, weather, and harvest calculations |
| Repository | Interfaces and implementations that isolate storage and network sources |
| Local data | Room entities and DAOs stored in an encrypted SQLCipher database |
| Remote data | Retrofit services for Open-Meteo and Gemini |
| Background work | Network-constrained periodic jobs managed by WorkManager |

### Offline-First Data Flow

1. Room-backed flows provide locally stored crop, receipt, forecast, and weather
   data to the UI.
2. Weather caches are seeded with realistic Philippine mock data when empty, so
   the weather interface has usable content before a successful network request.
3. Open-Meteo refreshes replace cached forecast rows when connectivity is
   available.
4. Failed weather requests return a failure result without deleting the last
   usable local data.
5. WorkManager schedules weather refreshes every three hours and general data
   synchronization every six hours under network constraints.

### Split AI Routing

`AIManager` chooses an AI tier before dispatch:

- **Local tier:** common agronomic, pest, harvest, fertilizer, weather, and
  profitability questions use an offline rule-based knowledge base.
- **Cloud tier:** advanced or image-assisted requests can use Gemini when the
  device is online and `GEMINI_API_KEY` is configured.
- **Fallback:** a cloud failure falls back to the local tier.

The ONNX Runtime dependency is present for future on-device model integration,
but the current local tier is rule-based rather than a deployed language model.

---

## Current Features

### Crop Cycle Management

- Register a crop with type, planting date, and land area
- Compute its current stage from planting date and crop-specific durations
- Generate stage-aware alerts and expected harvest dates
- Log field activities against individual crops
- Navigate from the home dashboard into crop detail, logging, and forecasting
  workflows

### Weather Intelligence

- Fetch a seven-day GPS-based forecast from Open-Meteo
- Cache forecasts in Room for offline access
- Build a 30-day climatology from the same calendar window across five historical
  years
- Translate rainfall, heat, wind, and UV conditions into farming advisories
- Preserve mock or last-known data when refreshes fail

### Land and Soil Analysis

- Display soil composition, pH, organic matter, and coverage
- Show suitable and unsuitable crop guidance
- Provide wet- and dry-season fertilizer recommendations
- Support multiple Nueva Ecija sub-regions
- Show source attribution based on BSWM, IRRI, and DA references in the mock
  dataset

### Digital Resibo

- Capture an image from the camera or select one from the gallery
- Run bundled Latin-script text recognition through ML Kit
- Display OCR processing, success, and error states
- Extract a product name and likely Philippine peso amount using heuristics
- Store fertilizer receipt records in Room

### Harvest Forecasting

- Estimate yield using crop baselines, land area, weather risk, and fertilizer
  compliance
- Calculate projected revenue, fertilizer cost, other inputs, and net income
- Produce a combined weather and profitability risk score
- Persist generated forecasts for later display

### Flo AI Assistant

- Route common questions to the local rule-based knowledge base
- Use Gemini for configured cloud-assisted requests
- Fall back locally when a cloud request fails
- Provide quick questions and a mobile chat interface
- Keep the cloud system prompt focused on Philippine farming conditions and
  simple, actionable language

### Farmer Experience

- Material 3 interface built with Jetpack Compose
- Bottom navigation for Receipt, Weather, Home, AI Assistant, and Land Data
- English, Tagalog, Cebuano, and Kapampangan language options
- Native Android splash screen gated by initial Room data loading
- Farmer profile with live active-crop and land-area statistics
- Reusable animated leaf loading indicator

### Data Protection and Reliability

- Room database encrypted with SQLCipher
- Database passphrase managed through Android Keystore
- API keys injected from ignored `local.properties`
- Hilt dependency injection across storage, network, repositories, and ViewModels
- Network-constrained WorkManager jobs with exponential backoff
- Release builds configured for code and resource shrinking

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Language | Kotlin 2.1 |
| Platform | Native Android, minimum API 26, target/compile SDK 35 |
| UI | Jetpack Compose, Material 3, Navigation Compose |
| Architecture | MVVM, domain engines, repository pattern |
| Dependency injection | Hilt |
| Local storage | Room |
| Database encryption | SQLCipher + Android Keystore |
| Networking | Retrofit, OkHttp, Moshi |
| Weather | Open-Meteo Forecast and Archive APIs |
| Cloud AI | Gemini API |
| Offline AI | Rule-based agronomic knowledge base; ONNX integration planned |
| OCR | Google ML Kit Text Recognition |
| Background jobs | WorkManager |
| Images | Coil |
| PDF dependency | iText |
| Testing | JUnit, MockK, Coroutines Test, Robolectric, Room Test |

## Repository Structure

```text
Agri.ph-Final-/
├── README.md
├── FloApp/
│   ├── app/
│   │   ├── schemas/                  # Exported Room schema
│   │   └── src/
│   │       ├── main/
│   │       │   ├── java/com/floapp/agriflo/
│   │       │   │   ├── ai/          # Local/cloud AI routing
│   │       │   │   ├── data/        # Room, APIs, repositories, preferences
│   │       │   │   ├── di/          # Hilt modules
│   │       │   │   ├── domain/      # Models, engines, repository contracts
│   │       │   │   ├── sync/        # WorkManager jobs
│   │       │   │   ├── ui/          # Compose screens, navigation, ViewModels
│   │       │   │   └── utils/       # Android Keystore helper
│   │       │   └── res/              # Android resources and translations
│   │       └── test/                  # Domain-engine unit tests
│   ├── gradle/libs.versions.toml
│   ├── CHANGELOG.md
│   └── gradlew
└── docs/superpowers/                  # README design and implementation records
```

---

## Run Locally

### Prerequisites

- Android Studio
- JDK 17 or a compatible Android Studio JetBrains Runtime
- Android SDK 35
- An emulator or physical Android device running API 26 or later
- Internet access for the initial Gradle dependency download

### Clone and Open

```bash
git clone https://github.com/thanreiz/Agri.ph-Final-.git
cd Agri.ph-Final-/FloApp
```

Open the `FloApp/` directory in Android Studio and allow Gradle synchronization
to complete.

### Configuration

Create `FloApp/local.properties` if Android Studio has not generated it:

```properties
sdk.dir=/absolute/path/to/Android/sdk
GEMINI_API_KEY=
WEATHER_API_KEY=
```

| Property | Required | Purpose |
| --- | --- | --- |
| `sdk.dir` | Yes for command-line builds without `ANDROID_HOME` | Location of the Android SDK |
| `GEMINI_API_KEY` | Optional | Enables Gemini cloud AI requests |
| `WEATHER_API_KEY` | Optional | Supported build property; basic Open-Meteo forecast access does not require a key |

`local.properties` is excluded from version control. Never commit API keys.

### Build

From `FloApp/`:

```bash
./gradlew assembleDebug
```

Install the debug build on a connected device:

```bash
./gradlew installDebug
```

Run the unit tests:

```bash
./gradlew test
```

If your default Java installation is newer than the Android Gradle/Kotlin
toolchain supports, run Gradle through Android Studio's configured JDK or set
`JAVA_HOME` to a compatible JDK.

---

## Permissions

Agri.PH requests Android permissions for:

- Internet and network-state access
- Fine and coarse location for local weather
- Camera and image access for receipt OCR
- Foreground data synchronization
- Boot completion and wake locks for scheduled work
- Notifications on supported Android versions

The camera is declared optional, allowing installation on devices without camera
hardware.

## Security and Privacy

- Farm records are stored locally in an encrypted SQLCipher database.
- The database passphrase is generated and protected through Android Keystore.
- Android backup is disabled in the application manifest.
- API keys are loaded into `BuildConfig` from ignored local configuration.
- Weather requests send coordinates to Open-Meteo when the user grants location
  access.
- Cloud AI requests send the submitted prompt and any supplied image data to the
  configured Gemini endpoint.

Encryption of the local database does not make external API traffic or cloud
processing end-to-end private. Deployments should apply key restrictions,
privacy disclosures, and consent appropriate to their users.

---

## Current Limitations

| Area | Current state |
| --- | --- |
| Local AI | ONNX Runtime is included, but no ONNX language model or tokenizer is integrated; responses are rule-based |
| Receipt PDF | The iText dependency exists, but `generatePdf()` currently stores a placeholder path rather than producing a PDF |
| Land data | Uses curated regional mock datasets instead of a live BSWM service |
| Translation | Cebuano and Kapampangan text includes translations that still require native-speaker verification |
| Profile | Several profile actions are navigation placeholders and the log statistic is currently `0` |
| Branding | Legacy `FloApp`, `Ani.PH`, and `Flo` names remain in package, resource, and UI code |
| Sync | General sync worker behavior is locally structured but not connected to a remote farm-record backend |

These limitations are documented to distinguish implemented hackathon behavior
from planned production work.

## Extending the System

| Extension | Recommended integration point |
| --- | --- |
| Real on-device model | Replace the `LocalAIEngine` stub with tokenizer and ONNX Runtime session code |
| Live soil service | Add a remote land-data API behind a repository interface and retain mock/cache fallback |
| Real PDF exports | Implement iText document creation and expose files through the existing `FileProvider` |
| Remote backup and sync | Implement `SyncWorker` against an authenticated backend without bypassing encrypted local storage |
| Verified localization | Review all Cebuano and Kapampangan strings with native speakers and add locale-specific UI tests |
| Product rebrand | Migrate package-safe display strings and visual assets from legacy Flo/Ani.PH naming to Agri.PH |

Keep network integrations behind repository interfaces, preserve Room as the
offline source of truth, and keep domain engines independent of Android
framework classes.

## Roadmap

- [ ] Complete the Agri.PH visual and source branding migration
- [ ] Integrate a quantized ONNX agricultural language model
- [ ] Generate and share real fertilizer receipt PDFs
- [ ] Connect land analysis to a live authoritative data source
- [ ] Add authenticated cloud backup and multi-device sync
- [ ] Verify Cebuano and Kapampangan translations
- [ ] Complete farmer profile actions and log statistics
- [ ] Add Compose UI and navigation tests for core farmer workflows
- [ ] Add CI for unit tests and debug APK builds

---

## README Maintenance

This README is intentionally maintained by hand so the product can evolve
without adding documentation-generation dependencies.

After changing the application:

- Update **Current Features** when a shipped workflow changes.
- Update **System Architecture** when data flow or component boundaries change.
- Update **Tech Stack** when dependencies or SDK levels change.
- Update **Configuration** when a build property or external service changes.
- Update **Permissions** when the Android manifest changes.
- Remove resolved entries from **Current Limitations** and document the completed
  behavior in its feature section.
- Move shipped roadmap items into the relevant implemented section.
- Replace screenshots when the Agri.PH rebrand or major UI changes land.
- Re-run `./gradlew test` and `./gradlew assembleDebug` before publishing.

## Author

Built by [Ethan Dreiz Baltazar](https://www.linkedin.com/in/thanreiz/), Drew Clarence Basadre, Rica Diaz, Voss Jameson Bitong for the Bountiful Harvest Hackathon hosted by the Association of Computer Science Students UPLB.
