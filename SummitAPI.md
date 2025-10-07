<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🌐 SummitAPI Overview</h1>
<p><strong>SummitAPI</strong> is a lightweight RESTful backend built with <strong>C# ASP.NET Core 8</strong>, designed to power the Stride habit-tracking app. It manages authentication, user habits, check-ins, and user settings.</p>
<hr>
<h2>⚙️ Features</h2>
<ul>
<li>
<p><strong>Users</strong> — Register and login endpoints that issue JWT tokens.</p>
</li>
<li>
<p><strong>Habits</strong> — Create and retrieve user habits.</p>
</li>
<li>
<p><strong>Check-ins</strong> — Track daily completions with idempotent logic.</p>
</li>
<li>
<p><strong>Settings</strong> — Retrieve and update user preferences.</p>
</li>
<li>
<p><strong>Uploads</strong> — Handle file uploads served under <code inline="">/uploads/*</code>.</p>
</li>
</ul>
<hr>
<h2>🧠 Technologies</h2>

Layer | Technology
-- | --
Framework | ASP.NET Core 8
Database | SQLite
Auth | JWT-based authentication
ORM | Entity Framework Core
Docs | Swagger (auto-generated API UI)


<hr>
<h2>▶️ Running the API</h2>
<p>Clone the repository and run the following commands:</p>
<pre><code class="language-bash">dotnet restore
dotnet ef database update
dotnet run
</code></pre>
<p>Then open:</p>
<pre><code>https://localhost:&lt;port&gt;/swagger
</code></pre>
<p>This provides access to the interactive API documentation.</p>
<hr>
<h2>🔐 Secrets Configuration</h2>
<p>Add JWT configuration to <strong>User Secrets</strong> or <code inline="">appsettings.json</code>:</p>
<pre><code class="language-json">"Jwt": {
  "Issuer": "SummitApi",
  "Key": "LONG_RANDOM_SECRET"
}
</code></pre>
<p>Without these secrets, login and authorization will not function.</p>
<hr>
<h2>🔄 Request Flow</h2>
<ol>
<li>
<p><strong>Register</strong> → <code inline="">POST /api/users/register</code></p>
</li>
<li>
<p><strong>Login</strong> → <code inline="">POST /api/users/login</code> → copy returned token</p>
</li>
<li>
<p><strong>Authorize</strong> in Swagger → click green lock and paste token</p>
</li>
<li>
<p><strong>Access Secured Endpoints</strong> (Habits, Check-ins, Settings)</p>
</li>
</ol>
<hr>
<h2>🖼️ Screenshots</h2>
<p><strong>SQLite Database Connected:</strong><br> <img width="698" alt="sqlite" src="https://github.com/user-attachments/assets/3eca1987-372e-400b-a781-fbf99b5d1fd7" />
</p>
<p><strong>Swagger UI Running:</strong><br> <img width="1416" alt="swagger" src="https://github.com/user-attachments/assets/e7696153-daf8-418b-a70a-75bac131bf0e" />


</p></body></html><!--EndFragment-->

</body>
</html>