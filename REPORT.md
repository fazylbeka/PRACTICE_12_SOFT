# Practice Work #12: Comparing Code-Based and Low-Code Solutions

- **Course:** Software Engineering (CSCI2208)
- **Topic:** Smart Campus Room Availability Checker
- **Student:** Fazylbek Assylzat
- **Student ID:** 24B032095
- **Class Day & Time:** Friday, 14:00–17:00 (attending with professor's permission)
- **Repository:** https://github.com/fazylbeka/PRACTICE_12_SOFT
- **Low-Code Live Demo (Appsmith):** https://app.appsmith.com/app/untitled-application-1/page1-6b0994184ce5cf7b3bb349cb

---

## 1. Baseline & Shared Contract (Tasks #01–#02)

### Frozen Baseline (`v1.0`)
- **Initial Prototype:** Built in Bolt.new (`01_baseline.png`) with simulated current time `09:00` and three fixed bookings:
  - `10:00 – 11:00`
  - `12:00 – 13:00`
  - `15:00 – 16:00`
- **Baseline Gap Analysis:** The initial prototype lacked explicit duration boundary checks (`1–120` min, AC2) and a room-blocking toggle (AC4). To ensure a fair comparison, the existing bookings and simulated current time (`09:00`) were frozen and ported identically to both the Code-based (`index.html`) and Low-code (`Appsmith`) implementations.

### User Story
> As a student, I want to check whether a campus room is available for a chosen future start time and duration so that I receive a clear `Available` or `Unavailable` decision and reason without modifying existing bookings.

### Input / Output Contract
- **Inputs:**
  - `startTime` (string in `HH:MM` format)
  - `durationMinutes` (numeric duration in minutes)
  - `isBlocked` (boolean room-status flag)
  - `existingBookings` (immutable list of scheduled intervals)
- **Outputs:**
  - `decision` (`Available` | `Unavailable` | `Error`)
  - `reasonCode` (`AVAILABLE` | `BOOKING_OVERLAP` | `ROOM_BLOCKED` | `PAST_START_TIME` | `INVALID_DURATION` | `INVALID_TIME`)
  - `message` (human-readable explanation)

### Shared Acceptance Criteria (AC1–AC6)
- **AC1:** Start time must be strictly in the future (`startTime > 09:00`).
- **AC2:** Duration must be greater than `0` and at most `120` minutes (`1 <= duration <= 120`).
- **AC3:** Intervals overlapping with any existing booking (`reqStart < bookingEnd && reqEnd > bookingStart`) return `Unavailable`. Adjacent intervals (e.g., `11:00–12:00`) are allowed and return `Available`.
- **AC4:** A blocked room (`isBlocked === true`) returns `Unavailable` regardless of the requested time interval.
- **AC5:** The system displays a clear decision and reason without mutating `existingBookings`.
- **AC6:** Invalid inputs receive understandable validation feedback.

---

## 2. Implementation Summary (Tasks #03–#04)

### Code-Based Implementation (`index.html`)
- **Architecture:** Separated deterministic pure rule evaluation (`checkRoomAvailability`) from DOM presentation logic.
- **Immutability:** Existing bookings are wrapped in `Object.freeze()` to guarantee read-only behavior during checks.
- **Verification:** Includes an embedded automated acceptance test runner executing `T1–T8` (`02_code_based_tests.png`).

### Low-Code Implementation (`Appsmith`)
- **UI Components:** Assembled visually using `StartTimeInput`, `DurationInput`, `BlockedSwitch`, `CheckButton`, and `ResultText`.
- **Workflow & Logic:** Implemented deterministic rule checks inside `JSObject1.checkAvailability()` bound to `CheckButton.onClick` (`03_low_code_appsmith.png`).
- **Platform Limitations Recorded:**
  - Appsmith does not natively support running automated multi-case unit test suites inside the browser UI without building custom test-runner widgets, so `T1–T8` were executed manually via UI inputs.
  - Default widget templates pre-bind user identity expressions (`appsmith.user.email`), which had to be manually removed to avoid exposing personal data.

---

## 3. Eight-Case Acceptance Test Table (Task #05)

| Test ID | Scenario & Input | Expected Outcome | Code-Based Observed (`index.html`) | Low-Code Observed (`Appsmith`) | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **T1** | Valid free interval (`11:00`, `30m`, `blocked=false`) | `Available` | `Available (AVAILABLE)` | `Available (AVAILABLE)` | PASS |
| **T2** | Overlap with existing booking (`10:30`, `30m`, `blocked=false`) | `Unavailable` | `Unavailable (BOOKING_OVERLAP)` | `Unavailable (BOOKING_OVERLAP)` | PASS |
| **T3** | Blocked room (`11:00`, `30m`, `blocked=true`) | `Unavailable` | `Unavailable (ROOM_BLOCKED)` | `Unavailable (ROOM_BLOCKED)` | PASS |
| **T4** | Zero duration (`11:00`, `0m`, `blocked=false`) | Validation Error | `Error (INVALID_DURATION)` | `Error (INVALID_DURATION)` | PASS |
| **T5** | Duration > 120 min (`11:00`, `121m`, `blocked=false`) | Validation Error | `Error (INVALID_DURATION)` | `Error (INVALID_DURATION)` | PASS |
| **T6** | Past start time (`08:30`, `30m`, `blocked=false`) | Validation Error | `Error (PAST_START_TIME)` | `Error (PAST_START_TIME)` | PASS |
| **T7** | Adjacent non-overlapping (`11:00`, `60m`, `blocked=false`) | `Available` | `Available (AVAILABLE)` | `Available (AVAILABLE)` | PASS |
| **T8** | Booking data unchanged after all checks | Bookings unchanged | Unchanged (`Object.freeze` verified) | Unchanged (`existingBookings` intact) | PASS |

---

## 4. Engineering Effort & Comparison Matrix (Task #06)

### Measured Effort Breakdown
- **Code-Based (`HTML/CSS/JS`):** Setup: `2 min` | Implementation: `6 min` | Debugging & Testing: `4 min` | **Total: `12 min`** (`0` unresolved defects).
- **Low-Code (`Appsmith`):** Setup: `3 min` | UI Widgets & `JSObject1`: `10 min` | Binding & Manual Testing: `5 min` | **Total: `18 min`** (`0` unresolved defects).

### Comparison Matrix

| Criterion | Code-Based (`HTML/JS`) | Low-Code (`Appsmith`) |
| :--- | :--- | :--- |
| **Functional tests** | `8 / 8` PASS | `8 / 8` PASS |
| **Build and repair time** | `12 min` (instant local reload and one-click automated test execution) | `18 min` (manual widget property configuration and manual test inputs) |
| **Customization** | Full control over DOM, responsive layout, validation rules, and automated test suites | Fast assembly for standard CRUD/form widgets, constrained by platform layout grid and property panels |
| **Security controls** | Direct control over input parsing, XSS-safe rendering (`textContent`), and zero external runtime dependencies | Built-in platform authentication/RBAC, but requires careful review of workspace sharing permissions and default widget bindings |
| **Versioning / portability** | Standard Git text diffs (`index.html`); runs in any browser with zero vendor lock-in | Exported as a large monolithic JSON (`appsmith_export.json`); difficult to diff in Git and tied to Appsmith runtime |
| **Ongoing cost** | `$0` (free static hosting via GitHub Pages) | `$0` on 15-day cloud trial / self-hosted Community Edition; paid subscription required for commercial cloud scaling |

### Platform Recommendation
For a small, self-contained campus utility with strict deterministic validation rules and automated testing requirements, the **code-based approach** is recommended because it provides full Git version control, zero vendor lock-in, and zero recurring hosting cost. **Low-code (`Appsmith`)** is better suited for internal administrative tools that require rapid integration with existing SQL databases, REST APIs, and built-in role-based access control.

---

## 5. Security Review & AI-Use Reflection (Task #07)

### Security Checklist (Lecture #12)
- [x] **Injection & XSS Prevention:** In `index.html`, all dynamic output is rendered strictly via `textContent` (avoiding `innerHTML` sinks). In Appsmith, bound mustache expressions (`{{JSObject1.resultMessage}}`) are automatically escaped by the `Text` widget.
- [x] **Sensitive Data & Secrets Hygiene:** Removed default `appsmith.user.email` bindings from UI widgets so personal university emails are not exposed. No API keys, credentials, or real student records are stored in source code or JSON exports.
- [x] **Access Control & Least Privilege:** Only fictional in-memory schedule data is used. The deployed Appsmith demo link is shared in view-only mode without workspace edit privileges.
- [x] **SCA & Dependency Responsibility:** The code-based solution uses vanilla HTML/CSS/JS with zero third-party packages (`0` external npm dependencies). In Appsmith, underlying runtime/dependency patching (SCA) is managed by the platform vendor, while the developer remains responsible for widget logic and connector permissions.
- [x] **Manual Runtime Checks (DAST):** Tested boundary and malformed inputs (`0`, `121`, empty fields, past timestamps `08:30`, invalid time strings `25:99`, and HTML/script strings) across both implementations; all inputs returned controlled validation messages without runtime crashes.

### Simulated / Incomplete Low-Code Behavior
- Current time (`09:00`) and existing room bookings are simulated in memory inside `JSObject1` rather than connected to a live university database, adhering to the practice requirement to use fictional data only.

### AI-Use Reflection
- **Tools Used:** Bolt.new (initial baseline UI generation) and Gemini (contract specification, pure JS rule engine refactoring, Appsmith `JSObject` implementation, and security review).
- **Verification Process:** AI-generated outputs were not trusted blindly—edge cases such as adjacent non-overlapping intervals (`11:00–12:00` in T7) and strict future-time inequality (`startMin <= 09:00` in T6) were manually verified against all six acceptance criteria in both environments.