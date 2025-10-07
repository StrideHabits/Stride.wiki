<html>
<body>
<!--StartFragment--><html><head></head><body><h1>⚙️ Setup &amp; Usage Guide</h1>
<p>This page explains how to <strong>clone</strong>, <strong>open</strong>, and <strong>run</strong> the Stride Android app, along with backend setup details.</p>
<hr>
<h2>🧩 Prerequisites</h2>
<p>Before getting started, make sure you have:</p>
<ul>
<li>
<p><strong>Android Studio Flamingo or newer</strong></p>
</li>
<li>
<p><strong>JDK 17+</strong> installed and configured</p>
</li>
<li>
<p><strong>Git</strong> installed</p>
</li>
<li>
<p>A valid <strong>Firebase project</strong> (optional, for monitoring)</p>
</li>
<li>
<p>Access to the <strong>SummitAPI</strong> endpoint (hosted or local)</p>
</li>
</ul>
<hr>
<h2>🧠 Cloning the Repository</h2>
<p>To download the project, run:</p>
<pre><code class="language-bash">git clone https://github.com/username/stride.git
</code></pre>
<p>Then open the <strong>Stride</strong> folder in <strong>Android Studio</strong>.</p>
<hr>
<h2>🛠️ Setting Up the Android App</h2>
<ol>
<li>
<p><strong>Open the project in Android Studio.</strong></p>
</li>
<li>
<p>Allow <strong>Gradle Sync</strong> to finish.</p>
</li>
<li>
<p>Configure your <strong>Firebase</strong> connection if needed (Crashlytics, Performance).</p>
</li>
<li>
<p>Update the <strong>API base URL</strong> in the Retrofit configuration to point to your SummitAPI instance.</p>
</li>
<li>
<p>Build and run the app on an emulator or physical device.</p>
</li>
</ol>
<h3>🔑 Example API Configuration</h3>
<p>Located in <code inline="">core/net/ApiConfig.kt</code>:</p>
<pre><code class="language-kotlin">const val BASE_URL = "https://summitapi.onrender.com/api/"
</code></pre>
<p>You can change this to your local URL during testing:</p>
<pre><code class="language-kotlin">const val BASE_URL = "http://10.0.2.2:5000/api/"
</code></pre>
<hr>
<h2>🧩 SummitAPI Setup (Optional)</h2>
<p>If you want to host your own backend:</p>
<ol>
<li>
<p>Clone the <strong>SummitAPI</strong> repository.</p>
</li>
<li>
<p>Open in <strong>Visual Studio 2022</strong> or <strong>Rider</strong>.</p>
</li>
<li>
<p>Set <code inline="">appsettings.json</code> for JWT keys and database path.</p>
</li>
<li>
<p>Run the project (default port 5000).</p>
</li>
</ol>
<p>Your Swagger documentation will be available at:</p>
<pre><code>http://localhost:5000/swagger
</code></pre>
<hr>
<h2>▶️ Running the App</h2>
<p>Once built, launch the app:</p>
<ul>
<li>
<p>Choose a device/emulator.</p>
</li>
<li>
<p>Click <strong>Run ▶️</strong> in Android Studio.</p>
</li>
<li>
<p>Sign in or register (Google SSO or credentials).</p>
</li>
<li>
<p>Start adding and tracking habits!</p>
</li>
</ul>
<hr>
<h2>🧩 Common Troubleshooting</h2>

Issue | Solution
-- | --
API not responding | Check base URL or backend availability
Gradle sync failed | Update dependencies and clean project
Crash on login | Verify API JWT key matches app config


<hr>
<h2>✅ You’re Ready!</h2>
<p>You now have Stride running locally and connected to SummitAPI. Start customizing and exploring the project structure!</p></body></html><!--EndFragment-->
</body>
</html>