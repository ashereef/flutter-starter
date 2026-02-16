# Flutter Development on GitHub Codespaces

This repository is pre-configured so you can develop Flutter apps directly in your browser using GitHub Codespaces — no local installation needed!

---

## Getting Started (3 Easy Steps)

### Step 1: Create Your Codespace

1. Click the green **"Code"** button on this repository
2. Select the **"Codespaces"** tab
3. Click **"Create codespace on main"**
4. ☕ Wait 3-5 minutes for the environment to build (first time only — rebuilds are faster)

### Step 2: Create a New Flutter Project

Once VS Code opens in your browser, open the **Terminal** (`` Ctrl+` ``) and run:

```bash
cd /workspaces
flutter create my_app
cd my_app
```

### Step 3: Run Your App

```bash
flutter run -d web-server --web-port=3000 --web-hostname=0.0.0.0
```

Codespaces will detect port 3000 and show a popup — click **"Open in Browser"** to see your app! 

---

## Quick Reference Commands

| Command | What It Does |
|---|---|
| `flutter create my_app` | Create a new Flutter project |
| `flutter run -d web-server --web-port=3000 --web-hostname=0.0.0.0` | Run your app in the browser |
| `flutter pub get` | Install/update dependencies |
| `flutter pub add <package>` | Add a package (e.g., `http`, `provider`) |
| `flutter test` | Run unit tests |
| `flutter analyze` | Check code for errors |
| `flutter doctor` | Verify Flutter installation |
| `dart format .` | Format all Dart files |

---

## Working with an Existing Project

If this repo already contains a Flutter project:

```bash
cd /workspaces/<project-folder>
flutter pub get
flutter run -d web-server --web-port=3000 --web-hostname=0.0.0.0
```

---

## Hot Reload / Hot Restart

While your app is running in the terminal:
- Press **`r`** → Hot Reload (applies changes instantly)
- Press **`R`** → Hot Restart (restarts the app)
- Press **`q`** → Quit the running app

---

## Tips for Students

1. **Save your work!** Always commit and push your changes before stopping the Codespace:
   ```bash
   git add .
   git commit -m "Your message here"
   git push
   ```

2. **Stop your Codespace** when you're done to conserve free hours:
   - Go to [github.com/codespaces](https://github.com/codespaces)
   - Click the **⋯** menu → **Stop codespace**

3. **Free tier limits**: GitHub gives you 120 core-hours/month free (60 hours on a 2-core machine). That's roughly 2 hours/day — plenty for coursework!

4. **Test on mobile layout**: In your browser, open Developer Tools (`F12`), click the device toggle icon, and select a mobile device to simulate phone screens.

5. **Use Chrome/Edge** for the best Codespaces experience.

---

## Troubleshooting

| Problem | Solution |
|---|---|
| "flutter: command not found" | Close and reopen the terminal, or run `source ~/.bashrc` |
| App doesn't open in browser | Check the **PORTS** tab at the bottom — click the globe icon next to port 3000 |
| Port 3000 already in use | Press `q` in the terminal running Flutter, then re-run the command |
| Codespace is slow | Try stopping and restarting it, or choose a larger machine type |
| Extensions not loading | Wait 1-2 minutes after codespace opens — they install automatically |

---

## What's NOT Supported

- No **Android Emulator** — no hardware acceleration in Codespaces
- No **iOS Simulator** — requires macOS
- No **Desktop apps** — no display server available
- Yes **Flutter Web** — fully supported and what we'll use!

> **Note:** Your Flutter Web app will behave virtually identically to a mobile app for our coursework. For final mobile testing, you can use a physical device or local setup.

---

## Need Help?

- Flutter docs: [flutter.dev](https://flutter.dev)
- Dart docs: [dart.dev](https://dart.dev)

Happy coding! 
