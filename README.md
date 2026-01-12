# Store Release Automation Pipeline App

This is a **React Native** application configured with a basic **App Store release automation pipeline** using **Fastlane**.  
The project demonstrates how to build and ship an iOS app using automated scripts.

[Full Guide to Create an App Store Release Automation Pipeline in React Native.](https://www.sevensquaretech.com/app-store-release-automation-pipeline-react-native-github-code)

---

## 📦 Project Information

- **Name:** store-release-automation-pipeline-app
- **Version:** 0.0.1
- **React:** 16.13.1
- **React Native:** 0.63.3
- **Type:** Public project (not private)

---

## 🚀 Available Scripts

You can run the following commands from the project root:

### Start Metro Bundler

```
npm run start
```

### Run Android App

```
npm run app:android
```

### Run iOS App

```
npm run ios:app
```

### Run Tests

```
npm run test
```

### Build & Ship iOS App (Fastlane)

```
npm run ios:buildAndShip
```

> ⚠️ This command requires Fastlane to be properly configured with Apple certificates and App Store Connect access.

---

## 🛠 Dependencies

### Runtime Dependencies

- react `16.13.1`
- react-native `0.63.3`

### Development Dependencies

- Babel
- TypeScript
- Jest
- React Native ESLint Config
- Metro Babel Preset

---

## 🧪 Testing

The project uses **Jest** with the React Native preset.

```
npm test
```

---

## 📲 iOS Release Automation

This project uses **Fastlane** for iOS automation.

Typical Fastlane responsibilities:

- Code signing & provisioning
- iOS build generation
- Upload to TestFlight / App Store
- Versioning and metadata management

Fastlane command used:

```
fastlane ios buildAndShip
```

---

## 🔐 Requirements for iOS Deployment

- macOS system
- Xcode installed
- Apple Developer Account
- App Store Connect API key or Apple ID
- Fastlane installed

---

## 📁 Project Setup

1. Install dependencies

```
npm install
```

2. Install iOS pods

```
cd ios && pod install && cd ..
```

3. Start the app

```
npm run ios:app
```
