# MARS JARVIS — Phase One

A browser-only foundation built with HTML, CSS and vanilla JavaScript. No application backend, framework or database is used.

## Included
- Futuristic responsive dashboard with glass-style panels and animated HUD accents
- Home, Memory, Tasks, Voice Console and Settings sections
- Notes: create, edit, delete and search
- Tasks: add, complete, delete and set priority
- Browser speech synthesis and speech recognition (where supported)
- Wake phrase: “Jarvis” followed by a command; push-to-talk; mute; command history
- Google OAuth and Google Drive `appDataFolder` storage using `jarvis data.json`
- JSON structure: `notes`, `tasks`, `research`, `settings`, `conversations`

## Run locally
Because Google OAuth requires an authorised JavaScript origin, serve this folder from a local web server rather than opening `index.html` as a `file://` URL. For example, from this directory:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Google Drive setup
1. Create a project in Google Cloud Console.
2. Enable the Google Drive API.
3. Configure the OAuth consent screen and add your Google account as a test user if the app is in testing.
4. Create an OAuth 2.0 Client ID of type **Web application**.
5. Add `http://localhost:8000` under **Authorised JavaScript origins**. Add the production HTTPS origin when deployed.
6. Paste the client ID into MARS → Settings → Google Drive Authentication, then choose **Connect Drive** and approve access.

The app requests `drive.appdata`, which is limited to the application's hidden Drive data folder. It creates `jarvis data.json` there. It does not request access to the user's general Drive files.

## Important limitations
- The Google OAuth client ID is intentionally a user-supplied configuration value; no credentials are embedded.
- Speech recognition support varies by browser. Chrome-based desktop browsers generally provide the broadest support; mobile browsers may stop listening when the tab is backgrounded or the OS suspends it.
- A web page cannot guarantee always-on, background wake-word detection. Keep the tab open and grant microphone permission.
- Until Google Drive is connected, data exists only in the current page session. The OAuth client ID is stored in browser local storage as configuration, not as user memory.
- This is Phase One: the command parser is intentionally limited to the note and task commands listed in the interface.