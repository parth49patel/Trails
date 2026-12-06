# Trails

**SOFE4640U Mobile Application Development - Group 10**

Trails is a native iOS hiking companion built with SwiftUI. It helps users discover six bundled
routes in the Oshawa area, track a hike using GPS and on-device motion sensors, and capture
short video "memories" associated with the current location. Completed hike records are stored
locally and can be reviewed from a personal profile with lifetime statistics.

---

## Table of Contents

- [Features](#features)
- [Screens & User Flow](#screens--user-flow)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Permissions](#permissions)
- [Data & Privacy](#data--privacy)

---

## Features

- **Curated trail catalog** - Loads routes (distance, estimated duration, and step
  estimates) from a bundled `trails.json`, with a defensive fallback to mock data if the
  resource cannot be decoded.
- **Interactive MapKit dashboard** - Renders the user's position, trailhead start/finish
  anchors, straight-line route previews between trail endpoints, and pinned video memories
  on a realistic map.
- **Live hike tracking** - Streams GPS fixes via `CLLocationUpdate.liveUpdates(.fitness)` and
  step counts via `CMPedometer` to display four core metrics: elapsed time, distance, steps,
  and pinned memories.
- **Pause / resume / save** - Pausing stops the timer and sensor updates; a completed session
  can be saved as a `HikeRecord`.
- **Free Roam mode** - Start an unguided hike without selecting a predefined trail.
- **10-second video memories** - Capture short clips (or pick one in the simulator) and
  associate them with the current GPS coordinate. Picker output is copied into the app's
  Documents directory to avoid relying on a temporary source file.
- **Spoken audio feedback** - Announces hike start, pause/resume, completion, and kilometre
  milestones using `AVSpeechSynthesizer`. The audio session requests background-audio ducking.
- **Profile & history** - Displays lifetime totals and a chronological hike history with
  per-hike detail maps, route reconstruction, and inline video playback.
- **Sign in with Apple** - Firebase Authentication via the
  [`FirebaseSignInWithApple`](https://github.com/rebeloper/FirebaseSignInWithApple) package,
  with sign-out and account deletion actions.

---

## Screens & User Flow

1. **Authentication** - `AuthView` introduces the app and presents Sign in with Apple.
2. **Onboarding** - `OnboardingView` explains and can request Location, Motion & Fitness,
   Camera, and Microphone access. Users may continue with partial permissions; some features
   may then be unavailable or have reduced data.
3. **Explore** - `ContentView` hosts the map and a collapsible `BottomSheetView` listing
   curated trails. Selecting a card recenters the map; tapping *Start This Hike* begins a
   session. *Free Roam* starts a session without a route.
4. **Active tracking** - `HikeTrackingView` overlays live telemetry and controls for pausing,
   recording a video memory, or finishing the hike.
5. **Profile** - `ProfileView` shows lifetime totals and saved hike history. Selecting a row
   opens `HikeDetailView` with an approximate path drawn from the available start, finish, and
   video-waypoint coordinates, along with metrics and playable memories.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| UI | SwiftUI (MapKit, Observation, `@Query`) |
| Persistence | SwiftData |
| Location | CoreLocation (`CLLocationUpdate.liveUpdates`) |
| Motion | CoreMotion (`CMPedometer`) |
| Media | AVFoundation / AVKit, `UIImagePickerController` |
| Identity | Firebase Authentication + Sign in with Apple |
| Dependencies | Swift Package Manager |
| Language | Swift 5 |

Third-party packages are resolved automatically by Xcode:

- `firebase-ios-sdk` (12.14.0)
- `FirebaseSignInWithApple` (6.0.1)

---

## Architecture

Trails uses a feature-organized, coordinator-based architecture:

- **Models** (`Core/Models`) — Value types (`Trail`, `WaypointMarker`) and the SwiftData
  entity (`HikeRecord`).
- **Services** (`Core/Services`) — `AppState` is the single `@Observable`, `@MainActor`
  coordinator that owns session state and orchestrates `LocationManager`, `AudioService`,
  `TrailLoader`, and SwiftData writes. `LocationManager` handles sensor streams and GPS
  filtering. `AudioService` is a background-queue speech singleton.
- **Views** (`Features`) — Stateless or lightly stateful SwiftUI views grouped by feature
  (Main, ActiveTracking, Profile, Authentication) plus reusable Components.

The code can also be viewed as four cooperating areas: presentation (SwiftUI/MapKit),
application state (`AppState`), hardware and media services, and persistence/identity
(SwiftData, bundled JSON, and Firebase sign-in integration). `AppState` coordinates user
actions and sensor services; this is not a set of independent screen-specific view models.

### Telemetry data flow

```
CoreLocation / CoreMotion
        │
        ▼
 LocationManager  ──validated fixes, distance, steps──►  AppState  ──►  SwiftUI views
        │                                                  │
        │                                                  ▼
        │                                            HikeRecord (SwiftData)
        ▼
 AudioService (milestones)
```

`LocationManager` rejects fixes with invalid or greater-than-20 m horizontal accuracy and
adds distance only when a new fix is at least 2.5 m from the previous distance anchor.
`AppState` reads telemetry on a 0.5-second loop. These filters are intended to reduce noise;
they do not guarantee that all stationary GPS drift is removed.

### Persistence

- `HikeRecord` stores start/finish anchors, distance, duration, steps, and waypoints. Its
  identifier is a `String`, duration is an `Int` in seconds, and `date` is set when the record
  is created at hike completion.
- Waypoints are serialized as JSON inside a single `Data` property to avoid a separate
  relational table.
- The SwiftData store is placed in the app's Documents directory (`TrailsData.store`) so it
  is inspectable via iTunes/Finder file sharing while developing.
- Video files are copied to a `waypoint_<UUID>.mp4` filename and referenced by relative
  filename so the app can rebuild their Documents URLs at runtime. The file is copied without
  transcoding; the extension should not be taken as proof of the underlying media encoding.

---

## Project Structure

```
Trails/
├── .gitignore                          # Excludes secrets and build artifacts
├── README.md
├── Trails.xcodeproj/
│   ├── project.pbxproj                 # Xcode targets, build settings, usage strings
│   └── project.xcworkspace/
│       ├── contents.xcworkspacedata
│       └── xcshareddata/swiftpm/
│           └── Package.resolved        # Resolved Swift Package versions
└── Trails/
    ├── App/
    │   ├── TrailsApp.swift             # @main entry point; SwiftData container setup
    │   ├── Path.swift                  # Centralized Firestore path constants
    │   ├── MockData.swift              # Fallback trail fixtures for previews/offline use
    │   └── TrailsIcon.icon/
    │       └── Assets/
    │           └── figure.hiking 2.svg # App icon asset
    ├── Core/
    │   ├── Models/
    │   │   ├── HikeRecord.swift        # SwiftData entity for completed hikes
    │   │   ├── Trail.swift             # Codable trail template model
    │   │   └── WaypointMarker.swift    # Codable video-memory marker model
    │   └── Services/
    │       ├── AppState.swift          # Central @Observable session coordinator
    │       ├── AudioService.swift      # Spoken prompts and audio-session setup
    │       ├── LocationManager.swift   # GPS stream and pedometer telemetry
    │       └── TrailLoader.swift       # Decodes trails.json with mock fallback
    ├── Features/
    │   ├── ActiveTracking/
    │   │   ├── HikeTrackingView.swift  # Live tracking HUD and session controls
    │   │   └── VideoCaptureView.swift  # UIKit video-picker bridge
    │   ├── Authentication/
    │   │   ├── AppDelegate.swift       # Firebase initialization on launch
    │   │   └── AuthView.swift          # Sign in with Apple gateway
    │   ├── Components/
    │   │   ├── FeatureRow.swift        # Feature highlight row
    │   │   ├── HikeRowView.swift       # Saved-hike history row
    │   │   ├── StatBadge.swift         # Reusable metric badge
    │   │   └── TrailCardView.swift     # Trail summary card with start action
    │   ├── Main/
    │   │   ├── MainView.swift          # Auth/onboarding/content router
    │   │   ├── ContentView.swift       # Map dashboard and trail sheet
    │   │   ├── OnboardingView.swift    # Sensor permission setup
    │   │   └── BottomSheetView.swift   # Trail discovery and profile entry
    │   └── Profile/
    │       ├── ProfileView.swift       # Lifetime stats, history, account actions
    │       └── HikeDetailView.swift    # Saved-route map, metrics, video playback
    ├── Resources/
    │   └── trails.json                 # Bundled curated trail catalog
    ├── Info.plist                      # Enables document/file sharing
    └── Trails.entitlements             # Sign in with Apple capability
```

---

## Getting Started

### Prerequisites

- macOS with Xcode
- An iOS device is strongly recommended for GPS, camera, microphone, and pedometer testing
- A Firebase project with **Sign in with Apple** enabled
- An Apple Developer team with the Sign in with Apple capability

### Setup

1. Clone the repository and open `Trails.xcodeproj` in Xcode.
2. Allow Xcode to resolve Swift Package dependencies
   (`File ▸ Packages ▸ Resolve Package Versions`).
3. Add your `GoogleService-Info.plist` from the Firebase console to the **Trails** target.
   This file is intentionally ignored by Git — it contains project credentials.
4. Select the **Trails** target ▸ *Signing & Capabilities* and choose your development team.
   Confirm that *Sign in with Apple* is present (it is declared in `Trails.entitlements`).
5. Build and run on a simulator or physical device.

### Trail data

Curated trails live in `Trails/Resources/trails.json`. To add or edit a route, follow the
existing `Trail` JSON schema (`id`, `name`, `locationName`, `distanceKm`,
`estimatedDurationMinutes`, `estimatedSteps`, `startLatitude`, `startLongitude`, and optional
`endLatitude` / `endLongitude`). Update `MockData.sampleTrails` if you also want the fallback
and preview data to match.

---

## Permissions

| Permission | Reason | Required? |
| --- | --- | --- |
| Location When In Use | User position and hike location/distance | Needed for useful GPS tracking |
| Motion & Fitness | Step count via pedometer | Optional |
| Camera | Record 10-second video memories | Optional |
| Microphone | Capture ambient audio in memories | Optional |

Onboarding displays permission status and allows users to continue with partial permissions.
The map also requests foreground location access when it appears. The current tracking screen
does not perform a separate camera/microphone permission gate before presenting the picker.
If permissions are denied or a sensor is unavailable, the related capability may not work as
expected.
