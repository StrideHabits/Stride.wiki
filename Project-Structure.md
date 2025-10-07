<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🧩 Project Structure</h1>
<p>The <strong>Stride</strong> project follows a clean modular architecture built around <strong>MVVM</strong>, <strong>repository pattern</strong>, and <strong>dependency injection</strong> using <strong>Hilt</strong>. The goal is to maintain clarity, scalability, and testability across layers.</p>
<hr>
<h2>🗂️ Directory Layout</h2>
<pre><code>app/
├── manifests/
├── kotlin+java/
│   └── com.mpieterse.stride/
│       ├── core/                 # Core app logic &amp; utilities
│       │   ├── dependencies/     # Hilt modules (dependency injection)
│       │   ├── models/           # Base data models (User, Habit, etc.)
│       │   ├── net/              # Networking setup (Retrofit, ApiConfig)
│       │   ├── services/         # Core Android services (e.g., AuthService)
│       │   ├── utils/            # Helper utilities (Clogger, formatters, etc.)
│       │   └── LocalApplication.kt # Main Application class
│       │
│       ├── data/                 # Data sources and repository layer
│       │   ├── dto/              # Data Transfer Objects (API schema)
│       │   ├── local/            # Local storage or caching (if added later)
│       │   ├── remote/           # Retrofit API interfaces (SummitAPI calls)
│       │   └── repo/             # Repository implementations per feature
│       │
│       └── ui/                   # Jetpack Compose UI layer
│           ├── layout/            # Main composable screens &amp; flows
│           │   ├── startup/      # Authentication (SignIn, SignUp, Launch)
│           │   ├── central/      # Main app views (Home, Settings, Dashboard)
│           │   ├── shared/       # Common components (buttons, cards, dropdowns)
│           │   └── theme/        # Material 3 theme setup
│           
│           └── base/              # Optional base UI components or extensions
│
└── res/                          # Resources (icons, colors, fonts)
</code></pre>
<hr>
<h2>🔑 Core Architectural Layers</h2>

Layer | Responsibility
-- | --
UI (Compose) | All visible app screens and composables
ViewModel | Handles logic, state, and repository access
Repository | Mediates between data sources (API/local)
Network | Manages API requests via Retrofit + OkHttp
DI (Hilt) | Provides dependencies to ViewModels and Repositories
Models & DTOs | Define core app data structures


<hr>
<h2>🧠 Design Principles</h2>
<ul>
<li>
<p><strong>Separation of Concerns</strong> — Each layer handles a single responsibility.</p>
</li>
<li>
<p><strong>Reactive UI</strong> — Uses <code inline="">StateFlow</code> and <code inline="">collectAsStateWithLifecycle</code> for real-time updates.</p>
</li>
<li>
<p><strong>Scalable Repos</strong> — Each module (e.g., Auth, Settings) has its own repository and ViewModel.</p>
</li>
<li>
<p><strong>Composable Modularity</strong> — Reusable components ensure consistency across screens.</p>
</li>
</ul>
<hr>
<h2>🔗 Related Documentation</h2>
<ul>
<li>
<p><strong>Setup &amp; Usage Guide</strong> — How to clone and run the app.</p>
</li>
<li>
<p><strong>Stride Features Overview</strong> — Feature-by-feature breakdown.</p>
</li>
<li>
<p><strong>SummitAPI Overview</strong> — Backend API powering Stride.</p>
</li>
</ul></body></html><!--EndFragment-->
</body>
</html>