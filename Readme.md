
# Move&Fit — Android Fitness Application

Move&Fit is an Android fitness application developed with Kotlin and Jetpack Compose, designed to support physical activity tracking, workout management and nutrition-related information.

## Project Overview

The application follows an adaptation of Clean Architecture, separating presentation, business logic and data management into independent layers.

The project combines mobile development, user authentication, local data persistence and remote data synchronization.

## Features

- User registration and authentication.
- Physical activity tracking.
- Workout plan management.
- Activity statistics.
- Nutrition tips and recommendations.
- User dashboard.
- Local data persistence.
- Firebase data synchronization.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Kotlin |
| Platform | Android |
| User Interface | Jetpack Compose, Material 3 |
| Architecture | Clean Architecture, ViewModels |
| Authentication | Firebase Authentication |
| Remote Database | Firebase Realtime Database |
| Local Database | Room |
| Networking | Retrofit, OkHttp, Gson |
| Version Control | Git, GitHub |

## Architecture

The project follows an adaptation of Clean Architecture with three main layers:

### Presentation Layer

- Jetpack Compose screens.
- ViewModels and UI state management.
- Navigation.
- Reusable interface components.

### Domain Layer

- Domain models.
- Repository interfaces.
- Use cases.
- Application business logic.

### Data Layer

- Local and remote data sources.
- Repository implementations.
- Room database.
- Firebase services.
- Data transfer objects.

## Project Structure

```text
MoveFit/
├── app/
│   └── src/main/java/pt/ipca/movefit/
│       ├── presentation/
│       │   ├── login/
│       │   ├── register/
│       │   ├── dashboard/
│       │   ├── activity/
│       │   ├── plan/
│       │   ├── nutrition/
│       │   └── ui/
│       ├── domain/
│       │   ├── model/
│       │   ├── repository/
│       │   └── usecase/
│       ├── data/
│       │   ├── local/
│       │   ├── remote/
│       │   └── repository/
│       ├── firebase/
│       └── MainActivity.kt
├── test/
├── README.md
└── build.gradle.kts
```

## Application Data Flow

```mermaid
flowchart TD
    A[Jetpack Compose UI] --> B[ViewModels]
    B --> C[Use Cases]
    C --> D[Repository Interfaces]
    D --> E[Repository Implementations]
    E --> F[Room Database]
    E --> G[Firebase Realtime Database]
    E --> H[Firebase Authentication]
```

## Technical Skills Demonstrated

### Software Engineering

- Kotlin programming.
- Android application development.
- Component-based mobile UI development.
- Clean Architecture principles.
- Repository pattern.
- Separation of responsibilities.
- UI state management.

### Data Management & Integration

- Data modelling.
- Local database persistence.
- Remote data synchronization.
- Data access objects (DAO).
- Firebase integration.
- User authentication.

## Getting Started

### Prerequisites

- Android Studio.
- Android SDK.
- Firebase project configuration.

### Setup

1. Clone the repository.
2. Open the project in Android Studio.
3. Synchronize the Gradle dependencies.
4. Configure Firebase for the application.
5. Run the application using an Android emulator or physical Android device.

## Testing

The project includes data-layer test structures, including ActivityDaoTest.kt.

## Current Limitations

Wearable device integration was considered as a future extension.

The project includes models, repositories and use cases prepared for wearable data, but full wearable integration is not presented as an implemented feature.

## Future Improvements

- Wearable device integration.
- Expanded automated testing.
- Additional activity statistics.
- Improved data synchronization.
- Enhanced user experience.

## Academic Context

Developed during the 2024/2025 academic year as part of the Mobile Device Programming course of the Computer Systems Engineering degree.

## Author

**Daniela Brito**

[GitHub](https://github.com/danielabrito2003-netizen) | [LinkedIn](https://www.linkedin.com/in/daniela-brito-dev)
