<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Stride Features Overview</h1>
<p>This page details all core and extended features of the <strong>Stride Android Habit Tracker</strong>, outlining both technical and user-facing functionality.</p>
<hr>
<h2>🔐 Authentication</h2>
<h3>Email &amp; Password Login</h3>
<p>Users can register and log in securely using email and password credentials. Credentials are validated through the <strong>SummitAPI</strong> backend, which issues JWT tokens for session handling.</p>
<h3>Google SSO Integration</h3>
<p>Integrated with <strong>Firebase Authentication</strong>, users can sign in instantly using their Google account. This ensures smooth onboarding without manual registration.</p>
<hr>
<h2>🧠 Habit Management</h2>
<h3>Add / Edit / Delete Habits</h3>
<p>Users can create daily habits with names, goals, and descriptions. Habits can be modified or deleted directly from the central dashboard.</p>
<h3>Check-In Tracking</h3>
<p>Users can log progress daily, with their streaks, completion rate, and activity stored securely via the API.</p>
<h3>Streak System</h3>
<p>Each habit displays the user’s <strong>current and longest streaks</strong>, motivating consistent engagement.</p>
<hr>
<h2>⏰ Reminders</h2>
<p>Users can enable <strong>daily reminders</strong> for habit check-ins. The app schedules local notifications that appear even if the app is closed, ensuring better consistency.</p>
<hr>
<h2>⚙️ Settings &amp; Customization</h2>
<h3>App Theme (Light / Dark / System)</h3>
<p>Users can toggle between light and dark modes or follow the system setting. (⚠️ Currently implemented but not live-refreshing.)</p>
<h3>Sync Frequency</h3>
<p>Allows users to choose when the app syncs data with SummitAPI — always, on Wi-Fi, or manually.</p>
<h3>Notifications Frequency</h3>
<p>Configure how often the app sends reminder notifications (All, Important Only, or None).</p>
<h3>Debug Tools</h3>
<p>Accessible from settings, enabling developers or testers to view logs and app data state during runtime.</p>
<h3>Logout Option</h3>
<p>Secure logout function clears user tokens and navigates back to the authentication screen.</p>
<hr>
<h2>📊 Performance &amp; Monitoring</h2>
<h3>Firebase Integration</h3>
<ul>
<li>
<p><strong>Crashlytics:</strong> Captures crashes and logs for analysis.</p>
</li>
<li>
<p><strong>Performance Monitoring:</strong> Tracks startup time, network latency, and rendering metrics.</p>
</li>
</ul>
<h3>Logging</h3>
<p>Custom logging through the <strong>Clogger</strong> utility for app-level diagnostics and debug tracing.</p>
<hr>
<h2>🌐 SummitAPI Integration</h2>
<p>All habit and user data is synced to the <strong>SummitAPI</strong> REST backend, ensuring data persistence across sessions and devices.</p>
<h3>Example API Interactions</h3>
<ul>
<li>
<p><code inline="">POST /api/users/login</code> → Authenticate users.</p>
</li>
<li>
<p><code inline="">GET /api/habits</code> → Retrieve habits.</p>
</li>
<li>
<p><code inline="">POST /api/checkins</code> → Record habit check-ins.</p>
</li>
</ul>
<hr>
<h2>🎨 UI / UX Features</h2>
<ul>
<li>
<p>Built with <strong>Jetpack Compose</strong> and <strong>Material3</strong>.</p>
</li>
<li>
<p>Uses responsive layouts that scale for all screen sizes.</p>
</li>
<li>
<p>Smooth transitions and modern typography for improved usability.</p>
</li>
</ul>
<hr>
<h2>🧩 Under the Hood</h2>

Layer | Key Technologies
-- | --
Architecture | MVVM with reactive StateFlow
Dependency Injection | Hilt
Networking | Retrofit 2 + OkHttp
Persistence | Firebase Config + SummitAPI sync
UI Toolkit | Jetpack Compose


<hr>
<h2>🏗️ Planned Additions</h2>
<ul>
<li>
<p>Real-time theme switching fix.</p>
</li>
<li>
<p>Dashboard habit analytics.</p>
</li>
<li>
<p>In-app habit sharing.</p>
</li>
<li>
<p>Achievement badges for streak milestones.</p>
</li>
</ul>
<hr>
<blockquote>
<p>This page is part of the Stride Wiki. <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/README.md">Return to Overview →</a></p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># 🚀 Stride Features Overview

This page details all core and extended features of the **Stride Android Habit Tracker**, outlining both technical and user-facing functionality.

---

## 🔐 Authentication

### Email & Password Login

Users can register and log in securely using email and password credentials. Credentials are validated through the **SummitAPI** backend, which issues JWT tokens for session handling.

### Google SSO Integration

Integrated with **Firebase Authentication**, users can sign in instantly using their Google account. This ensures smooth onboarding without manual registration.

---

## 🧠 Habit Management

### Add / Edit / Delete Habits

Users can create daily habits with names, goals, and descriptions. Habits can be modified or deleted directly from the central dashboard.

### Check-In Tracking

Users can log progress daily, with their streaks, completion rate, and activity stored securely via the API.

### Streak System

Each habit displays the user’s **current and longest streaks**, motivating consistent engagement.

---

## ⏰ Reminders

Users can enable **daily reminders** for habit check-ins. The app schedules local notifications that appear even if the app is closed, ensuring better consistency.

---

## ⚙️ Settings & Customization

### App Theme (Light / Dark / System)

Users can toggle between light and dark modes or follow the system setting. (⚠️ Currently implemented but not live-refreshing.)

### Sync Frequency

Allows users to choose when the app syncs data with SummitAPI — always, on Wi-Fi, or manually.

### Notifications Frequency

Configure how often the app sends reminder notifications (All, Important Only, or None).

### Debug Tools

Accessible from settings, enabling developers or testers to view logs and app data state during runtime.

### Logout Option

Secure logout function clears user tokens and navigates back to the authentication screen.

---

## 📊 Performance & Monitoring

### Firebase Integration

* **Crashlytics:** Captures crashes and logs for analysis.
* **Performance Monitoring:** Tracks startup time, network latency, and rendering metrics.

### Logging

Custom logging through the **Clogger** utility for app-level diagnostics and debug tracing.

---

## 🌐 SummitAPI Integration

All habit and user data is synced to the **SummitAPI** REST backend, ensuring data persistence across sessions and devices.

### Example API Interactions

* `POST /api/users/login` → Authenticate users.
* `GET /api/habits` → Retrieve habits.
* `POST /api/checkins` → Record habit check-ins.

---

## 🎨 UI / UX Features

* Built with **Jetpack Compose** and **Material3**.
* Uses responsive layouts that scale for all screen sizes.
* Smooth transitions and modern typography for improved usability.

---

## 🧩 Under the Hood

| Layer                    | Key Technologies                 |
| ------------------------ | -------------------------------- |
| **Architecture**         | MVVM with reactive `StateFlow`   |
| **Dependency Injection** | Hilt                             |
| **Networking**           | Retrofit 2 + OkHttp              |
| **Persistence**          | Firebase Config + SummitAPI sync |
| **UI Toolkit**           | Jetpack Compose                  |

---

## 🏗️ Planned Additions

* Real-time theme switching fix.
* Dashboard habit analytics.
* In-app habit sharing.
* Achievement badges for streak milestones.

---

> This page is part of the Stride Wiki. [[Return to Overview →](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/README.md)](./README.md)