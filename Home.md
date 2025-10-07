<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧭 Stride Wiki — Section Overview</h1>
<p>This wiki breaks down the original project README into smaller, linkable sections for better navigation across GitHub Wikis.</p>
<hr>
<h2>🏃‍♂️ 1. <strong>Overview: Stride — Android Habit Tracker</strong></h2>
<p>A Kotlin-based Android habit-tracking app built using <strong>MVVM</strong>, <strong>Hilt</strong>, and <strong>Jetpack Compose</strong>. Stride integrates with the <strong>SummitAPI</strong> backend for user authentication, habit tracking, and reminders.</p>
<h3>Key Highlights</h3>
<ul>
<li>
<p>Built with <strong>Jetpack Compose</strong> and <strong>Material3</strong>.</p>
</li>
<li>
<p>Firebase used for <strong>SSO</strong>, <strong>Crashlytics</strong>, and <strong>Performance Monitoring</strong>.</p>
</li>
<li>
<p>SummitAPI handles <strong>user</strong>, <strong>habit</strong>, and <strong>check-in</strong> data.</p>
</li>
</ul>
<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-2-features">Read More → Features</a></p>
<hr>
<h2>🚀 2. <strong>Features</strong></h2>
<ul>
<li>
<p><strong>User Authentication:</strong> Secure email/password and Google SSO.</p>
</li>
<li>
<p><strong>Habit Management:</strong> Add, edit, and delete daily habits.</p>
</li>
<li>
<p><strong>Check-In Tracking:</strong> Track progress per day and visualize streaks.</p>
</li>
<li>
<p><strong>Reminders:</strong> Local notifications for daily habit check-ins.</p>
</li>
<li>
<p><strong>Performance Monitoring:</strong> Firebase Performance and Crashlytics.</p>
</li>
<li>
<p><strong>Cloud-Synced:</strong> Data stored on SummitAPI, not locally.</p>
</li>
<li>
<p><strong>Settings Page:</strong> Manage theme, sync, and notification preferences.</p>
</li>
</ul>
<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-3-project-structure">Read More → Project Structure</a></p>
<hr>
<h2>🧩 3. <strong>Project Structure</strong></h2>
<p>Organized into a clean modular MVVM pattern:</p>
<pre><code>com.mpieterse.stride/
├── core/       → Models, DI, utils, services
├── data/       → DTOs, Repositories, Network services
└── ui/         → Composable views (startup, shared, central)
</code></pre>
<p>Each UI section (Startup, Central, Shared) includes its own <strong>README.md</strong> explaining internal components.</p>
<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-4-how-to-use">Read More → How to Use</a></p>
<hr>
<h2>📱 4. <strong>How to Use</strong></h2>
<ol>
<li>
<p>Clone the repo:</p>
<pre><code class="language-bash">git clone https://github.com/username/stride.git
</code></pre>
</li>
<li>
<p>Open in Android Studio → Sync Gradle.</p>
</li>
<li>
<p>Run the app → Sign in or register.</p>
</li>
<li>
<p>Data automatically syncs to SummitAPI.</p>
</li>
</ol>
<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-5-tech-stack">Read More → Tech Stack</a></p>
<hr>
<h2>⚙️ 5. <strong>Tech Stack</strong></h2>

Layer | Technology
-- | --
Language | Kotlin
UI | Jetpack Compose + Material3
Architecture | MVVM
DI | Hilt
Networking | Retrofit + OkHttp
Monitoring | Firebase Crashlytics + Performance
Backend | SummitAPI (C# ASP.NET Core)


<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-6-summitapi">Read More → SummitAPI</a></p>
<hr>
<h2>🌐 6. <strong>SummitAPI Overview</strong></h2>
<p>Backend service supporting Stride, developed in <strong>C# ASP.NET Core 8</strong>. It handles authentication, user data, and habit tracking.</p>
<h3>Example Endpoints</h3>
<ul>
<li>
<p><code inline="">POST /api/users/register</code> — Register user</p>
</li>
<li>
<p><code inline="">POST /api/users/login</code> — Login &amp; get JWT</p>
</li>
<li>
<p><code inline="">GET /api/habits</code> — Fetch habits</p>
</li>
<li>
<p><code inline="">POST /api/checkins</code> — Log daily check-in</p>
</li>
</ul>
<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-7-references">Read More → References</a></p>
<hr>
<h2>📚 7. <strong>References &amp; Documentation</strong></h2>
<ul>
<li>
<p><strong>Repository Pattern:</strong> <a href="https://medium.com/@appdevinsights/repository-design-pattern-in-kotlin-1d1aeff1ad40">App Dev Insights (2024)</a></p>
</li>
<li>
<p><strong>Dependency Injection:</strong> <a href="https://developer.android.com/training/dependency-injection">Android Developers (2025)</a></p>
</li>
<li>
<p><strong>Retrofit:</strong> <a href="https://www.geeksforgeeks.org/android/introduction-retofit-2-android-set-1/">GeeksforGeeks (2017)</a></p>
</li>
</ul>
<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-8-part-2--app-prototype-summary">Read More → App Prototype Summary</a></p>
<hr>
<h2>🧩 8. <strong>Part 2 — App Prototype Summary</strong></h2>
<ul>
<li>
<p>App runs on mobile devices.</p>
</li>
<li>
<p>Authentication &amp; SSO functional.</p>
</li>
<li>
<p>Daily logging, streaks, and reminders active.</p>
</li>
<li>
<p>SummitAPI integration complete.</p>
</li>
<li>
<p>Settings menu operational.</p>
</li>
<li>
<p>Theme switching pending minor fix.</p>
</li>
<li>
<p>Debug tools and logout functional.</p>
</li>
</ul>
<p>➡️ <a href="https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-9-images">Read More → Images</a></p>
<hr>
<h2>🖼️ 9. <strong>Images</strong></h2>
<h3>Firebase Integration</h3>
<p><img src="https://github.com/user-attachments/assets/c0512861-15d6-493a-b77e-3a76f3a9c310" alt="Firebase Perf"></p>
<h3>GitHub Repository</h3>
<p><img src="https://github.com/user-attachments/assets/346da540-e606-46ad-8bc1-12127fb7fcf7" alt="GitHub View"></p>
<h3>App Running on Device</h3>
<p><img src="https://github.com/user-attachments/assets/ea3d3b6c-1b48-420d-ad4f-3e79dbb514b2" alt="App Screenshot"></p>
<hr>
<h2>📄 License</h2>
<p>This project is developed for educational use under the Varsity College BCAD program. Redistribution or commercial reuse is prohibited.</p></body></html><!--EndFragment-->
</body>
</html># 🧭 Stride Wiki — Section Overview

This wiki breaks down the original project README into smaller, linkable sections for better navigation across GitHub Wikis.

---

## 🏃‍♂️ 1. **Overview: Stride — Android Habit Tracker**

A Kotlin-based Android habit-tracking app built using **MVVM**, **Hilt**, and **Jetpack Compose**. Stride integrates with the **SummitAPI** backend for user authentication, habit tracking, and reminders.

### Key Highlights

* Built with **Jetpack Compose** and **Material3**.
* Firebase used for **SSO**, **Crashlytics**, and **Performance Monitoring**.
* SummitAPI handles **user**, **habit**, and **check-in** data.

➡️ [[Read More → Features](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-2-features)](#-2-features)

---

## 🚀 2. **Features**

* **User Authentication:** Secure email/password and Google SSO.
* **Habit Management:** Add, edit, and delete daily habits.
* **Check-In Tracking:** Track progress per day and visualize streaks.
* **Reminders:** Local notifications for daily habit check-ins.
* **Performance Monitoring:** Firebase Performance and Crashlytics.
* **Cloud-Synced:** Data stored on SummitAPI, not locally.
* **Settings Page:** Manage theme, sync, and notification preferences.

➡️ [[Read More → Project Structure](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-3-project-structure)](#-3-project-structure)

---

## 🧩 3. **Project Structure**

Organized into a clean modular MVVM pattern:

```
com.mpieterse.stride/
├── core/       → Models, DI, utils, services
├── data/       → DTOs, Repositories, Network services
└── ui/         → Composable views (startup, shared, central)
```

Each UI section (Startup, Central, Shared) includes its own **README.md** explaining internal components.

➡️ [[Read More → How to Use](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-4-how-to-use)](#-4-how-to-use)

---

## 📱 4. **How to Use**

1. Clone the repo:

   ```bash
   git clone https://github.com/username/stride.git
   ```
2. Open in Android Studio → Sync Gradle.
3. Run the app → Sign in or register.
4. Data automatically syncs to SummitAPI.

➡️ [[Read More → Tech Stack](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-5-tech-stack)](#-5-tech-stack)

---

## ⚙️ 5. **Tech Stack**

| Layer            | Technology                         |
| ---------------- | ---------------------------------- |
| **Language**     | Kotlin                             |
| **UI**           | Jetpack Compose + Material3        |
| **Architecture** | MVVM                               |
| **DI**           | Hilt                               |
| **Networking**   | Retrofit + OkHttp                  |
| **Monitoring**   | Firebase Crashlytics + Performance |
| **Backend**      | SummitAPI (C# ASP.NET Core)        |

➡️ [[Read More → SummitAPI](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-6-summitapi)](#-6-summitapi)

---

## 🌐 6. **SummitAPI Overview**

Backend service supporting Stride, developed in **C# ASP.NET Core 8**. It handles authentication, user data, and habit tracking.

### Example Endpoints

* `POST /api/users/register` — Register user
* `POST /api/users/login` — Login & get JWT
* `GET /api/habits` — Fetch habits
* `POST /api/checkins` — Log daily check-in

➡️ [[Read More → References](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-7-references)](#-7-references)

---

## 📚 7. **References & Documentation**

* **Repository Pattern:** [[App Dev Insights (2024)](https://medium.com/@appdevinsights/repository-design-pattern-in-kotlin-1d1aeff1ad40)](https://medium.com/@appdevinsights/repository-design-pattern-in-kotlin-1d1aeff1ad40)
* **Dependency Injection:** [[Android Developers (2025)](https://developer.android.com/training/dependency-injection)](https://developer.android.com/training/dependency-injection)
* **Retrofit:** [[GeeksforGeeks (2017)](https://www.geeksforgeeks.org/android/introduction-retofit-2-android-set-1/)](https://www.geeksforgeeks.org/android/introduction-retofit-2-android-set-1/)

➡️ [[Read More → App Prototype Summary](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-8-part-2--app-prototype-summary)](#-8-part-2--app-prototype-summary)

---

## 🧩 8. **Part 2 — App Prototype Summary**

* App runs on mobile devices.
* Authentication & SSO functional.
* Daily logging, streaks, and reminders active.
* SummitAPI integration complete.
* Settings menu operational.
* Theme switching pending minor fix.
* Debug tools and logout functional.

➡️ [[Read More → Images](https://chatgpt.com/g/g-p-6880d28188348191805974c5ac79995a-programming-3d/c/68e50b67-8df0-8333-851a-2f57a8c2201f#-9-images)](#-9-images)

---

## 🖼️ 9. **Images**

### Firebase Integration

![Firebase Perf](https://github.com/user-attachments/assets/c0512861-15d6-493a-b77e-3a76f3a9c310)

### GitHub Repository

![GitHub View](https://github.com/user-attachments/assets/346da540-e606-46ad-8bc1-12127fb7fcf7)

### App Running on Device

![App Screenshot](https://github.com/user-attachments/assets/ea3d3b6c-1b48-420d-ad4f-3e79dbb514b2)

---

## 📄 License

This project is developed for educational use under the Varsity College BCAD program. Redistribution or commercial reuse is prohibited.