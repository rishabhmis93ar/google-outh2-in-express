# 🚀 Google OAuth2 Authentication Project

Welcome to the **Google OAuth2 Integration** project built with **Express.js** and **Passport.js**. This backend application allows users to securely log in using their official Google Accounts without exposing their passwords.



---

## 🗺️ Project Architecture & File Structure

Aapka project directory structure bilkul aisa organized hona chahiye:

oauth-project/
│
├── 📂 outh/
│   └── 📄 google.js       # Passport Strategy configuration & User Sessions
│
├── 📂 node_modules/       # Automatically generated when you run npm install
│
├── 📄 .env                # PRIVATE Environment variables (Secrets Key)
├── 📄 index.js            # Main entry point (Express Server & Routes)
└── 📄 package.json        # Project metadata & NPM Dependencies list

⚡ Interactive Live Workflow
When a user visits your application, the backend data lifecycle moves through these specific checkpoints:

[ User on Page: "/" ]
         │
         ▼ (Clicks "Login with Google")
[ Route: "/auth/google" ] ──► (Redirects User to Google Consent Screen)
                                            │
                                            ▼ (User Approves Permission)
[ Route: "/auth/google/callback" ] ◄───────┘
         │
         ├──► [ Success ] ──► (Saves Session Cookie) ──► Redirects to "/profile"
         └──► [ Failure ] ──► Redirects to "/" (Home)



⚙️ Environment Configuration (.env)
Create a .env file in the root directory of your project. This file stores your secret credentials safely:
# Google Developer Console Credentials
GOOGLE_CLIENT_ID=your_actual_google_client_id_here
GOOGLE_CLIENT_SECRET=your_actual_google_client_secret_here

# Localhost Application Callback Redirect URL
CALLBACK_URL=http://localhost:3000/auth/google/callback


🛠️ Tech Stack & Dependencies Breakdown
Package Name                        Icon/Category                  Primary Responsibility in Project
express                            🌐 Framework                    Core routing engine that handles HTTP requests and API endpoints.
passport                           🔑 Authentication               Standard Node.js library to manage multi-service application logins.
passport-google-oauth20            🔵 Strategy                     Connects Passport mechanism directly with Google OAuth2 APIs.
express-session                    🍪 Security Cookie              Remembers user state so they don't have to log in on every single page.
dotenv                             🔒 Configuration                Loads secret keys safely from .env directly into process.env
nodemon                            🔄 Utility tool                 Auto-restarts the backend server instantly whenever you modify

📦 File Code Postmortem (How it Works)
1. outh/google.js (The Security Guard)
new GoogleStrategy(): Creates a communication bridge using your credentials.

serializeUser: Converts the massive Google profile into a lightweight ID string to store inside the session cookie browser.

deserializeUser: Takes that session ID and expands it back into the full req.user object whenever a user changes pages.

2. index.js (The Brain of Server)
app.use(session(...)): Initialized before Passport to ensure session encryption is completely ready.

authCheck(req, res, next): A custom middleware that runs req.isAuthenticated(). If a hacker or stranger tries to access /profile directly, this helper blocks them and shoots them back to the homepage (/).

req.logout(): Destroys the current active session data block, invalidating the cookie automatically.

🏁 Quick Start: How to Run on Localhost
Follow these simple steps inside your terminal to get this system up and running:

Step 1: Install Dependencies
Download and map all server modules specified inside package.json:
npm install

Step 2: Run in Development Mode
Fire up your server script with automated restart functionality:
npm start

Your terminal will log: Server started at http://localhost:3000. Open your browser and test the interactive social login cycle!
