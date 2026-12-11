# ParQ Driver App — Developer Handover Document

> **Repository Overview:**
> **`ParQ_Driver/`** (package: `parq_driver`, Android ID: `com.parq.driver`) is the **main and only active Flutter application** in this repository. *(The legacy `ParQ/` prototype folder has been removed.)*

---

## 1. Repository & Workspace Structure

```text
ParQapp/
├── ParQ_Driver/                  # Main Active Flutter Driver Application
│   ├── lib/                      # Application source code (core + feature modules)
│   ├── assets/                   # Images, icons, logos, and background videos (.mp4)
│   ├── android/                  # Android native project (com.parq.driver)
│   ├── ios/                      # iOS native project
│   ├── web/, windows/, macos/, linux/  # Additional Flutter platform scaffolds
│   ├── supabase/                 # Supabase CLI config & incremental SQL migrations
│   ├── test/                     # Widget tests (map_screen_test.dart)
│   ├── .env.example.json         # Template for dual-Supabase --dart-define-from-file
│   ├── pubspec.yaml              # Dependencies & asset configuration
│   └── supabase_schema.sql       # Driver database SQL schema reference
│
├── supabase/                     # Root Supabase config & full reset schema
│   ├── config.toml
│   └── schema_reset.sql          # Full reset + seed script for ParQ_App_Driver
│
├── README.md                     # Quick-start repository readme
└── HANDOVER.md                   # This handover document
```

---

## 2. Tech Stack & Dependencies

Defined in `ParQ_Driver/pubspec.yaml`:

- **Framework & SDK:** Flutter (Material 3 Dark Theme, `Outfit` typography via `google_fonts: ^8.2.1`), Dart SDK `^3.11.0`
- **State Management:** `flutter_riverpod: ^2.5.1`
- **Routing & Navigation:** `go_router: ^13.2.0` (`ShellRoute` + custom `WavyBottomNavBar`)
- **Backend (BaaS):** `supabase_flutter: ^2.17.2` (PostgreSQL, Auth, Realtime, Storage)
- **Maps & Location:**
  - `flutter_map: ^8.3.2` + `latlong2: ^0.10.1` (renders CartoDB Dark Matter raster tiles in `MapScreen`)
  - `geolocator: ^11.0.0` (GPS location & geodesic distance calculation)
  - `url_launcher: ^6.3.0` (launches external Google Maps / `geo:` turn-by-turn directions)
  - *Note:* `google_maps_flutter: ^2.5.3` is declared in `pubspec.yaml` but is currently unused by `MapScreen`.
- **Media, QR & UI:**
  - `video_player: ^2.8.2` (looping background videos on Auth & Vehicle onboarding screens)
  - `image_picker: ^1.2.4` (capture/upload vehicle & KYC documents)
  - `qr_flutter: ^4.1.0` (generates QR gate entry passes on `TicketScreen`)
  - `cached_network_image: ^3.3.1`, `shimmer: ^3.0.0`, `font_awesome_flutter: ^10.7.0`, `cupertino_icons: ^1.0.8`
- **Storage & Tooling:** `flutter_secure_storage: ^9.0.0`, `flutter_lints: ^6.0.0`, `flutter_launcher_icons: ^0.13.1`
- **Native Build Configuration:**
  - **Android:** Gradle Kotlin DSL (`android/app/build.gradle.kts`), `namespace = "com.parq.driver"`, `applicationId = "com.parq.driver"`, Java 17, permissions for `INTERNET`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `CAMERA`, `READ_EXTERNAL_STORAGE` (maxSdk 32), `READ_MEDIA_IMAGES`.
  - **iOS:** `ios/Runner/Info.plist` includes usage descriptions for location, camera, and photo library.

---

## 3. Architecture & Dual-Supabase Backend

`ParQ_Driver/lib/` follows a feature-first Clean Architecture structure:

```text
ParQ_Driver/lib/
├── main.dart                     # Initializes SupabaseConfig & ProviderScope
├── app.dart                      # ParQApp (MaterialApp.router with AppTheme.darkTheme)
├── routers.dart                  # AppRoutes & AppRouter (GoRouter configuration)
├── core/
│   ├── config/
│   │   ├── dev_config.dart       # DevConfig.bypassLoginForTesting flag + mock test user/vehicle
│   │   └── supabase_config.dart  # Dual Supabase client initialization
│   ├── constants/colors.dart     # AppColors palette
│   ├── services/location_service.dart # Geolocator wrapper + Pune fallback + ETA calculation
│   ├── theme/app_theme.dart      # Material 3 Dark Theme + GoogleFonts.outfitTextTheme
│   └── widgets/
│       ├── main_layout.dart      # Shell scaffold wrapping tabs with WavyBottomNavBar
│       └── wavy_bottom_nav_bar.dart # Custom animated glassmorphic bottom nav bar
└── features/
    ├── auth/                     # Login, Signup, OTP, Car/KYC Onboarding
    ├── bookings/                 # Book Now, Checkout, Digital QR Ticket, My Bookings
    ├── home/                     # Parking Discovery, Search, Filters, Parking Details
    ├── host_listing/             # 4-step Host Parking Space Listing Wizard
    ├── map/                      # Live Map, Route Polyline & Drive Simulation
    ├── notifications/            # In-app Notifications Feed
    ├── profile/                  # Profile, Settings, Email/Password, Support, Legal, Feedback
    ├── saved_parking/            # Bookmarked Parking Spots
    ├── scanner/                  # QR Gate Scanner UI
    ├── splash/                   # Legacy WelcomeScreen (unused in active router)
    └── welcome_screen/           # Legacy DriverAndUserWelcomeScreen (unused in active router)
```

### Dual-Supabase Design (`SupabaseConfig`)

The app connects to **two separate Supabase projects** simultaneously (`ParQ_Driver/lib/core/config/supabase_config.dart`):

1. **Driver & App Database (`SupabaseConfig.driverClient` / `SupabaseConfig.client`)**
   - Configured via `DRIVER_SUPABASE_URL` and `DRIVER_SUPABASE_ANON_KEY`.
   - Manages Driver Auth, `profiles`, `vehicles`, `saved_parkings`, `bookings`, `notifications`, `feedback`, `host_listings`, and the `driver-documents` Storage bucket.
2. **Parking Details Database (`SupabaseConfig.parkingClient`)**
   - Configured via `PARKING_SUPABASE_URL` and `PARKING_SUPABASE_ANON_KEY`.
   - Read-only connection to the **ParQ Admin Panel** database (`authorities`, `authority_prices`, `authority_media`).
   - Subscribes to Supabase Realtime channel `public:authorities_realtime` (`authorities` and `authority_prices` tables) so spot additions/price updates reflect automatically.
   - **Automatic Fallback:** If `PARKING_SUPABASE_URL` or `PARKING_SUPABASE_ANON_KEY` is missing/empty, `parkingDataSourceProvider` automatically falls back to `MockParkingBackendDataSource` (7 Pune parking spots in memory).

### Database Schema & Storage

Schema files in the repo:
- `supabase/schema_reset.sql` — Full drop/recreate + seed script for `ParQ_App_Driver` (`wjgkarxebounzbftfvpd`).
- `ParQ_Driver/supabase_schema.sql` — Schema + storage policies.
- `ParQ_Driver/supabase/migrations/` — `20260927171849_init_schema.sql` and `20261029_add_driver_documents_and_vehicle_photo.sql`.

**Tables (Driver DB):**
- `public.profiles` — Linked to `auth.users(id)` via `on_auth_user_created` trigger (`handle_new_user()`). Stores `email`, `full_name`, `phone_number`, `role` (`driver`/`authority`/`host`), `driving_license_number`, `driving_license_url`, `id_document_type` (`Aadhaar`/`PAN`), `id_document_number`, `id_document_url`, `verification_status` (`pending`/`verified`/`rejected`).
- `public.vehicles` — `user_id`, `vehicle_type`, `license_plate`, `brand`, `model`, `color`, `vehicle_photo_url`, `is_verified`, `is_default`.
- `public.parking_spots` — Local/seed table (`spot-1`..`spot-6` in `schema_reset.sql`); note that live discovery reads from `parkingClient`'s `authorities` table when connected.
- `public.saved_parkings` — Bookmark join table (`user_id`, `parking_spot_id`, unique constraint).
- `public.bookings` — `user_id`, `parking_spot_id`, `parking_spot_name`, `parking_spot_address`, `vehicle_id`, `vehicle_license_plate`, `booking_code`, `start_time`, `end_time`, `duration_hours`, `total_amount`, `status` (`active`/`completed`/`cancelled`), `payment_method`, `payment_status`, `qr_code_data`.
- `public.notifications` — `user_id`, `title`, `message`, `type` (`booking`/`gateAlert`/`promo`/`general`), `is_read`, `action_route`.
- `public.feedback` — App ratings & feedback submissions.
- `public.host_listings` — Private parking space listings submitted by hosts.
- **Storage Bucket:** `driver-documents` (public read, authenticated upload/update) stores vehicle number-plate photos, driving licence photos, and Aadhaar/PAN images under `<userId>/<timestamp>_<filename>`.

---

## 4. Environment Setup & Running Locally

### Prerequisites
- Flutter SDK (Dart `^3.11.0`)
- Android Studio / Xcode (for mobile builds)
- Credentials for both Supabase projects (Driver DB and Parking Admin DB)

### Setup Steps

```bash
cd ParQ_Driver

# 1. Create environment file from template
cp .env.example.json .env.json
```

Fill in `ParQ_Driver/.env.json`:
```json
{
  "DRIVER_SUPABASE_URL": "https://your-driver-project.supabase.co",
  "DRIVER_SUPABASE_ANON_KEY": "your-driver-supabase-anon-key",
  "PARKING_SUPABASE_URL": "https://your-parking-project.supabase.co",
  "PARKING_SUPABASE_ANON_KEY": "your-parking-supabase-anon-key"
}
```

```bash
# 2. Install packages
flutter pub get

# 3. Run the app with environment defines
flutter run --dart-define-from-file=.env.json

# 4. Run static analysis & tests
flutter analyze
flutter test
```

> **Tip (`DevConfig`):** `ParQ_Driver/lib/core/config/dev_config.dart` contains `DevConfig.bypassLoginForTesting` (currently `false`), along with `DevConfig.testUser` and `DevConfig.testVehicle` for local UI testing without logging in.

---

## 5. Features Breakdown

### 5.1 Authentication & Driver KYC Onboarding (`features/auth/`)
- **Phone OTP Login & Sign Up:** Validates 10-digit Indian (`+91`) phone numbers, requests OTP via `Supabase.auth.signInWithOtp`, and verifies 6-digit PINs on `OtpVerificationScreen` with a 30-second resend timer.
- **SMS-Disabled Dev Fallback (`AuthRepository.verifyPhoneOtp`):** If Supabase SMS provider is disabled (`unsupported phone provider` / `phone_provider_disabled`), `sendPhoneOtp` returns `true` and `verifyPhoneOtp` accepts any 6-digit code, calling RPC `sync_driver_phone_user` and signing in/up with `driver_<digits>@parq.app`.
- **Email/Password Auth & Account Management:** `AuthRepository` also supports email/password login, signup, password reset (`resetPasswordForEmail`), email updates, and password updates.
- **Vehicle & KYC Onboarding (`CarDetailsScreen`):**
  - Toggle between `Car` and `Bike` with curated Indian automobile brand/model dropdowns (Maruti Suzuki, Hyundai, Tata, Mahindra, Toyota, Kia, etc., plus `Other` custom input).
  - Upload vehicle photo showing number plate, Driving Licence photo, and Aadhaar or PAN photo via `image_picker`.
  - `AuthController.completeDriverRegistration` uploads images to `driver-documents`, inserts into `vehicles`, and updates `profiles`.

### 5.2 Parking Discovery & Details (`features/home/`)
- **Geolocation (`LocationService`):** Requests GPS permission via `geolocator`; falls back gracefully to `18.5626, 73.9168` (`Somatane Phata, Pune`) if denied or timed out. Computes geodesic distances (`km`) and estimated driving minutes (assuming 25 km/h urban speed).
- **Home Screen (`HomeScreen`):**
  - Displays current location, weather notice banner, search bar, and filter modal (`All`, `Car`, `Two-Wheelers`, `Covered`, `EV Charging`).
  - Default nearby proximity radius is `15.0 km` when browsing without a search query; searching queries `authorities` across name, address, locality, city, and landmark.
  - Supports multi-tier vehicle pricing (`ParkingPriceTier`: e.g., separate Two-Wheeler and Car hourly/daily rates).
  - Real-time updates via `watchParkingUpdates()`.
- **Parking Details (`ParkingDetailsScreen`):**
  - Collapsible `SliverAppBar` image gallery, verification badge, capacity breakdown (Car vs Two-Wheeler slots), pricing tiers, facilities chips, operating hours, rules/restrictions, operator info (contact shown only if `show_contact_publicly == true`), bookmark toggle, and external Google Maps/`geo:` directions button.

### 5.3 Interactive Map & Navigation (`features/map/`)
- **`MapScreen`:**
  - Uses `flutter_map` with CartoDB Dark Matter tiles (`https://{s}.basemaps.cartocdn.com/rastertiles/dark_all/{z}/{x}/{y}.png`).
  - Renders nearby parking markers (`P`), destination marker, pulsing driver vehicle puck, and glowing cyan route polyline.
  - Supports live GPS tracking (`Geolocator.getPositionStream`) as well as a toggleable drive simulation mode, auto-follow/recenter camera, zoom `+`/`-`, speed badge, maneuver banner, ETA/distance card, and direct **"Get Parking Ticket"** CTA.

### 5.4 Booking, Checkout & Digital QR Pass (`features/bookings/`)
- **`BookNowScreen`:** Select arrival date (Today, Tomorrow, +2 Days, Weekend), arrival hour/minute/AM-PM, and parking duration. Computes subtotal + 18% GST into `BookingDraft` (`currentBookingDraftProvider`).
- **`CheckoutScreen`:** Select payment method (`UPI` with Google Pay/PhonePe/Paytm options, `Credit / Debit Card`, `Net Banking`, `ParQ Fastag Wallet`). Calls `BookingController.confirmBooking`, saves to `bookings` table (with local fallback list), updates `confirmedBookingProvider`, and dispatches an in-app notification.
- **`TicketScreen`:** Renders a digital parking pass with QR code (`qr_flutter`) encoding JSON (`booking_code`, `spot_id`, `spot_name`, `user_id`, `end_time`), vehicle plate, duration, and gate instructions.
- **`MyBookingsScreen`:** Lists driver bookings filtered by Upcoming (`active`) vs Past (`completed`/`cancelled`), with booking cancellation support.

### 5.5 Saved Parking, Notifications, Profile, Host Wizard & QR Scanner
- **Saved Parking (`features/saved_parking/`):** Shows bookmarked spots synced with `public.saved_parkings`.
- **Notifications (`features/notifications/`):** Loads from `public.notifications` (or shows welcome notice), supports unread badge count, mark read/all read, delete, and clear all.
- **Profile & Settings (`features/profile/`):** `ProfileLayoutScreen` features a left floating icon rail switching between:
  1. `ProfileContent` (driver details, KYC verification status, registered vehicles)
  2. `AboutUsContent`
  3. `SupportContent`
  4. `SettingsContent` (location permission toggle, change email/password flows, legal docs from `parq_legal_documents.dart`)
  5. `FeedbackContent` (feedback submission form)
  6. `HelpContent` (FAQ / help guide)
  7. Logout confirmation dialog (`authControllerProvider.notifier.logout()`)
- **Host Listing Wizard (`features/host_listing/`):** 4-step wizard (`Authority` → `Parking` → `Device` → `Payment`) with custom widgets (`DropletShimmerButton`, `GlassmorphicDropdownSheet`).
- **QR Scanner (`features/scanner/`):** Animated scan-line UI for scanning entry/exit QR codes against active bookings and triggering a gate-open modal + notification.

---

## 6. Complete Pages & Routes Map (`ParQ_Driver/lib/routers.dart`)

`AppRouter` starts at `initialLocation: AppRoutes.login` (`/login`).

### Standalone Routes

| Route Constant | Path | Screen Widget | File Path | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `AppRoutes.welcome` | `/` | `DriverLoginScreen` | `features/auth/presentation/screens/driver_login_screen.dart` | Alias to Driver Login |
| `AppRoutes.login` | `/login` | `DriverLoginScreen` | `features/auth/presentation/screens/driver_login_screen.dart` | Initial launch screen; phone OTP login |
| `AppRoutes.driverLogin` | `/driver-login` | `DriverLoginScreen` | `features/auth/presentation/screens/driver_login_screen.dart` | Alias to Driver Login |
| `AppRoutes.signup` | `/signup` | `DriverSignupScreen` | `features/auth/presentation/screens/driver_signup_screen.dart` | Driver registration (full name, phone, terms) |
| `AppRoutes.otpVerification` | `/otp-verification` | `OtpVerificationScreen` | `features/auth/presentation/screens/otp_verification_screen.dart` | 6-digit OTP verification (`extra` map args) |
| `AppRoutes.carDetails` | `/car-details` | `CarDetailsScreen` | `features/auth/presentation/screens/car_details_screen.dart` | Vehicle details + DL & Aadhaar/PAN KYC upload |
| `AppRoutes.parkingDetails` | `/parking-details` | `ParkingDetailsScreen` | `features/home/presentation/screens/parking_details_screen.dart` | Full parking facility details & directions |
| `AppRoutes.bookNow` | `/book-now` | `BookNowScreen` | `features/bookings/presentation/screens/book_now_screen.dart` | Date, arrival time & duration selector |
| `AppRoutes.checkout` | `/checkout` | `CheckoutScreen` | `features/bookings/presentation/screens/checkout_screen.dart` | Payment method selection & confirmation |
| `AppRoutes.ticket` | `/ticket` | `TicketScreen` | `features/bookings/presentation/screens/ticket_screen.dart` | Confirmed QR entry pass |
| `AppRoutes.bookings` | `/bookings` | `MyBookingsScreen` | `features/bookings/presentation/screens/my_bookings_screen.dart` | Active, completed & cancelled bookings |
| `AppRoutes.qrScan` | `/qr-scan` | `QrScannerScreen` | `features/scanner/presentation/screens/qr_scanner_screen.dart` | Gate QR scanner modal flow |
| `AppRoutes.hostListing` | `/host-listing` | `HostListingWizardScreen` | `features/host_listing/presentation/screens/host_listing_wizard_screen.dart` | 4-step host space listing wizard |

### `ShellRoute` Pages (Wrapped in `MainLayout` + `WavyBottomNavBar`)

| Route Constant | Path | Screen Widget | File Path | Nav Tab Index |
| :--- | :--- | :--- | :--- | :--- |
| `AppRoutes.home` | `/home` | `HomeScreen` | `features/home/presentation/screens/home_screen.dart` | `0` (Home) |
| `AppRoutes.map` | `/map` | `MapScreen` | `features/map/presentation/screens/map_screen.dart` | `1` (Map) |
| `AppRoutes.savedParking` | `/saved-parking` | `SavedParkingScreen` | `features/saved_parking/presentation/screens/saved_parking_screen.dart` | `2` (Saved) |
| `AppRoutes.profile` | `/profile` | `ProfileLayoutScreen` | `features/profile/presentation/screens/profile_layout_screen.dart` | `3` (Profile) |
| `AppRoutes.notifications` | `/notifications` | `NotificationScreen` | `features/notifications/presentation/screens/notification_screen.dart` | Inside Shell (defaults index to `0`) |

### Unwired / Legacy Screens Present in `ParQ_Driver/lib/features/`
- `WelcomeScreen` (`features/splash/presentation/screens/welcome_screen.dart`) — Splash screen with 2s redirect to `/login`; not currently bound to `/` in `AppRouter`.
- `DriverAndUserWelcomeScreen` (`features/welcome_screen/DriverAndUserWelcomeScreen.dart`) — Legacy role-selection welcome screen; not currently bound in `AppRouter`.

---

## 7. Known Gaps, Simulated Flows & Next Steps for Incoming Developer

1. **Phone OTP SMS Provider & RPC (`AuthRepository`):**
   - Phone OTP relies on Supabase SMS configuration. When disabled, it falls back to accepting any 6-digit code and invoking RPC `sync_driver_phone_user` (ensure this RPC exists in the target Supabase DB, or configure Twilio/MSG91 in Supabase Auth before production).
2. **Payment Gateway (`CheckoutScreen`):**
   - Payment selection is currently UI-only; clicking Pay directly creates an active booking with `payment_status: 'completed'`. Integrate Razorpay/Stripe/UPI SDK + server-side webhook verification before production.
3. **QR Scanner (`QrScannerScreen`):**
   - Currently uses a simulated scan delay and checks in-memory/loaded active bookings rather than live camera barcode decoding (add e.g. `mobile_scanner` for real QR scanning).
4. **Database Persistence Gaps (`FeedbackContent` & `HostListingWizardScreen`):**
   - Database tables `public.feedback` and `public.host_listings` already exist in `supabase/schema_reset.sql`, but `FeedbackContent` and `HostListingWizardScreen` currently simulate submission locally without inserting rows into Supabase.
5. **Booking vs. Discovery-Only Alignment:**
   - `ParkingSpot` and `ParkingDetailsScreen` note alignment with the Parking Discovery MVP, while `bookings/` routes (`/book-now`, `/checkout`, `/ticket`, `/bookings`) are still wired from `MapScreen` and `MyBookingsScreen`. Also note `BookingRepository` maintains an in-memory fallback `_localBookings` list (with a seeded `book-init-1` entry) when Supabase returns empty or fails.
6. **Bottom Navigation vs. `ShellRoute` Mismatch:**
   - `AppRouter` places 5 routes in `ShellRoute`, while `WavyBottomNavBar` / `MainLayout` only defines 4 tabs (Home, Map, Saved, Profile). Also, `MyBookingsScreen`, `SavedParkingScreen`, `NotificationScreen`, `ProfileLayoutScreen`, and `QrScannerScreen` still contain local `_currentIndex` fields or imports of `WavyBottomNavBar` from earlier layouts.
7. **Android Release Signing & Unused Dependencies:**
   - `ParQ_Driver/android/app/build.gradle.kts` currently uses `signingConfig = signingConfigs.getByName("debug")` for `release` builds (`TODO` in file). Configure a real keystore before Play Store release.
   - `google_maps_flutter` is listed in `pubspec.yaml` while `MapScreen` uses `flutter_map`; remove unused dependencies if not needed to reduce binary size.
8. **Automated Testing:**
   - Only `ParQ_Driver/test/map_screen_test.dart` exists right now (widget test for `MapScreen`). Expanding unit tests for `AuthRepository`, `ParkingRepository`, `BookingRepository`, and controllers is recommended.
