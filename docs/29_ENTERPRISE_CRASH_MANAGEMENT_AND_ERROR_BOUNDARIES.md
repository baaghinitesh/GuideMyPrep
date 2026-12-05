# 🛡️ 29. Enterprise Crash Management & Error Boundaries

---

## 1. Overview & Resiliency Architecture

In enterprise institutional applications, an unexpected JavaScript runtime error or failed API request in an isolated component (e.g. an OMR scanner graph or a timetable slot matrix) must **never** crash the entire application or lock administrators out of their operational console.

The **Guide My Prep Enterprise Crash Management System** provides multi-tiered protection:

```mermaid
flowchart TD
    A["Runtime Exception / Unhandled Promise"] --> B{"Error Scope"}
    B -- "Feature / Tab Level" --> C["Granular ErrorBoundary (resetKeys)"]
    C --> C1["Render Fallback Card in Feature Area"]
    C --> C2["Sidebar & Navigation Remain 100% Functional"]
    B -- "Page / App Level" --> D["Root Next.js error.tsx"]
    D --> D1["Render Guide My Prep Crest Error Screen with Transition-Safe Retry"]
    B -- "Layout / HTML Level" --> E["Emergency global-error.tsx"]
    E --> E1["Stand-Alone Clean HTML Fallback"]
    A --> F["AppCrashReporter In-Memory Ring Buffer"]
    F --> F1["window.__GUIDE_MY_PREP_DIAGNOSTICS__ (25-event log)"]
```

---

## 2. Granular React Error Boundary (`ErrorBoundary.tsx`)

Located in [`next-client/components/ui/ErrorBoundary.tsx`](https://guidemyprep.com), this class component isolates faults to individual workspace tabs and widgets:

### Key Capabilities
* **`resetKeys` Automatic Recovery:** Whenever the user changes the active tab (`resetKeys={[activeTab]}`), the error boundary automatically clears the error state and attempts to render the new tab without requiring a page reload.
* **Controlled Retry Mechanism:** A "Try Again" button allows users to retry rendering the specific widget.
* **Diagnostic Drawer:** An expandable technical diagnostics drawer displays the component stack trace and error message in dark monospace code format for administrative debugging.
* **Zero Emojis:** Strictly Lucide vector icons (`AlertTriangle`, `RotateCcw`, `Terminal`).

```tsx
<ErrorBoundary fallbackTitle="Timetable Matrix Error" resetKeys={[activeTab]}>
  <div key={activeTab} className="tab-content-enter">
    {activeTab === 'batches' && <BatchesTab ... />}
  </div>
</ErrorBoundary>
```

---

## 3. Root Next.js Route Boundary (`app/error.tsx`)

Located in [`next-client/app/error.tsx`](https://guidemyprep.com), this component handles uncaught route-level exceptions:

* **Transition-Safe Reset:** Wraps `reset()` inside React 19 / Next.js `startTransition()` to prevent rapid reset loop crashes:
  ```tsx
  const handleReset = () => {
    startTransition(() => {
      reset();
    });
  };
  ```
* **Official Guide My Prep Crest Presentation:** Displays the institutional gold crest, high-contrast headline, explanation, and action buttons ("Attempt Recovery", "Return to Home", "Console Diagnostics").
* **Incident Digest:** Formulates a formatted incident report containing timestamp, URL, and sanitized stack trace ready for copy-pasting to technical support.

---

## 4. Emergency Root Layout Handler (`app/global-error.tsx`)

Located in [`next-client/app/global-error.tsx`](https://guidemyprep.com), this emergency component activates if the root `layout.tsx` itself fails. It renders its own `<html>` and `<body>` tags with inline styling independent of any CSS bundle dependencies.

---

## 5. Client Crash Telemetry & Ring Buffer (`AppCrashReporter.tsx`)

Located in [`next-client/components/ui/AppCrashReporter.tsx`](https://guidemyprep.com), this background listener captures runtime telemetry:

* **Event Listeners:** Attaches global `window.onerror` and `window.onunhandledrejection` listeners.
* **Ring Buffer:** Stores the last 25 runtime incidents in an in-memory ring buffer.
* **Diagnostic Access:** Exposed via `window.__GUIDE_MY_PREP_DIAGNOSTICS__` in browser developer tools:
  * `window.__GUIDE_MY_PREP_DIAGNOSTICS__.getLogs()`: Returns array of recent incidents.
  * `window.__GUIDE_MY_PREP_DIAGNOSTICS__.clear()`: Clears the in-memory buffer.
  * `window.__GUIDE_MY_PREP_DIAGNOSTICS__.export()`: Downloads a JSON diagnostic dump.

