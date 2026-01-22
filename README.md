# Task Scheduler – Mobile Client
React Native (Expo) application for the Task Scheduler platform.

## 📱 Overview
- Cross-platform mobile client built with Expo and React Native.
- Pairs with the backend API to create, view, and manage tasks.
- Ready for incremental feature development: navigation, theming, and API services are scaffolded.

## 📁 Project Structure
```
client/
├── App.js                 # App entry (Expo)
├── index.js               # Expo bootstrap
├── app.json               # Expo configuration
├── assets/                # Icons, splash, and static assets
├── components/            # Reusable UI components
├── navigation/            # Navigators and route configuration
├── screens/               # Feature screens (list, details, auth, etc.)
├── services/              # API clients and data utilities
└── theme/                 # Colors, spacing, typography tokens
```

## 🚀 Getting Started
### Prerequisites
- Node.js 16+ (v20 recommended)
- npm or yarn
- Expo CLI: `npm install -g expo` (optional but recommended)
- Mobile runtime: Android Studio Emulator, iOS Simulator (macOS), or physical device with Expo Go

### Setup
1. Install dependencies
    ```bash
    npm install
    ```
2. Start the Expo dev server
    ```bash
    npm start
    ```
3. Launch a target
    ```bash
    npm run android   # Android emulator/device
    npm run ios       # iOS simulator (macOS only)
    npm run web       # Web preview
    ```

## 🧭 Configuration
- App metadata (name, icons, splash) lives in `app.json`.
- If you add backend integration, centralize the API base URL in `services/` (e.g., `services/api.js`) and load sensitive values from environment files using `expo-constants` or `@env` (with `babel-plugin-inline-dotenv`).

## 📜 Available Scripts
```bash
npm start     # Start Expo dev server
npm run android
npm run ios
npm run web
```

## 🧪 Development Tips
- Use Expo Go for quick iteration; run the platform-specific script for native previews.
- Prefer functional components with hooks; keep UI logic in `components/` and data/network logic in `services/`.
- Add new screens under `screens/` and register them in your navigator under `navigation/`.
- Keep design tokens in `theme/` to ensure consistent spacing, colors, and typography.

## 🔒 Security & Privacy
- Never commit real API keys; use environment variables.
- Validate and sanitize any user input before sending to the backend.

## 🤝 Contributing
1. Create a feature branch: `git checkout -b feat/feature-name`
2. Commit with conventional commits: `git commit -m "feat: short description"`
3. Open a pull request

## 📄 License
© 2026 JoyAndrew. All rights reserved.
This project is not licensed for redistribution or commercial use without permission.

## 👤 Author
Joyandrew S
