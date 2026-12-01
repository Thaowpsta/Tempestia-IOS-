<p align="center">
  <img src="Tempestia/Resources/Assets.xcassets/AppIcon.appiconset/icon-ios-1024x1024.png" alt="Tempestia Logo" width="120" height="120" style="border-radius: 24px;" />
</p>

<h1 align="center">Tempestia — Intuitive & Dynamic iOS Weather App</h1>

<p align="center">
  <strong>Your atmospheric companion for real-time weather, hourly forecasts, and localized environmental insights.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-iOS_17.0+-000000?logo=apple&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Language-Swift_5.9+-FA7343?logo=swift&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/UI-SwiftUI_&_Glassmorphism-007ACC?logo=swift&logoColor=white" alt="UI" />
  <img src="https://img.shields.io/badge/Architecture-Clean_+_MVVM-blueviolet" alt="Architecture" />
  <img src="https://img.shields.io/badge/Persistence-SwiftData-orange" alt="Persistence" />
  <img src="https://img.shields.io/badge/DI-Swinject-brightgreen" alt="DI" />
  <img src="https://img.shields.io/badge/Version-1.0.0-blue" alt="Version" />
</p>

---

## 📖 About

**Tempestia** is a modern, feature-rich iOS application designed to deliver precise, elegant, and real-time atmospheric information. Built with **SwiftUI** and clean **MVVM architecture**, Tempestia features a glassmorphic design system with dynamic particle animations, auto-switching day/night color themes, local persistence with **SwiftData**, and background updates via **BGTaskScheduler** and **UserNotifications**. Whether you track local conditions using GPS or monitor multiple cities worldwide, Tempestia keeps you effortlessly informed.

---

## ✨ Features at a Glance

| Feature | Description |
| :--- | :--- |
| 🌦️ **Real-Time Weather** | Live weather metrics including current temperature, feels-like index, atmospheric condition, humidity, visibility, and surface pressure. |
| ⏱️ **Hourly & 3-Day Forecasts** | Hourly forecast carousel and a detailed 3-day weather breakdown with temperature ranges and condition indicators. |
| 📍 **GPS & Manual Location** | Automatic location acquisition via **CoreLocation** or manual city search powered by the **WeatherAPI** search endpoint. |
| 💖 **Favorite Locations** | Save, filter, and manage favorite cities. Persisted locally via **SwiftData** with swipe-to-delete confirmation alerts. |
| 🔔 **Daily Weather Notification** | Automated daily weather summary scheduled at your preferred time using **UserNotifications** and background sync. |
| 🔄 **Background Refresh** | Periodic weather data synchronization using iOS **BGAppRefreshTask** (`BGTaskScheduler`). |
| 🎨 **Dynamic Glassmorphic Theme** | Time-based automatic day/night theme engine with floating particle background animations and custom glassmorphism styling. |
| 🌐 **Localization & RTL** | Full dual-language support (**English** and **Arabic**) with complete Right-to-Left (RTL) layout switching. |
| ⚙️ **Customizable Preferences** | Temperature unit toggles (°C / °F), time formats (12-Hour / 24-Hour), and theme mode selection. |
| 📡 **Network Connection Monitoring** | Live network reachability tracking via **NWPathMonitor** with graceful offline alerts and cached data presentation. |

---

## 🖼️ Screenshots

<p align="center">
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.46.35%E2%80%AFPM.png" alt="Home Screen Dashboard" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.47.02%E2%80%AFPM.png" alt="Hourly & 3-Day Forecast" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.47.07%E2%80%AFPM.png" alt="Atmospheric Details" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.47.11%E2%80%AFPM.png" alt="Night Mode Theme" width="24%" />
</p>

<p align="center">
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.47.21%E2%80%AFPM.png" alt="Favorites Screen" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.47.31%E2%80%AFPM.png" alt="Add City Search" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.48.47%E2%80%AFPM.png" alt="Add City Results" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.49.20%E2%80%AFPM.png" alt="Settings Overview" width="24%" />
</p>

<p align="center">
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.49.56%E2%80%AFPM.png" alt="Language & Units Preferences" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.50.22%E2%80%AFPM.png" alt="Notifications Setup" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.50.42%E2%80%AFPM.png" alt="Arabic RTL Support" width="24%" />
  <img src="Tempestia/Docs/screenshots/Screenshot%202026-11-26%20at%2012.51.57%E2%80%AFPM.png" alt="Offline Mode Alert" width="24%" />
</p>

---

## 🏗️ Architecture

Tempestia adheres to **Clean Architecture** combined with **MVVM (Model-View-ViewModel)** and **Swinject** for dependency injection. The architecture enforces strict layer separation — UI components depend on ViewModels, ViewModels depend on Domain protocols, and Data repositories implement those protocols.

### Module & Layer Dependency Graph

```
┌─────────────────────────────────────────────────────────┐
│                       Presentation                      │
│     (SwiftUI Views, ViewModels, Glassmorphic Design)    │
└────┬───────────────────────────────────────────────┬────┘
     │                                               │
     ▼                                               ▼
┌─────────────────────────┐              ┌────────────────────────┐
│         Domain          │              │     Infrastructure     │
│  (Entities, Protocols,  │ ◀─────────── │   (LocationTracker,    │
│   Value Objects)        │              │   NetworkMonitor,      │
└────────────▲────────────┘              │   NotificationManager) │
             │                           └────────────────────────┘
             │                                    
┌────────────┴────────────┐                        
│          Data           │                        
│ (WeatherRepository, API,│                        
│  DTOs, SwiftData Cache) │                        
└─────────────────────────┘                        
```

### Layer Responsibilities

| Layer / Component | Responsibility | Depends On |
| :--- | :--- | :--- |
| **`Presentation`** | SwiftUI Views (`HomeView`, `FavoritesView`, `SettingsView`), ViewModels (`HomeViewModel`, `FavoriteViewModel`), custom glassmorphic UI components, particle animations | Domain Protocols, Swinject DI |
| **`Domain`** | Pure Swift domain entities (`WeatherInfo`, `DailyForecast`, `HourlyForecast`, `FavoriteLocation`, `LocationSearchResult`) and repository contracts | None *(zero external frameworks)* |
| **`Data`** | REST API implementation via `URLSession` & `WeatherAPI.com`, DTO structures (`WeatherResponseDTO`, `LocationSearchDTO`), `WeatherMapper`, SwiftData cache | Domain Protocols |
| **`Infrastructure`** | CoreLocation tracking (`LocationTracker`), network monitoring (`NetworkMonitor`), notifications (`NotificationManager`), background tasks (`WeatherBackgroundTask`) | Domain Protocols |
| **`DI (Swinject)`** | Centralized dependency container (`DependencyInjector`) decoupling protocol definitions from concrete implementations | Swinject |

### MVVM Data Flow

```
User Action ──▶ SwiftUI View ──▶ ViewModel ──▶ Domain Repository Protocol ──▶ WeatherRepository (Data)
                                  │                                                   │
                                  ◀────── Domain Entities (Result) ───────────────────┘
                                  │
                             ┌────┴────┐
                             ▼         ▼
                        @Published   State
                         (State)   (Effect)
                             │         │
                             ▼         ▼
                         UI Render  Alerts /
                                    Navigation
```

---

## 📂 Project Structure

```
Tempestia-IOS-/
├── Tempestia/
│   ├── App/                              # Application entry point & global configuration
│   │   ├── TempestiaApp.swift           # @main App entry point & SwiftData modelContainer
│   │   ├── AppRouter.swift              # Navigation router for tab & page switching
│   │   ├── AppSettings.swift            # Preferences enums (TempUnit, TimeFormat, AppThemeMode)
│   │   ├── AppTab.swift                 # Bottom bar tab item definitions
│   │   ├── CustomTabBar.swift           # Floating glassmorphic tab bar component
│   │   ├── MainTabView.swift            # Root tab view scaffold
│   │   ├── NotificationManager.swift    # UNUserNotificationCenter daily summary manager
│   │   └── WeatherBackgroundTask.swift  # BGAppRefreshTask background update scheduler
│   │
│   ├── DI/                              # Dependency Injection
│   │   └── DependencyInjector.swift     # Swinject container setup & resolver
│   │
│   ├── Presentation/                    # UI Views & ViewModels (MVVM)
│   │   ├── Home/                        # Weather dashboard feature
│   │   │   ├── View/
│   │   │   │   ├── HomeView.swift       # Horizontal page view (Current Location + Favorites)
│   │   │   │   ├── HomePageView.swift   # Detailed weather view for a single location
│   │   │   │   └── Components/          # CurrentWeatherHeader, DailyForecastRow, AtmosphericGrid...
│   │   │   └── ViewModel/
│   │   │       └── HomeViewModel.swift  # Weather data fetching, location handling, state management
│   │   ├── Favorite/                    # Favorite cities management
│   │   │   ├── View/                    # FavoritesView, AddCitySheet, FavoriteRow
│   │   │   └── ViewModel/               # FavoriteViewModel (city search & selection)
│   │   └── Settings/                    # App settings & preferences
│   │       └── View/                    # SettingsView (Theme, Units, Notifications, Language)
│   │
│   ├── Domain/                          # Core Business Domain
│   │   ├── Entities/                    # WeatherInfo, DailyForecast, HourlyForecast, FavoriteLocation...
│   │   └── Repository/                  # WeatherRepositoryProtocol, LocationTrackerProtocol
│   │
│   ├── Data/                            # Data Access & Networking
│   │   ├── Infrastructure/              # LocationTracker (CoreLocation), NetworkMonitor (NWPathMonitor)
│   │   ├── Mapper/                      # WeatherMapper (DTO -> Domain entity mapping)
│   │   ├── Model/                       # WeatherResponseDTO, ForecastDTO, LocationSearchDTO...
│   │   └── Repository/                  # WeatherRepository (URLSession REST service)
│   │
│   ├── Resources/                       # Visual identity & assets
│   │   ├── AnimatedBackground.swift     # Canvas particle animation engine
│   │   ├── Assets.xcassets/             # AppIcon, colorsets, and sticker assets
│   │   └── Info.plist                   # App permissions & WeatherAPI key configuration
│   │
│   └── APIConfig.swift                  # API Key configuration
│
├── Tempestia.xcodeproj/                 # Xcode project configuration
└── README.md                            # Repository documentation
```

---

## 🔐 Data & Networking Flow

Tempestia communicates with **WeatherAPI.com** via standard `URLSession` async/await requests:

```
┌─────────────────┐      Location Query      ┌─────────────────┐
│ LocationTracker │ ───────────────────────▶ │ Weather         │
│ (CoreLocation)  │                          │ Repository      │
└─────────────────┘                          └────────┬────────┘
                                                      │
                                                      ▼
                                             ┌─────────────────┐
                                             │ WeatherAPI REST │
                                             │ (/forecast.json)│
                                             └────────┬────────┘
                                                      │
                                                      ▼
                                             ┌─────────────────┐
                                             │ WeatherResponse │
                                             │ DTO             │
                                             └────────┬────────┘
                                                      │
                                                      ▼
                                             ┌─────────────────┐
                                             │ WeatherMapper   │
                                             └────────┬────────┘
                                                      │
                                                      ▼
                                             ┌─────────────────┐
                                             │ Domain Model    │
                                             │ (WeatherInfo)   │
                                             └─────────────────┘
```

---

## 📱 Screen-by-Screen Breakdown

### 1. Home / Weather Dashboard
- Dynamic location pill header showing current city name
- Current temperature, high/low range, and condition description
- 3-day weather forecast section with interactive hourly forecast breakdowns
- Atmospheric details grid: Visibility, Humidity, Feels Like, and Surface Pressure
- Horizontal paging between current GPS location and all saved favorite cities

### 2. Favorites Screen
- Search and filter bar for quickly finding saved cities
- List of saved favorite locations with live temperature preview
- Floating Action Button (+) to open the Add City search sheet
- Swipe-to-delete city capability backed by **SwiftData**
- Offline status notification banner when network connection is unavailable

### 3. Add City Sheet
- Live search field querying the WeatherAPI location endpoint
- Instant search result list with city name, region, and country
- One-tap city saving to local **SwiftData** persistent storage

### 4. Settings Screen
- **Daily Weather Summary**: Notification toggle with custom delivery time picker
- **Location Mode**: GPS auto-location or manual location setup
- **Units**: Toggle between Celsius (°C) and Fahrenheit (°F)
- **Time Format**: Switch between 12-Hour and 24-Hour display
- **App Theme**: Choice between Auto (Time-based), Light, and Dark modes
- **Language**: Toggle between English and Arabic (supports full RTL layout)

---

## 🧩 Tech Stack & Dependencies

### Frameworks & SDKs

| Framework | Version | Purpose |
| :--- | :--- | :--- |
| ![Swift](https://img.shields.io/badge/Swift-5.9+-FA7343?logo=swift&logoColor=white) | `5.9+` | Primary programming language |
| ![SwiftUI](https://img.shields.io/badge/SwiftUI-iOS_17+-007ACC?logo=swift&logoColor=white) | `iOS 17.0+` | Declarative user interface framework |
| ![SwiftData](https://img.shields.io/badge/SwiftData-iOS_17+-orange) | `iOS 17.0+` | Modern local database persistence for favorite locations |
| ![CoreLocation](https://img.shields.io/badge/CoreLocation-System-lightgrey) | *Built-in* | Device GPS location tracking |
| ![UserNotifications](https://img.shields.io/badge/UserNotifications-System-lightgrey) | *Built-in* | Scheduled local notification delivery |
| ![BackgroundTasks](https://img.shields.io/badge/BackgroundTasks-System-lightgrey) | *Built-in* | `BGAppRefreshTask` background refresh |
| ![Network](https://img.shields.io/badge/NWPathMonitor-System-lightgrey) | *Built-in* | Real-time network reachability monitoring |

### Third-Party Libraries

| Library | Version | Purpose |
| :--- | :--- | :--- |
| **Swinject** | `v2.8.5` | Lightweight dependency injection framework for Swift |

---

## 🛠️ Architecture & Core Components

| Component | Class / Struct | Purpose |
| :--- | :--- | :--- |
| **App Entry** | `TempestiaApp` | Main application lifecycle, theme bridge, and background refresh listener |
| **Router** | `AppRouter` | Centralized tab routing and page navigation management |
| **DI Container** | `DependencyInjector` | Dependency resolution container wiring interfaces to concrete types |
| **Local Tracker** | `LocationTracker` | CoreLocation wrapper providing async current coordinate retrieval |
| **Network Monitor**| `NetworkMonitor` | Combine-enabled wrapper monitoring connection status |
| **Notification Engine**| `NotificationManager` | UNUserNotificationCenter manager scheduling daily weather alarms |
| **Background Sync**| `WeatherBackgroundTask` | Background task handler updating weather data periodically |

---

## 🌍 Localization & Accessibility

Tempestia provides native dual-language support:

- 🇺🇸 **English**
- 🇸🇦 **Arabic** (`العربية`)

Full **RTL (Right-to-Left)** layout adaptation when Arabic is selected, with string key localization throughout the presentation layer.

---

## 🎨 Design System

Tempestia features a custom **Glassmorphic Design System**:

- **Color Palette**: Dark ambient backgrounds (`bgDeep`), vibrant purple accents (`purpleBright`), and semi-transparent glass borders.
- **Glassmorphism Modifier**: `.tempestiaGlass(radius:)` for blurred glass-card effects.
- **Particle Animation**: `AnimatedParticleBackground` rendering dynamic floating particles over a continuous Canvas timeline.
- **Theme Modes**: Auto time-aware switching (Light during 05:00–18:00, Dark otherwise).

---

## 🚀 Getting Started

### Prerequisites

- **macOS** 14.0 (Sonoma) or newer
- **Xcode** 15.0 or newer
- **iOS 17.0+** Simulator or physical Apple device
- **WeatherAPI Key** (Free tier from [WeatherAPI.com](https://www.weatherapi.com/))

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Thaowpsta/Tempestia-IOS-.git
   cd Tempestia-IOS-
   ```

2. **Open in Xcode**
   ```bash
   open Tempestia.xcodeproj
   ```

3. **Configure Weather API Key**
   Ensure `WeatherAPIKey` is set in `Tempestia/Info.plist` or configured in your scheme's environment variables.

4. **Build & Run**
   Press `Cmd + R` in Xcode to launch Tempestia on your simulator or connected device.

---

## 📐 Development Guidelines

### Branch Naming Convention
```
<type>/<description>       e.g. feature/location-picker
<type>/<ticket>-<desc>     e.g. feature/TEMP-101-favorite-cities
```
Types: `feature/` · `bugfix/` · `hotfix/` · `refactor/` · `docs/` · `test/` · `chore/`

### Coding Standards
- ✅ Follow Clean Architecture boundaries — views should never access repository implementations directly
- ✅ Utilize Swinject container for dependency resolution
- ✅ Use `.tempestiaGlass()` and theme colors for UI consistency
- ✅ Handle offline network states gracefully with user feedback alerts
- ✅ Ensure all text strings use `LocalizedStringKey` for localization support

---

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is developed as part of the **ITI (Information Technology Institute)** program.

---

<p align="center">
  <b>Built with ❤️ using Swift, SwiftUI, and a lot of ☕</b>
</p>
