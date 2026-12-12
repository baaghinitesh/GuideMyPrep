# GUIDE MY PREP — REACT NATIVE CLI MOBILE APPLICATION ARCHITECTURE

> **Document ID:** `27_REACT_NATIVE_CLI_MOBILE_APP.md`  
> **Application Package:** `com.launchyourconcept.guidemyprep`  
> **Framework:** React Native CLI 0.88.1 / React 19.3.0  
> **Directory:** `/mobile-cli`  
> **Target Platforms:** Android (minSdkVersion 24, targetSdkVersion 35) & iOS  

---

## 1. Executive Summary & Design Inheritance
The Guide My Prep Mobile App is constructed with React Native CLI, adapting the proven UI layout and navigation ergonomics from the `OMDLeads` platform while tailoring all flows, assets, color tokens, and business logic to Guide My Prep' academic ecosystem.

### Key Architectural Characteristics
1. **Brand Identity & Color Tokens:** Deep Navy (`#0F224A`), Institutional Saffron (`#E36414`), Academic Gold (`#D4AF37`), Faculty Emerald (`#10B981`), Student Sapphire (`#2563EB`).
2. **Dual-Theme Support:** Obsidian Dark (`#070D18`) and Clean Alabaster Light (`#F8FAFC`).
3. **Institutional RBAC Auth Contract:** Authenticates against `POST /api/auth/login` supporting Email, Phone, or Custom IDs (`GuideMyPrep-STUDENT-001`, `GuideMyPrep-FACULTY-001`, `GuideMyPrep-ADMIN-001`) with password or date of birth.
4. **Four-Portal Unified Topology:** Seamless navigation across Student & Parent, Faculty, and Admin interfaces with instant role switching for authorized accounts.

---

## 2. Directory Structure (`mobile-cli/src`)

```
mobile-cli/
├── android/
│   └── app/
│       ├── build.gradle (namespace: com.launchyourconcept.guidemyprep, vector-icons fonts)
│       └── src/main/java/com/launchyourconcept/guidemyprep/
├── ios/
├── src/
│   ├── assets/
│   │   ├── images/ (Guide My Prep crest, full logo, fallback avatar, background photography)
│   │   └── icons/  (admin-icon, student-icon, teacher-icon)
│   ├── components/
│   │   └── common/ (CustomDialog, SearchFilterBar, TabScreenWrapper)
│   ├── constants/  (config.ts with demo credentials & API URLs)
│   ├── navigation/
│   │   ├── RootNavigator.tsx (Switching based on isAuthenticated & currentRole)
│   │   ├── AuthStack.tsx (PreLoginRoleSelection & LoginScreen)
│   │   ├── StudentNavigator.tsx (Bottom tabs: Portal, Schedule, DPPs, OMR Tests, Profile)
│   │   ├── FacultyNavigator.tsx (Bottom tabs: Schedule, Roll Call, Class Log, DPP Manager, Profile)
│   │   ├── AdminNavigator.tsx (Bottom tabs: Operations, Leads CRM, Batches, Directory, Profile)
│   │   └── navigationRef.ts (Top-level navigation service)
│   ├── redux/
│   │   ├── store.ts (Redux Toolkit with redux-persist & AsyncStorage)
│   │   ├── hooks.ts (Typed useAppDispatch & useAppSelector)
│   │   └── slices/authSlice.ts (Role persistence, loginSuccess, logout, switchRole)
│   ├── screens/
│   │   ├── Auth/
│   │   │   ├── PreLoginRoleSelectionScreen.tsx (OMD-style role selection with Guide My Prep tokens)
│   │   │   └── LoginScreen.tsx (Guide My Prep credential login + 1-tap demo testing)
│   │   ├── Student/
│   │   │   ├── StudentHomeScreen.tsx (Countdown banner, attendance %, OMR rank)
│   │   │   ├── StudentTimetableScreen.tsx (Mon-Sat shift schedule breakdown)
│   │   │   ├── StudentDPPScreen.tsx (Worksheet list & Cloudflare R2 download)
│   │   │   └── StudentTestsScreen.tsx (Percentiles, answer keys & OMR diagnostics)
│   │   ├── Faculty/
│   │   │   ├── FacultyHomeScreen.tsx (Daily shifts, assigned micro-batches)
│   │   │   ├── FacultyRollCallScreen.tsx (Digital roll-call with 1-click lock)
│   │   │   ├── FacultyClassLogScreen.tsx (Syllabus topic, homework & DPP notes)
│   │   │   └── FacultyDPPManagerScreen.tsx (Issue worksheets to batches)
│   │   ├── Admin/
│   │   │   ├── AdminHomeScreen.tsx (Executive pulse, KPI cards, revenue metrics)
│   │   │   ├── AdminCRMLeadScreen.tsx (Kanban admissions lead capture & convert)
│   │   │   ├── AdminBatchesScreen.tsx (Admin-configurable micro-batch capacity, default 25 seats)
│   │   │   └── AdminDirectoryScreen.tsx (Searchable student & faculty registry)
│   │   └── Common/
│   │       ├── ProfileScreen.tsx (Role switcher, user details, institutional links, sign out)
│   │       ├── NotificationsScreen.tsx (Academic announcements & circulars)
│   │       ├── AboutUsScreen.tsx (Guide My Prep history, vision & 4 pillars)
│   │       ├── ContactUsScreen.tsx (Behala Chowrasta campus near National Gems School phone & email)
│   │       ├── TermsConditionsScreen.tsx (Academic code of conduct)
│   │       └── HelpScreen.tsx (Parent & student FAQ desk)
│   ├── services/
│   │   ├── api.ts (Axios client with Android 10.0.2.2 fallback & auto-logout)
│   │   └── authService.ts (login, getCurrentUser, logout)
│   ├── theme/
│   │   └── colors.ts (Semantic dual-theme tokens)
│   └── types/
│       └── index.ts (TypeScript interface contracts)
└── App.tsx (Root Redux Provider, PersistGate, SafeAreaProvider, RootNavigator)
```

---

## 3. Demo Credentials Reference

| Role | Identifier | Password | Description |
|---|---|---|---|
| **Master Admin** | `admin@guidemyprep.com` | `[REDACTED — CONFIGURED VIA ENV]` | Full unrestricted executive operations |
| **Senior Faculty** | `nitesh.jha@guidemyprep.edu.in` | `[REDACTED — CONFIGURED VIA ENV]` | Roll-call, teaching logs & DPP worksheets |
| **Student & Parent** | `rahul.sen@student.guidemyprep.edu.in` | `[REDACTED — CONFIGURED VIA ENV]` | Timetable, attendance, OMR diagnostics & fee ledger |
| **Counselor** | `counselor@guidemyprep.edu.in` | `[REDACTED — CONFIGURED VIA ENV]` | Inbound CRM inquiries & applicant pipeline |

---

## 4. Verification & Validation
- **TypeScript Verification:** `npx tsc --noEmit` passed with 0 errors.
- **Line Count Mandate:** All files are strictly `< 1,000 lines`.
- **Assets:** High-resolution Guide My Prep logos, crests, and classroom photography mapped to React Native Image assets.

---

## 5. Native Android Build & Network Troubleshooting Guide

### 5.1 Clang++ C++ Compilation OOM Resolution
React Native 0.88 with C++20 and Folly templates can exhaust memory during `react-native-screens` C++ compilation on Windows. The following settings are applied:
1. **Target 64-Bit Architectures (`android/gradle.properties`):**
   ```properties
   reactNativeArchitectures=arm64-v8a,x86_64
   org.gradle.jvmargs=-Xmx4096m -XX:MaxMetaspaceSize=1024m
   org.gradle.workers.max=2
   ```
2. **Cap Parallel Clang Processes (`android/app/build.gradle`):**
   ```gradle
   defaultConfig {
       externalNativeBuild {
           cmake {
               arguments "-DCMAKE_BUILD_PARALLEL_LEVEL=2"
           }
       }
   }
   ```

### 5.2 Android Cleartext & Localhost Communication
1. **Cleartext Enabled (`android/app/src/main/AndroidManifest.xml`):**
   `android:usesCleartextTraffic="true"` is enabled directly on `<application>` to permit communication with local HTTP backend endpoints.
2. **Smart Server Detection (`src/services/serverDetection.ts`):**
   Automatically negotiates between `http://10.0.2.2:5000` (Android emulator) and `http://localhost:5000` (adb reverse / physical device) with silent non-blocking health checks.
3. **Running the Local Backend:**
   Ensure the Express backend is running on port 5000 (`npm run server` or `npm run dev`).
   For Android emulator, run `adb reverse tcp:5000 tcp:5000` to mirror host port 5000.


