# Complete Explanation of Expo Section in app.json

This document provides a comprehensive explanation of the `expo` section and all its subsections used in the NoticeBoard (NotiFy) project.

## Overview

The `app.json` file is the main configuration file for Expo applications. It contains the `expo` section which defines how your app appears, behaves, and is configured across different platforms (iOS, Android, Web).

---

## Main Expo Section

The `expo` object is the root configuration object containing all app settings.

### 1. **Basic App Information**

```json
"name": "NotiFy"
```
- **Purpose**: The display name of your application as it appears on the user's device
- **Usage**: This is what users see when they install the app on their phone
- **Note**: Different from the bundle identifier/package name

```json
"slug": "NoticeBoard"
```
- **Purpose**: URL-friendly name used in Expo's services (like Expo Go, EAS Build)
- **Usage**: Used in Expo project URLs and internal references
- **Note**: Should be lowercase, no spaces, URL-safe characters only

```json
"version": "1.0.0"
```
- **Purpose**: Semantic version number of your app (Major.Minor.Patch)
- **Usage**: Displayed in app stores and used for version management
- **Format**: Follows Semantic Versioning (semver)

### 2. **Display Settings**

```json
"orientation": "portrait"
```
- **Purpose**: Screen orientation lock for the app
- **Options**: 
  - `"portrait"` - Only portrait mode (locked)
  - `"landscape"` - Only landscape mode (locked)
  - `"default"` - Allows both orientations
- **Usage in Project**: NoticeBoard is locked to portrait mode only

```json
"icon": "./assets/png_log.png"
```
- **Purpose**: App icon displayed on the device home screen
- **Path**: Relative path from project root
- **Requirements**: 
  - iOS: 1024x1024px PNG
  - Android: 1024x1024px PNG
  - Should be square, no transparency for best results
- **Usage**: Uses `png_log.png` from assets folder as the app icon

```json
"userInterfaceStyle": "light"
```
- **Purpose**: Controls the default UI style (light/dark mode)
- **Options**: 
  - `"light"` - Always light mode
  - `"dark"` - Always dark mode
  - `"automatic"` - Follows system preference
- **Usage**: App is set to always use light mode (though the app implements its own theme system)

```json
"newArchEnabled": true
```
- **Purpose**: Enables React Native's New Architecture (Fabric + TurboModules)
- **Benefits**: Better performance, improved memory management, better interoperability
- **Note**: Requires compatible native modules and React Native 0.68+

---

## Subsections

### 1. **splash** Section

```json
"splash": {
  "image": "./assets/png_log.png",
  "resizeMode": "contain",
  "backgroundColor": "#000000"
}
```

- **Purpose**: Configures the splash screen shown when the app launches

**Properties:**
- `image`: Path to the splash screen image (uses the same logo as icon)
- `resizeMode`: How the image is resized
  - `"contain"` - Scales to fit while maintaining aspect ratio (no cropping)
  - `"cover"` - Scales to fill screen (may crop)
  - `"native"` - Uses native sizing
- `backgroundColor`: Background color behind the image (black in this case)

**Usage**: When users open the app, they see the NotiFy logo centered on a black background while the app loads.

---

### 2. **plugins** Section

```json
"plugins": [
  "expo-web-browser",
  [
    "expo-media-library",
    {
      "photosPermission": "Allow $(PRODUCT_NAME) to access your photos.",
      "savePhotosPermission": "Allow $(PRODUCT_NAME) to save photos.",
      "isAccessMediaLocationEnabled": true
    }
  ],
  [
    "expo-file-system",
    {
      "androidPermissions": [
        "READ_EXTERNAL_STORAGE",
        "WRITE_EXTERNAL_STORAGE"
      ]
    }
  ]
]
```

- **Purpose**: Configures native modules and their permissions/capabilities

**Plugin 1: expo-web-browser**
- **Purpose**: Opens URLs in an in-app browser
- **Usage**: Allows the app to open web links without leaving the app
- **Configuration**: No additional config needed (simple string format)

**Plugin 2: expo-media-library**
- **Purpose**: Access to device's photo/video library
- **Configuration**:
  - `photosPermission`: Permission message for reading photos
    - `$(PRODUCT_NAME)` is a variable that gets replaced with the app name ("NotiFy")
  - `savePhotosPermission`: Permission message for saving photos
  - `isAccessMediaLocationEnabled`: Allows access to photo location metadata
- **Usage in Project**: Used for saving notice attachments/images to the device gallery

**Plugin 3: expo-file-system**
- **Purpose**: Access to device file system
- **Configuration**:
  - `androidPermissions`: Android-specific permissions required
    - `READ_EXTERNAL_STORAGE`: Read files from device storage
    - `WRITE_EXTERNAL_STORAGE`: Write files to device storage
- **Usage in Project**: Used for file operations like saving/downloading notice attachments

---

### 3. **ios** Section

```json
"ios": {
  "supportsTablet": true,
  "bundleIdentifier": "com.mumtaz666raza.noticeboard",
  "infoPlist": {
    "NSPhotoLibraryUsageDescription": "Allow NotiFy to save notices to your photo gallery.",
    "NSPhotoLibraryAddUsageDescription": "Allow NotiFy to save files to your photo library."
  }
}
```

- **Purpose**: iOS-specific configuration for building and deploying to App Store

**Properties:**

- `supportsTablet`: `true`
  - **Purpose**: Indicates the app is optimized for iPad
  - **Effect**: App can run on both iPhone and iPad with proper layout scaling

- `bundleIdentifier`: `"com.mumtaz666raza.noticeboard"`
  - **Purpose**: Unique identifier for the app on iOS
  - **Format**: Reverse domain notation (com.company.appname)
  - **Usage**: Used by Apple's App Store, required for distribution
  - **Uniqueness**: Must be unique across all apps in the App Store

- `infoPlist`: Custom Info.plist entries
  - **Purpose**: Adds custom keys to iOS Info.plist file
  - `NSPhotoLibraryUsageDescription`: Permission description shown when app requests photo library access
  - `NSPhotoLibraryAddUsageDescription`: Permission description for saving photos
  - **Note**: iOS requires user-facing descriptions for all privacy permissions

---

### 4. **android** Section

```json
"android": {
  "adaptiveIcon": {
    "foregroundImage": "./assets/png_log.png",
    "backgroundColor": "#000000"
  },
  "edgeToEdgeEnabled": true,
  "package": "com.mumtaz666raza.noticeboard",
  "googleServicesFile": "./google-services.json",
  "permissions": [
    // ... extensive permission list
  ]
}
```

- **Purpose**: Android-specific configuration for building and deploying to Google Play Store

**Properties:**

- `adaptiveIcon`:
  - **Purpose**: Android adaptive icon (Android 8.0+)
  - `foregroundImage`: Icon image that adapts to different shapes (square, circle, rounded square)
  - `backgroundColor`: Background color visible when icon is masked
  - **Usage**: Modern Android devices show icons in various shapes - this ensures the logo looks good on all

- `edgeToEdgeEnabled`: `true`
  - **Purpose**: Enables edge-to-edge display (content extends behind system bars)
  - **Effect**: App content can extend into status bar and navigation bar areas
  - **Benefit**: Modern, immersive UI experience

- `package`: `"com.mumtaz666raza.noticeboard"`
  - **Purpose**: Unique package name (similar to bundle identifier on iOS)
  - **Usage**: Identifies the app on Google Play Store
  - **Uniqueness**: Must be unique across all apps in Play Store

- `googleServicesFile`: `"./google-services.json"`
  - **Purpose**: Path to Google Services configuration file
  - **Usage**: Required for Firebase/Google services integration (push notifications, analytics, etc.)
  - **File**: Contains Firebase project configuration

- `permissions`: Array of Android permissions
  - **Purpose**: Declares all permissions the app needs
  - **Permissions Used**:
    - **Storage Permissions**:
      - `READ_EXTERNAL_STORAGE`: Read files from device
      - `WRITE_EXTERNAL_STORAGE`: Write files to device
      - `READ_MEDIA_IMAGES`: Read images (Android 13+)
      - `READ_MEDIA_VIDEO`: Read videos (Android 13+)
      - `READ_MEDIA_AUDIO`: Read audio files (Android 13+)
      - `READ_MEDIA_VISUAL_USER_SELECTED`: Partial media access (Android 14+)
    - **Location Permission**:
      - `ACCESS_MEDIA_LOCATION`: Access location data embedded in media files
    - **Network Permission**:
      - `INTERNET`: Access the internet (required for API calls)
  - **Note**: Some permissions appear multiple times (both with and without `android.permission.` prefix) - this is redundant but harmless

---

### 5. **web** Section

```json
"web": {
  "favicon": "./assets/png_log.png"
}
```

- **Purpose**: Web-specific configuration (when running app in a browser)

**Properties:**

- `favicon`: Path to favicon image
  - **Purpose**: Icon displayed in browser tabs
  - **Usage**: Uses the same logo as the app icon
  - **Note**: Expo supports building web versions of React Native apps

---

### 6. **runtimeVersion** Section

```json
"runtimeVersion": {
  "policy": "appVersion"
}
```

- **Purpose**: Defines runtime versioning strategy for OTA (Over-The-Air) updates

**Properties:**

- `policy`: `"appVersion"`
  - **Purpose**: Strategy for determining runtime version
  - **Meaning**: Uses the `version` field (1.0.0) as the runtime version
  - **Effect**: 
    - All updates with the same version (1.0.0) are compatible
    - When version changes (e.g., to 1.0.1), a new runtime is created
    - Users on old versions receive updates matching their runtime version

**Alternative Policies:**
- `"sdkVersion"`: Use Expo SDK version
- `"nativeVersion"`: Use native app version
- `"fingerprint"`: Auto-generated based on native code

---

### 7. **updates** Section

```json
"updates": {
  "url": "https://u.expo.dev/8c302c12-9db5-4156-be3f-9e39c20a0886"
}
```

- **Purpose**: Configures Expo Updates (OTA update service)

**Properties:**

- `url`: Expo Updates service URL
  - **Purpose**: Endpoint where the app checks for and downloads updates
  - **Format**: Expo's Updates service URL with unique project ID
  - **Usage**: 
    - Allows pushing JavaScript updates without rebuilding native apps
    - Updates are delivered over-the-air (OTA)
    - Users get bug fixes and new features without downloading from app stores

**How It Works:**
1. You publish an update: `eas update --branch production`
2. App checks this URL on launch
3. If an update is available, it downloads and applies it
4. Users get the latest JavaScript code without app store approval

---

## Summary

The `expo` section in `app.json` is the central configuration hub for:

1. **App Identity**: Name, version, icons, branding
2. **Platform-Specific Settings**: iOS, Android, Web configurations
3. **Native Features**: Plugins, permissions, capabilities
4. **User Experience**: Splash screen, orientation, UI style
5. **Distribution**: Bundle identifiers, package names
6. **Updates**: OTA update configuration

Each subsection serves a specific purpose in configuring how the NotiFy/NoticeBoard app appears, functions, and is distributed across different platforms. The configuration enables features like file access, media library access, push notifications (via Google Services), and over-the-air updates.

---

## Related Files

- **eas.json**: EAS Build and Submit configuration (build profiles, submission settings)
- **package.json**: NPM dependencies including all Expo packages used
- **google-services.json**: Firebase/Google Services configuration (referenced in android section)




