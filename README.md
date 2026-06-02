<div align="center">

<img src="https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white" />
<img src="https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Neon-00E699?style=for-the-badge&logo=neon&logoColor=black" />

# 📓 DayBook

### *Your personal offline-first diary planner*

> A warm, diary-style mobile planner that works completely offline, keeps your data private behind a PIN or biometric lock, and syncs to the cloud when you're connected — no account required.

[![PRD Version](https://img.shields.io/badge/PRD-v1.0-5B4FCF?style=flat-square)](./docs/PRD.docx)
[![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-lightgrey?style=flat-square)]()
[![Language](https://img.shields.io/badge/Language-Dart%20%28full%20stack%29-0175C2?style=flat-square)](https://dart.dev)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Pre--Development-orange?style=flat-square)]()

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Screenshots](#-screenshots)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Clone & Install](#clone--install)
  - [Environment Setup](#environment-setup)
  - [Backend Setup (Neon + Dart Shelf)](#backend-setup-neon--dart-shelf)
  - [Run the App](#run-the-app)
- [Environment Variables](#-environment-variables)
- [API Endpoints](#-api-endpoints)
- [Offline & Sync Strategy](#-offline--sync-strategy)
- [Security](#-security)
- [Notifications](#-notifications)
- [Screens & Navigation](#-screens--navigation)
- [Build & Release](#-build--release)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🌟 Overview

**DayBook** is a **100% Dart** personal life planner — Flutter on the frontend, [Dart Shelf](https://pub.dev/packages/shelf) on the backend. It feels like a handwritten diary and works like a smart calendar, all in one codebase language.

Unlike most calendar apps, DayBook:

- Works **100% offline** — your data lives on your device first
- Requires **no account or sign-up** — secured by a 6-digit PIN or device biometrics
- Syncs to **Neon PostgreSQL** in the background when a connection is available
- Has a **shared Dart codebase** — models, validators, and constants are shared between the Flutter app and the Shelf API via a common `packages/daybook_shared` package
- Supports **alarm-level notifications** for important events, online meeting links, recurring events, diary entries, mood tracking, and more

It is designed for students, professionals, and anyone who wants a private, always-available personal planner that feels personal — not corporate.

---

## ✨ Features

### 🔐 Security
- 6-digit PIN lock on every app launch
- Device biometric authentication (fingerprint / Face ID)
- Exponential backoff lockout after 5 failed PIN attempts
- PIN stored as a **bcrypt hash** in `flutter_secure_storage` — never synced to the server
- Optional **privacy mask** when app is sent to background

### 📅 Events
- Create events with title, type, date/time, location, notes, and color label
- **Event types:** Personal, Work, Reminder, Online Meeting, Birthday, Other
- Mark events as **Important** — triggers alarm-style vibration + sound even in silent mode
- Attach **online meeting URLs** (Zoom, Google Meet, Teams, etc.)
- Recurring events: Daily, Weekly, Monthly, Yearly (iCal RRULE format)
- Emoji labels for a personal diary feel
- Soft delete for conflict-free cloud sync

### 🔔 Notifications
- Local push notifications that work **fully offline**
- Configurable reminder offsets: At time, 5 min, 15 min, 30 min, 1 hr, 1 day before
- Up to **3 reminders per event**
- Snooze support (5 or 10 minutes)
- Optional **daily digest** notification at a user-chosen time

### 🗓️ Calendar Views
- **Month view** — dots indicating event days, pencil icon for diary entries
- **Day view** — diary-style timeline with event cards and inline diary section
- **Week view** — horizontal 7-day strip with event blocks
- **Agenda view** — chronological upcoming events list
- **Search** — full-text search across events and diary entries

### 📖 Diary
- One free-text diary entry per day, independent of events
- **Mood selector** — 5 emoji moods (😔 😐 🙂 😊 🤩)
- Lined paper aesthetic in the editor
- Diary days visually marked on the calendar

### ☁️ Cloud Sync
- Local-first storage via **SQLite (Drift)**
- Background sync to **Neon PostgreSQL** via the Dart Shelf REST API
- **Last-write-wins** strategy using `updatedAt` timestamps
- Sync status indicator: Synced / Pending / Offline
- Manual sync button in settings

### ⚙️ Settings
- Change or reset PIN
- Toggle biometric unlock
- Light / Dark / Auto theme
- Daily digest time picker
- Export all data as JSON or CSV
- Wipe all local data

---

## 📱 Screenshots

> *Design mockups generated with Google Stitch — screens coming after UI phase*

| Lock Screen | Month Calendar | Day View |
|:-----------:|:--------------:|:--------:|
| *(coming soon)* | *(coming soon)* | *(coming soon)* |

| Add Event | Diary Editor | Settings |
|:---------:|:------------:|:--------:|
| *(coming soon)* | *(coming soon)* | *(coming soon)* |

---

## 🛠 Tech Stack

> **DayBook is full-stack Dart** — one language across the Flutter mobile app and the Dart Shelf backend API.

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | [Flutter](https://flutter.dev) (Dart) | Cross-platform iOS & Android app |
| **Local Database** | SQLite via [Drift](https://drift.simonbinder.eu/) | Offline-first local storage |
| **State Management** | [Riverpod](https://riverpod.dev/) | App state & reactivity |
| **HTTP Client** | [Dio](https://pub.dev/packages/dio) | API calls with retry & interceptors |
| **Notifications** | [flutter_local_notifications](https://pub.dev/packages/flutter_local_notifications) | Alarm + reminder scheduling |
| **Security** | [flutter_secure_storage](https://pub.dev/packages/flutter_secure_storage) + [local_auth](https://pub.dev/packages/local_auth) | PIN hashing + biometrics |
| **Backend API** | [Dart Shelf](https://pub.dev/packages/shelf) + [shelf_router](https://pub.dev/packages/shelf_router) | REST sync endpoints — pure Dart |
| **DB Driver** | [postgres](https://pub.dev/packages/postgres) | Dart PostgreSQL client for Neon |
| **Migrations** | [dbmate](https://github.com/amacneil/dbmate) | Plain SQL migration files |
| **Cloud Database** | [PostgreSQL on Neon](https://neon.tech) | Cloud persistence |
| **Shared Package** | `packages/daybook_shared` (Dart) | Models, enums & validators shared between app and API |
| **UUID** | [uuid](https://pub.dev/packages/uuid) | Client-side ID generation for offline records |

---

## 🏗 Architecture

DayBook follows a **local-first, offline-first** architecture with a **full-stack Dart** monorepo. All writes go to the local SQLite database immediately. A background sync service reconciles with Neon PostgreSQL whenever a network connection is available.

```
┌──────────────────────────────────────────────────────────────┐
│                      Flutter App (Dart)                      │
│                                                              │
│  ┌─────────────┐   ┌──────────────┐   ┌──────────────────┐  │
│  │  UI Layer   │──▶│   Riverpod   │──▶│    Drift DB      │  │
│  │  (Screens)  │   │  Providers   │   │   (SQLite)       │  │
│  └─────────────┘   └──────────────┘   └────────┬─────────┘  │
│                                                 │            │
│                                       ┌─────────▼─────────┐  │
│                                       │   Sync Service    │  │
│                                       │  (background)     │  │
│                                       └─────────┬─────────┘  │
└─────────────────────────────────────────────────┼────────────┘
                                                  │
                        ┌─────────────────────────┘
                        │  HTTP / REST  (Dart Dio client)
                        │
┌───────────────────────▼──────────────────────────────────────┐
│               Dart Shelf API Server                          │
│                                                              │
│  shelf_router  ──▶  Handlers  ──▶  Repository Layer         │
│                                          │                   │
│                              ┌───────────▼────────────┐      │
│                              │   postgres Dart client  │      │
│                              └───────────┬────────────┘      │
└──────────────────────────────────────────┼───────────────────┘
                                           │
                               ┌───────────▼────────────┐
                               │   Neon PostgreSQL DB   │
                               └────────────────────────┘

         ┌──────────────────────────────────┐
         │      packages/daybook_shared     │
         │  (pure Dart — no Flutter deps)   │
         │  Models · Enums · Validators     │
         │  Used by BOTH app and API        │
         └──────────────────────────────────┘
```

### Data Flow
1. **Write** → Drift local DB (instant, offline-safe)
2. **Read** → Always from Drift (fast, no network dependency)
3. **Sync** → Background service pushes `updatedAt`-filtered records to the Dart Shelf API
4. **Pull** → On app open + periodically, pull remote changes newer than last sync timestamp
5. **Conflict** → Last-write-wins using `updatedAt`; soft-deleted records propagate deletes

---

## 📁 Project Structure

DayBook is a **Dart monorepo** managed with a root `pubspec.yaml` workspace (Dart 3.5+ workspaces).

```
daybook/                              # Monorepo root
├── pubspec.yaml                      # Workspace root (Dart 3.5+ workspaces)
│
├── packages/
│   └── daybook_shared/               # Pure Dart shared package (no Flutter)
│       ├── lib/
│       │   ├── src/
│       │   │   ├── models/           # Event, DiaryEntry, Reminder, User
│       │   │   ├── enums/            # EventType, SyncStatus, MoodLevel
│       │   │   └── validators/       # Shared validation logic
│       │   └── daybook_shared.dart   # Barrel export
│       └── pubspec.yaml
│
├── app/                              # Flutter frontend
│   ├── lib/
│   │   ├── main.dart
│   │   ├── app.dart                  # App root, theme, router
│   │   ├── core/
│   │   │   ├── constants/            # Colors, strings, route names
│   │   │   ├── router/               # GoRouter navigation config
│   │   │   ├── theme/                # Light & dark ThemeData
│   │   │   └── utils/                # Date helpers, formatters
│   │   ├── data/
│   │   │   ├── local/
│   │   │   │   ├── database.dart     # Drift DB definition & connection
│   │   │   │   ├── tables/           # Drift table class definitions
│   │   │   │   └── daos/             # Data Access Objects (EventDao, DiaryDao…)
│   │   │   ├── remote/
│   │   │   │   ├── api_client.dart   # Dio HTTP client + interceptors
│   │   │   │   └── endpoints/        # Per-resource API classes
│   │   │   └── sync/
│   │   │       └── sync_service.dart # Drift ↔ Neon sync logic
│   │   ├── domain/
│   │   │   ├── repositories/         # Abstract repository interfaces
│   │   │   └── usecases/             # Business logic (CreateEvent, ToggleImportant…)
│   │   ├── presentation/
│   │   │   ├── providers/            # Riverpod providers & notifiers
│   │   │   ├── screens/
│   │   │   │   ├── lock/             # PIN & biometric lock screen
│   │   │   │   ├── onboarding/       # First-launch PIN setup (3 steps)
│   │   │   │   ├── calendar/         # Month, week, day, agenda views
│   │   │   │   ├── event/            # Add, edit, detail screens
│   │   │   │   ├── diary/            # Diary list & editor
│   │   │   │   ├── search/           # Search screen
│   │   │   │   └── settings/         # Settings screen
│   │   │   └── widgets/              # Shared reusable widgets
│   │   └── services/
│   │       ├── notification_service.dart  # flutter_local_notifications setup
│   │       ├── security_service.dart      # PIN hashing & biometrics
│   │       └── sync_scheduler.dart        # Background sync scheduling
│   ├── test/
│   │   ├── unit/
│   │   ├── widget/
│   │   └── integration/
│   └── pubspec.yaml
│
├── api/                              # Dart Shelf backend
│   ├── bin/
│   │   └── server.dart               # Entry point — starts Shelf HTTP server
│   ├── lib/
│   │   ├── server.dart               # App factory (pipeline, middleware)
│   │   ├── config/
│   │   │   └── env.dart              # Environment variable loading
│   │   ├── database/
│   │   │   ├── connection.dart       # postgres Dart client pool setup
│   │   │   └── migrations/           # Plain SQL migration files (via dbmate)
│   │   │       ├── 001_create_users.sql
│   │   │       ├── 002_create_events.sql
│   │   │       ├── 003_create_diary_entries.sql
│   │   │       └── 004_create_reminders.sql
│   │   ├── handlers/
│   │   │   ├── events_handler.dart   # CRUD + sync for events
│   │   │   ├── diary_handler.dart    # CRUD + sync for diary entries
│   │   │   ├── sync_handler.dart     # Delta sync endpoint
│   │   │   └── health_handler.dart   # GET /health
│   │   ├── middleware/
│   │   │   ├── auth_middleware.dart  # JWT device token validation
│   │   │   ├── cors_middleware.dart
│   │   │   └── logger_middleware.dart
│   │   ├── repositories/
│   │   │   ├── event_repository.dart
│   │   │   ├── diary_repository.dart
│   │   │   └── user_repository.dart
│   │   └── router.dart               # shelf_router route definitions
│   ├── test/
│   └── pubspec.yaml
│
├── db/
│   └── migrations/                   # Canonical SQL migrations (dbmate)
│
├── docs/
│   ├── PRD.docx                      # Product Requirements Document
│   └── STITCH_PROMPT.md              # Google Stitch UI design prompt
│
├── scripts/
│   ├── setup.sh                      # One-shot dev environment setup
│   └── migrate.sh                    # Run dbmate migrations against Neon
│
└── README.md
```

---

## 🗄 Database Schema

The schema is managed via **plain SQL migration files** run by [dbmate](https://github.com/amacneil/dbmate). The Dart backend uses the [`postgres`](https://pub.dev/packages/postgres) package directly — no ORM.

### `001_create_users.sql`

```sql
CREATE TABLE users (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  device_id  TEXT NOT NULL UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

### `002_create_events.sql`

```sql
CREATE TYPE event_type AS ENUM (
  'PERSONAL', 'WORK', 'REMINDER', 'ONLINE_MEETING', 'BIRTHDAY', 'OTHER'
);

CREATE TABLE events (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id      UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  title        TEXT NOT NULL,
  type         event_type NOT NULL DEFAULT 'PERSONAL',
  start_at     TIMESTAMPTZ NOT NULL,
  end_at       TIMESTAMPTZ,
  location     TEXT,
  url          TEXT,
  notes        TEXT,
  is_important BOOLEAN NOT NULL DEFAULT FALSE,
  color        TEXT NOT NULL DEFAULT '#5B4FCF',
  emoji        TEXT,
  repeat_rule  TEXT,           -- iCal RRULE e.g. 'FREQ=WEEKLY;BYDAY=MO'
  deleted_at   TIMESTAMPTZ,   -- soft delete for sync
  created_at   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_events_user_start   ON events(user_id, start_at);
CREATE INDEX idx_events_user_updated ON events(user_id, updated_at);
```

### `003_create_diary_entries.sql`

```sql
CREATE TABLE diary_entries (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  date       DATE NOT NULL,
  body       TEXT NOT NULL DEFAULT '',
  mood       SMALLINT CHECK (mood BETWEEN 1 AND 5),
  deleted_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

  UNIQUE (user_id, date)
);

CREATE INDEX idx_diary_user_updated ON diary_entries(user_id, updated_at);
```

### `004_create_reminders.sql`

```sql
CREATE TABLE reminders (
  id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id         UUID NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  offset_minutes   INT NOT NULL,   -- minutes before event (0 = at event time)
  notification_id  INT NOT NULL    -- local notification ID for cancellation
);
```

### Dart Model (from `packages/daybook_shared`)

```dart
// packages/daybook_shared/lib/src/models/event.dart

enum EventType { personal, work, reminder, onlineMeeting, birthday, other }

class Event {
  final String id;
  final String userId;
  final String title;
  final EventType type;
  final DateTime startAt;
  final DateTime? endAt;
  final String? location;
  final String? url;
  final String? notes;
  final bool isImportant;
  final String color;
  final String? emoji;
  final String? repeatRule;
  final DateTime? deletedAt;
  final DateTime createdAt;
  final DateTime updatedAt;
  final List<Reminder> reminders;

  const Event({
    required this.id,
    required this.userId,
    required this.title,
    required this.type,
    required this.startAt,
    this.endAt,
    this.location,
    this.url,
    this.notes,
    this.isImportant = false,
    this.color = '#5B4FCF',
    this.emoji,
    this.repeatRule,
    this.deletedAt,
    required this.createdAt,
    required this.updatedAt,
    this.reminders = const [],
  });

  factory Event.fromJson(Map<String, dynamic> json) => /* ... */;
  Map<String, dynamic> toJson() => /* ... */;
}
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

| Tool | Version | Install |
|------|---------|---------|
| [Flutter SDK](https://docs.flutter.dev/get-started/install) | `>=3.22.0` | Includes Dart SDK |
| [Dart SDK](https://dart.dev/get-dart) | `>=3.5.0` | Required for workspaces & backend |
| [dbmate](https://github.com/amacneil/dbmate) | latest | Database migrations |
| A [Neon](https://neon.tech) account | — | Free tier works |
| Xcode | latest | iOS builds (macOS only) |
| Android Studio | latest | Android builds |

Verify your setup:

```bash
flutter doctor
dart --version
dbmate --version
```

---

### Clone & Install

```bash
# Clone the repository
git clone https://github.com/yourusername/daybook.git
cd daybook

# Install all workspace dependencies (app + api + shared package)
dart pub get

# Or install each individually
cd app && flutter pub get && cd ..
cd api  && dart pub get    && cd ..
cd packages/daybook_shared && dart pub get && cd ../..
```

---

### Environment Setup

#### Flutter App (`app/.env`)

Create a `.env` file in the `app/` directory:

```env
# Base URL of the Dart Shelf API (localhost for dev, your deployed URL for prod)
API_BASE_URL=http://localhost:8080

# How often the background sync runs (minutes)
SYNC_INTERVAL_MINUTES=15
```

> Uses the [flutter_dotenv](https://pub.dev/packages/flutter_dotenv) package. Add `.env` to `pubspec.yaml` assets.

#### Dart Shelf API (`api/.env`)

Create a `.env` file in the `api/` directory:

```env
# Neon PostgreSQL connection string
DATABASE_URL=postgresql://username:password@ep-xxx.us-east-2.aws.neon.tech/daybook?sslmode=require

# HTTP port the Shelf server listens on
PORT=8080

# Secret for signing device JWT tokens (use a long random string)
JWT_SECRET=your_super_secret_key_here

# Environment
DART_ENV=development
```

> Uses the [envied](https://pub.dev/packages/envied) package for type-safe env loading on the backend.

---

### Backend Setup (Neon + Dart Shelf)

1. **Create a Neon project** at [neon.tech](https://neon.tech) and copy your connection string into `api/.env`.

2. **Run database migrations** using dbmate:

```bash
# From the repo root
export DATABASE_URL="postgresql://..."   # or let dbmate read api/.env

dbmate --migrations-dir db/migrations up
```

3. **Verify the schema** in the Neon dashboard, or connect directly:

```bash
psql $DATABASE_URL -c "\dt"
```

4. **Start the Dart Shelf API server:**

```bash
cd api

# Development — with hot reload via webdev / dart run
dart run bin/server.dart

# Or using the helper script
../scripts/migrate.sh && dart run bin/server.dart
```

The API will be available at `http://localhost:8080`.

You can smoke-test it:

```bash
curl http://localhost:8080/health
# → {"status":"ok","version":"1.0.0"}
```

---

### Run the App

```bash
cd app

# List available devices
flutter devices

# Run on a connected device or emulator
flutter run

# Run on a specific device
flutter run -d <device-id>

# Run in release mode
flutter run --release
```

#### First Launch Flow
1. App opens to the **Onboarding screen** (first launch only)
2. User sets a **6-digit PIN**
3. App prompts to **enable biometrics** (optional)
4. User lands on the **Month Calendar** home screen

---

## 🔑 Environment Variables

| Variable | File | Description | Required |
|----------|------|-------------|----------|
| `API_BASE_URL` | `app/.env` | Dart Shelf API base URL | Yes |
| `SYNC_INTERVAL_MINUTES` | `app/.env` | Background sync frequency in minutes | No (default: 15) |
| `DATABASE_URL` | `api/.env` | Neon PostgreSQL connection string | Yes |
| `PORT` | `api/.env` | Shelf server port | No (default: 8080) |
| `JWT_SECRET` | `api/.env` | Secret for signing device tokens | Yes |
| `DART_ENV` | `api/.env` | `development` or `production` | No |

---

## 🌐 API Endpoints

The Dart Shelf API exposes the following REST endpoints. All routes (except `/health` and `/auth/register`) require a `Authorization: Bearer <device_jwt>` header.

### Auth

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/auth/register` | Register a device ID, receive a JWT |

### Events

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/events` | List events (with `?since=<iso-timestamp>` for delta sync) |
| `POST` | `/events` | Create a new event |
| `GET` | `/events/:id` | Get event by ID |
| `PUT` | `/events/:id` | Update event |
| `DELETE` | `/events/:id` | Soft-delete event |

### Diary Entries

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/diary` | List diary entries (with `?since=<iso-timestamp>`) |
| `POST` | `/diary` | Create or update diary entry for a date |
| `GET` | `/diary/:date` | Get entry for a specific date (`YYYY-MM-DD`) |
| `DELETE` | `/diary/:date` | Soft-delete diary entry |

### Sync

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/sync` | Delta push/pull — send local changes, receive remote changes since last sync |

### Health

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/health` | Server health check |

---

## 📡 Offline & Sync Strategy

DayBook is designed so that **offline is the default**, not a fallback.

### Write Path
```
User Action → Drift (SQLite) ← single source of truth for the UI
                    ↓
          Marked as "pending sync"
                    ↓
     Background sync sends to Dart Shelf API (when online)
```

### Sync Logic
- **Trigger:** App foreground + connectivity change + manual sync + scheduled (every 15 min)
- **Push:** Send all local records where `updatedAt > lastSyncTimestamp` to `POST /sync`
- **Pull:** Receive remote changes newer than `lastSyncTimestamp` in the same response
- **Conflict resolution:** Last-write-wins using `updatedAt`. The record with the most recent timestamp wins.
- **Deletes:** Soft-deleted (`deletedAt` set) records are synced and then hard-deleted locally after confirmation from server

### Sync Status States
| Status | Meaning |
|--------|---------|
| 🟢 **Synced** | All local changes are reflected in Neon |
| 🟡 **Pending** | Local changes exist that haven't been pushed yet |
| 🔴 **Offline** | No network — all changes saved locally and will sync when reconnected |

---

## 🔐 Security

DayBook keeps your data private without requiring any account.

### PIN Storage
- PIN is hashed using **bcrypt** with a salt factor of 12 (via the [`bcrypt`](https://pub.dev/packages/bcrypt) Dart package)
- Hash is stored exclusively in `flutter_secure_storage` (iOS Keychain / Android Keystore)
- The plaintext PIN is **never stored** and **never sent to any server**

### Biometrics
- Uses device-native biometric APIs via `local_auth`
- Biometric auth replaces PIN entry — it does not bypass it (same access level)
- Can be toggled off in Settings at any time

### Lockout Policy
| Failed Attempts | Lockout Duration |
|----------------|-----------------|
| 5 attempts | 30 seconds |
| 8 attempts | 2 minutes |
| 10+ attempts | 5 minutes |

### Device Identity
- Each device generates a **UUID device ID** on first launch
- This ID is registered with the Dart Shelf API to receive a JWT
- No email, password, or personal information is ever collected

### Privacy Mask
- Optional setting to show a blur overlay when the app is sent to the background
- Prevents content from appearing in the iOS/Android app switcher

---

## 🔔 Notifications

All notifications are **local** — they are scheduled on-device and fire without any network connection.

### Notification Types

| Type | Sound | Vibration | Bypasses Silent Mode |
|------|-------|-----------|----------------------|
| Regular reminder | Default | Standard | No |
| Important event alarm | Alarm tone | Strong | **Yes** |
| Daily digest | Soft chime | Light | No |

### Reminder Offsets Available
`At time of event` · `5 minutes before` · `15 minutes before` · `30 minutes before` · `1 hour before` · `1 day before`

### Notification Permissions
The app requests notification permissions during onboarding. On iOS, full notification permissions (including critical alerts for Important events) are requested. On Android 13+, the `POST_NOTIFICATIONS` permission is requested at runtime.

---

## 📲 Screens & Navigation

```
Lock Screen ──────────────────────────────────────────────┐
                                                           │ (after unlock)
┌──────────────────────────────────────────────────────────▼──┐
│                    Main App Shell                            │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
│  │ Calendar │  │  Agenda  │  │  Diary   │  │ Settings  │  │
│  │   Tab    │  │   Tab    │  │   Tab    │  │    Tab    │  │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └───────────┘  │
│       │             │             │                          │
│  Month View    Upcoming List  Diary List                     │
│  Week View                    Entry Editor                   │
│  Day View ──────────────────────────────────────────────┐   │
│                                                          │   │
│                                              Event Detail│   │
│                                              Add/Edit    │   │
│                                              Event       │   │
└──────────────────────────────────────────────────────────────┘
          │
     Search (accessible from Calendar & Agenda top bar)
```

| Screen | Route | Description |
|--------|-------|-------------|
| Lock Screen | `/lock` | PIN / biometric entry, shown on every launch |
| Onboarding | `/onboarding` | First-launch PIN setup (3 steps) |
| Month Calendar | `/` | Home screen with monthly grid |
| Day View | `/day/:date` | Diary-style timeline for a specific day |
| Week View | `/week/:date` | 7-day horizontal view |
| Agenda | `/agenda` | Upcoming events list |
| Add Event | `/event/new` | Event creation form (bottom sheet) |
| Edit Event | `/event/:id/edit` | Edit existing event |
| Event Detail | `/event/:id` | Read-only event view |
| Diary List | `/diary` | All diary entries by month |
| Diary Editor | `/diary/:date` | Write/edit diary entry for a day |
| Search | `/search` | Full-text search |
| Settings | `/settings` | App configuration |

---

## 📦 Build & Release

### Android

```bash
cd app

# Build APK (debug)
flutter build apk --debug

# Build APK (release)
flutter build apk --release

# Build App Bundle (recommended for Play Store)
flutter build appbundle --release
```

Output: `app/build/app/outputs/flutter-apk/app-release.apk`

### iOS

```bash
cd app

# Build for iOS (requires macOS + Xcode)
flutter build ios --release

# Open in Xcode for archiving and distribution
open ios/Runner.xcworkspace
```

### Dart Shelf API — Production

The Dart backend compiles to a self-contained native executable — no runtime needed on the server.

```bash
cd api

# Compile to native binary
dart compile exe bin/server.dart -o bin/daybook_api

# Run the compiled binary
./bin/daybook_api
```

You can deploy the binary to any Linux server or containerize it:

```dockerfile
# Dockerfile (example)
FROM dart:stable AS build
WORKDIR /app
COPY . .
RUN dart pub get
RUN dart compile exe bin/server.dart -o bin/daybook_api

FROM debian:stable-slim
WORKDIR /app
COPY --from=build /app/bin/daybook_api .
EXPOSE 8080
CMD ["./daybook_api"]
```

Deploy to any platform that runs Docker or a raw binary: **Fly.io**, **Railway**, **Render**, **VPS**, etc.

```bash
# Set environment variables on your host
DATABASE_URL=postgresql://...
JWT_SECRET=...
PORT=8080
```

---

## 🗺 Roadmap

### Phase 0 — Setup
- [ ] Dart monorepo with workspace `pubspec.yaml`
- [ ] `packages/daybook_shared` with models and enums
- [ ] Flutter project scaffolding with folder structure
- [ ] Drift local database setup
- [ ] SQL migrations via dbmate on Neon
- [ ] Dart Shelf API skeleton with health endpoint & device auth

### Phase 1 — Core (PIN Lock + Events)
- [ ] Onboarding flow (PIN setup)
- [ ] Lock screen (PIN entry + biometric)
- [ ] Events CRUD (local Drift)
- [ ] Local push notifications

### Phase 2 — Calendar Views
- [ ] Month view with event dots
- [ ] Day view (diary-style timeline)
- [ ] Week view
- [ ] Agenda view
- [ ] Tab navigation with GoRouter

### Phase 3 — Diary Feature
- [ ] Diary entry editor
- [ ] Mood selector
- [ ] Diary list view
- [ ] Calendar marks for diary days

### Phase 4 — Cloud Sync
- [ ] Dart Shelf sync API endpoints
- [ ] Drift ↔ Neon sync service
- [ ] Offline status banner
- [ ] Conflict resolution

### Phase 5 — Polish
- [ ] Settings screen
- [ ] Light / Dark / Auto theme
- [ ] Full-text search
- [ ] Data export (JSON / CSV)
- [ ] Animations & micro-interactions
- [ ] App icon & splash screen
- [ ] Compile Shelf API to binary & Docker image

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/your-feature-name`
3. **Commit** your changes: `git commit -m 'feat: add some feature'`
4. **Push** to the branch: `git push origin feature/your-feature-name`
5. **Open** a Pull Request

### Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/):

```
feat:     New feature
fix:      Bug fix
docs:     Documentation only
style:    Formatting, no logic change
refactor: Code refactor, no feature/fix
test:     Adding or updating tests
chore:    Build process, deps, tooling
```

### Code Style
- **Flutter & Dart (app + api + shared):** Follow [Effective Dart](https://dart.dev/guides/language/effective-dart); use `flutter_lints` in the app and `lints` in the API and shared packages
- **SQL:** All schema changes via dbmate migration files only — no manual edits in Neon dashboard
- **Formatting:** Run `dart format .` from the repo root before committing

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

<div align="center">

Built entirely with 💙 **Dart** — frontend, backend, and shared logic

*DayBook — Because every day deserves to be remembered.*

</div>