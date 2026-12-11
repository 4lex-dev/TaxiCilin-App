# 🚕 TaxiCilín — System Architecture

Uber-like Android app: a client requests a ride, nearby drivers receive it in real time and send price offers, and the client picks one. During the trip the driver's position is tracked on the map, and at the end both users rate each other.

> 🔒 **The source code is private for security reasons.** If you'd like to review it, contact me and I'll grant you access!
> [LinkedIn](https://www.linkedin.com/in/alejandro-ruiz-pastor-046125387) · ruizpastoralex@gmail.com

## 🎥 Demo

Watch the demo on YouTube! -> https://www.youtube.com/watch?v=6Wisf6jHTB8

---

## 📑 Table of contents

- [System overview](#-system-overview)
- [Android app](#-android-app)
  - [Architecture](#architecture-clean-architecture--mvvm)
  - [Package structure](#package-structure)
  - [Navigation](#navigation)
- [Spring Boot backend](#-spring-boot-backend)
  - [Architecture](#layered-architecture)
  - [Package structure](#package-structure-1)
  - [REST endpoints](#main-rest-endpoints)
- [Trip flow](#-full-trip-flow)
- [Socket.IO events](#-socketio-events)
- [Data model](#-data-model)
- [Technologies](#-technologies)

---

## 🌐 System overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         TAXICILÍN                               │
│                                                                 │
│   📱 Android App                                                │
│        │                                                        │
│        ├──── REST HTTP ──────▶ 🖥️  Spring Boot API (port 3000)  │
│        │                              │                         │
│        ◀──── Socket.IO ─────▶ ⚡ Socket.IO Server (port 9092)   │
│        │                              │                         │
│        │                              ├──── JDBC ────▶ 🗄️ MySQL │
│        │                              └──── FCM  ────▶ 🔔 Firebase
│        │                                                   │    │
│        ◀──────────── Push Notifications ───────────────────┘    │
│        │                                                        │
│        └──── Google APIs (Maps, Places, Distance Matrix)        │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📱 Android app

### Architecture: Clean Architecture + MVVM

```
┌──────────────────────────────────────────────────┐
│                  PRESENTATION                    │
│   Composables / Screens  ──▶  ViewModels         │
└─────────────────────┬────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────┐
│                    DOMAIN                        │
│   Use Cases ──▶ Repository Interfaces            │
│              ──▶ Domain models                   │
└─────────────────────┬────────────────────────────┘
                      │
                      ▼
┌──────────────────────────────────────────────────┐
│                     DATA                         │
│   Repository Implementations                     │
│        ├── Remote DataSources (Retrofit)         │
│        ├── Local DataSource (DataStore)          │
│        └── Location DataSource (GPS)             │
└──────────────────────────────────────────────────┘
```

### Package structure

```
com.lex.taxicilin
│
├── core/
│   └── Config.kt                        → URLs and configuration keys
│
├── data/
│   ├── dataSource/
│   │   ├── local/datastore/             → LocalDatastore (DataStore<Preferences>)
│   │   ├── location/                    → LocationDataSource (GPS)
│   │   └── remote/service/              → Retrofit interfaces (AuthService, UserService…)
│   ├── repository/                      → Repository implementations
│   └── util/                            → HandleRequest, NullOnEmptyConverterFactory
│
├── di/                                  → Hilt modules (Network, Repository, UseCase…)
│
├── domain/
│   ├── model/                           → Entities (User, ClientRequestResponse, Role…)
│   ├── repository/                      → Repository interfaces
│   ├── useCases/
│   │   ├── auth/                        → Login, Register, SaveSession, Logout…
│   │   ├── client_request/              → Create, GetNearby, UpdateStatus, Rate…
│   │   ├── driver_position/             → Create, Get
│   │   ├── driver_trip_offer/           → Create, GetOffers
│   │   ├── location/                    → GPS, Places, Geocoding, Route, Distance
│   │   ├── socket/                      → Connect, Disconnect, Emit, Listen
│   │   └── user/                        → Update, UpdateToken, GetSession…
│   └── util/                            → Resource (sealed), ErrorHelper
│
└── presentation/
    ├── components/                      → DefaultTextField, DefaultButton, RatingBar…
    ├── navigation/
    │   ├── graph/                       → RootNavGraph, AuthNavGraph, ClientNavGraph…
    │   └── screen/                      → Route definitions with arguments
    ├── screens/
    │   ├── auth/                        → Login, Register
    │   ├── client/                      → Home, MapSearcher, MapTrip, RatingTrip, History
    │   ├── driver/                      → Home, MapMyLocation, ClientRequest, MapTrip, Rating…
    │   ├── profile/                     → Info, Update
    │   └── roles/                       → Role selection after sign-up
    └── util/                            → ComposeFileProvider, ResultingActivityHandler…
```

### Navigation

```
RootNavGraph
├── AuthNavGraph
│   ├── LoginScreen
│   └── RegisterScreen
│
├── RolesNavGraph
│
├── ClientHomeScreen
│   ├── MapSearcherScreen
│   └── ClientTripNavGraph
│       ├── ClientMapTripScreen
│       └── ClientRatingTripScreen
│
├── DriverHomeScreen
│   ├── MapMyLocationScreen
│   ├── DriverClientRequestScreen
│   ├── DriverCarInfoScreen
│   ├── DriverHistoryTripScreen
│   └── DriverTripNavGraph
│       ├── DriverMapTripScreen
│       └── DriverRatingTripScreen
│
└── ProfileNavGraph
    ├── ProfileInfoScreen
    └── ProfileUpdateScreen
```

---

## 🖥️ Spring Boot backend

### Layered architecture

```
┌──────────────────────────────────────────┐
│                ENTRY                     │
│   REST Controllers  │  SocketEventHandler│
└──────────────┬───────────────────────────┘
               │
               ▼
┌──────────────────────────────────────────┐
│             BUSINESS LOGIC               │
│              Services                    │
└──────────────┬───────────────────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
┌─────────────┐  ┌──────────────────────┐
│ Repositories│  │  External services   │
│  JPA/JDBC   │  │  Firebase FCM        │
│     │       │  │  Google Distance API │
│     ▼       │  └──────────────────────┘
│   MySQL     │
└─────────────┘
```

### Package structure

```
com.Alex.apirest
│
├── config/
│   ├── APIConfig.java                   → Base URL used to build image URLs
│   ├── SecurityConfig.java              → Public/protected routes, CORS
│   ├── JwtAuthenticationFilter.java     → Validates the JWT on every request
│   ├── JwtUtil.java                     → Generates and parses JWT tokens
│   ├── FirebaseConfig.java              → Initializes the Firebase Admin SDK
│   ├── SocketIOConfig.java              → Configures the netty-socketio server (port 9092)
│   └── WebConfig.java                   → Serves /uploads/ files as static resources
│
├── controllers/
│   ├── AuthController.java              → POST /auth/register, /auth/login
│   ├── UserController.java              → GET/PUT /users/...
│   ├── ClientRequestController.java     → Trip request CRUD
│   ├── DriverPositionController.java    → Driver position CRUD
│   ├── DriverTripOfferController.java   → Driver offer CRUD
│   └── DriverCarInfoController.java     → Vehicle data CRUD
│
├── services/
│   ├── UserService.java                 → Sign-up, login, profile updates
│   ├── ClientRequestService.java        → Creates trips and notifies nearby drivers
│   ├── DriverPositionService.java       → GPS position upsert, radius search
│   ├── DriverTripOfferService.java      → Driver offer management
│   ├── DriverCarInfoService.java        → Driver vehicle data
│   └── FirebaseNotificationService.java → Sends FCM push notifications
│
├── repositories/
│   ├── ClientRequestRepository.java     → Geospatial SQL with ST_Distance_Sphere
│   ├── DriverPositionRepository.java    → REPLACE INTO for GPS position upsert
│   ├── UserRepository.java              → JPA: findByEmail, existsByEmail
│   └── ...
│
├── models/
│   ├── User.java                        → User (client or driver), implements UserDetails
│   ├── ClientRequest.java               → Trip request with status and POINT positions
│   ├── DriverPosition.java              → Driver's real-time GPS position
│   ├── DriverTripOffer.java             → A driver's price offer for a trip
│   ├── DriverCarInfo.java               → Vehicle make, color and license plate
│   ├── Role.java                        → CLIENT or DRIVER
│   └── TimeAndDistanceValues.java       → Price per km and per minute used to calculate fares
│
├── dto/
│   ├── user/                            → LoginRequest, CreateUserRequest, UserResponse…
│   ├── client_request/                  → ClientRequestDTO, NearbyClientRequestResponse…
│   ├── driver_position/                 → DriverPositionRequest, NearbyDriverPositionResponse…
│   ├── socket/                          → DTOs for Socket.IO events
│   └── ...
│
└── socket/
    ├── SocketIOConfig.java              → Builds the Socket.IO server
    ├── SocketServerStarter.java         → Starts the server when Spring Boot launches
    └── SocketEventHandler.java          → Registers all event listeners
```

### Main REST endpoints

| Method | Route | Description |
|--------|-------|-------------|
| `POST` | `/auth/register` | User sign-up |
| `POST` | `/auth/login` | Login — returns a JWT |
| `GET` | `/users/{id}` | Get user by ID |
| `PUT` | `/users/upload/{id}` | Update profile with/without photo |
| `PUT` | `/users/notification_token/{id}` | Update FCM token |
| `POST` | `/client-requests` | Create a trip request |
| `GET` | `/client-requests/nearby/{lat}/{lng}` | Nearby requests for a driver |
| `GET` | `/client-requests/time_distance/...` | Recommended price and estimated time |
| `PUT` | `/client-requests/update_driver_assigned` | Assign driver (status → ACCEPTED) |
| `PUT` | `/client-requests/update_status` | Change trip status |
| `PUT` | `/client-requests/update_driver_rating` | Client rates the driver |
| `PUT` | `/client-requests/update_client_rating` | Driver rates the client |
| `POST` | `/driver-positions` | Save driver GPS position |
| `POST` | `/driver-trip-offers` | Driver makes a price offer |
| `GET` | `/driver-trip-offers/{idRequest}` | List offers for a trip |
| `GET/PUT` | `/driver-car-info/{id}` | Driver vehicle data |

---

## 🔄 Full trip flow

```
CLIENT                     SPRING BOOT API              DRIVER
   │                             │                          │
   ├── POST /client-requests ───▶│                          │
   │                             ├── FCM push ─────────────▶│  New trip
   │                             ├── Socket broadcast ─────▶│
   │                             │                          │
   │                             │◀── POST /driver-trip-offers ─┤
   │◀── Socket: new offer ───────┤                          │
   │                             │                          │
   ├── PUT update_driver_assigned▶│                         │
   ├── Socket: new_driver_assigned▶                         │
   │                             ├── FCM push ─────────────▶│  You have a trip!
   │                             │                          │
   │          [ DURING THE TRIP ]│                          │
   │◀── Socket: GPS position ────┤◀── Socket: position ─────┤
   │                             │                          │
   │                             │◀── PUT update_status ARRIVED
   │                             │◀── PUT update_status FINISHED
   │                             │                          │
   ├── PUT update_driver_rating ▶│                          │
   │                             │◀── PUT update_client_rating ┤
```

---

## ⚡ Socket.IO events

| Emitted event (client → server) | Received event (server → client) |
|---------------------------------|----------------------------------|
| `change_driver_position` | `new_driver_position` → broadcast |
| `new_client_request` | `created_client_request` → broadcast |
| `new_driver_offer` | `created_driver_offer/{idRequest}` |
| `new_driver_assigned` | `driver_assigned/{idDriver}` + FCM push |
| `trip_change_driver_position` | `trip_new_driver_position/{idClient}` |
| `update_status_trip` | `new_status_trip/{idRequest}` |

---

## 🗄️ Data model

```
USER                          ROLE
─────────────────             ────────────
id (PK)                       id (PK)
name                          name
lastname                 USER_HAS_ROLES
email                    ──────────────
phone                    idUser (FK)
image                    idRole (FK)
notificationToken

CLIENT_REQUEST                DRIVER_TRIP_OFFER
──────────────────────        ─────────────────────
id (PK)                       id (PK)
idClient (FK)                 idDriver (FK)
idDriverAssigned (FK)         idClientRequest (FK)
fareOffered                   fareOffered
fareAssigned                  time
pickupDescription             distance
destinationDescription
pickupPosition (POINT)        DRIVER_POSITION
destinationPosition (POINT)   ─────────────────
status                        idDriver (PK, FK)
clientRating                  position (POINT)
driverRating
                              DRIVER_CAR_INFO
TIME_AND_DISTANCE_VALUES      ─────────────────
─────────────────────────     idDriver (PK, FK)
id (PK)                       brand
kmValue                       color
minValue                      plate
```

**Relationships:**

| Source table | Relationship | Target table |
|--------------|--------------|--------------|
| USER | 1 → N | USER_HAS_ROLES |
| ROLE | 1 → N | USER_HAS_ROLES |
| USER (client) | 1 → N | CLIENT_REQUEST |
| USER (driver) | 1 → N | CLIENT_REQUEST |
| USER | 1 → 1 | DRIVER_POSITION |
| USER | 1 → 1 | DRIVER_CAR_INFO |
| USER | 1 → N | DRIVER_TRIP_OFFER |
| CLIENT_REQUEST | 1 → N | DRIVER_TRIP_OFFER |

---

## 🛠️ Technologies

### Android

| Technology | Purpose |
|------------|---------|
| Kotlin + Jetpack Compose | Declarative UI |
| Hilt | Dependency injection |
| Retrofit | REST calls |
| Socket.IO Client | Real-time communication |
| Google Maps Compose | Maps and routes |
| FusedLocationProvider | GPS |
| Google Places API | Address autocomplete |
| DataStore Preferences | Persistent session |
| Coil | Image loading |
| Firebase Messaging | Push notifications |

### Backend

| Technology | Purpose |
|------------|---------|
| Spring Boot 3.5 | Main framework |
| Spring Security + JWT | Authentication |
| netty-socketio | Socket.IO server |
| MySQL + Hibernate Spatial | Geospatial database |
| Firebase Admin SDK | Push notification delivery |
| Google Distance Matrix API | Distance and time calculation |
| Lombok | Boilerplate reduction |

---

## 👤 Author

**Alejandro Ruiz Pastor** — Multiplatform Application Development (DAM) student
