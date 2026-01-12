# Complete Tech Stack & API Function Calling Guide

This document provides comprehensive information about the technology stack used in the NoticeBoard application and detailed explanations of API function calling patterns.

---

## 📋 Table of Contents

1. [Technology Stack Overview](#technology-stack-overview)
2. [Core Framework & Runtime](#core-framework--runtime)
3. [Navigation System](#navigation-system)
4. [UI/UX Libraries](#uiux-libraries)
5. [State Management](#state-management)
6. [API Architecture](#api-architecture)
7. [API Client Configuration](#api-client-configuration)
8. [API Calling Patterns](#api-calling-patterns)
9. [Service Layer Structure](#service-layer-structure)
10. [Error Handling Patterns](#error-handling-patterns)
11. [File Upload Patterns](#file-upload-patterns)
12. [Authentication Flow](#authentication-flow)
13. [Complete API Service Reference](#complete-api-service-reference)

---

## Technology Stack Overview

### **Platform:** React Native with Expo
- **Framework:** React Native 0.81.4
- **React Version:** 19.1.0
- **Expo SDK:** ~54.0.12
- **Build System:** Expo CLI / EAS Build
- **Language:** JavaScript (ES6+)

---

## Core Framework & Runtime

### **1. React & React Native**
```
react: 19.1.0
react-native: 0.81.4
```
- **Purpose:** Core UI framework
- **Features Used:**
  - Functional components with Hooks
  - useState, useEffect, useContext
  - React Context API for theme management
  - Custom hooks for notifications

### **2. Expo**
```
expo: ~54.0.12
```
- **Purpose:** Development platform and tooling
- **Key Features:**
  - Expo Go for development
  - EAS Build for production builds
  - Expo Updates for OTA updates
  - Managed workflow (no native code compilation needed during development)

**Expo Modules Used:**
- `expo-constants` - App configuration access
- `expo-device` - Device information
- `expo-updates` - Over-the-air updates
- `expo-status-bar` - Status bar control

---

## Navigation System

### **React Navigation**
```
@react-navigation/native: ^7.1.17
@react-navigation/native-stack: ^7.3.26
@react-navigation/bottom-tabs: ^7.4.7
```

**Architecture:**
- **Stack Navigator:** For screen transitions (login, signup, detail screens)
- **Tab Navigator:** For bottom navigation (Home, Notices, Profile)
- **Navigation Container:** Wraps entire app (`App.js`)

**File Structure:**
```
src/navigation/
├── StackNavigation.js          # Main stack navigator
├── StudentBottomNavigation.js  # Student tab navigator
├── LecturerBottomNavigation.js # Lecturer tab navigator
└── HodBottomNavigation.js      # HOD tab navigator
```

**Dependencies:**
- `react-native-gesture-handler` - Gesture recognition
- `react-native-reanimated` - Smooth animations
- `react-native-screens` - Native screen management
- `react-native-safe-area-context` - Safe area handling

---

## UI/UX Libraries

### **1. React Native Paper**
```
react-native-paper: ^5.14.5
```
- **Purpose:** Material Design component library
- **Usage:** Provides consistent UI components
- **Provider:** Wraps app in `App.js` as `PaperProvider`

### **2. Ionicons (via Expo)**
```
@expo/vector-icons: ^15.0.2
```
- **Purpose:** Icon library
- **Usage:** `<Ionicons name="icon-name" size={20} color={theme.accent} />`
- **Icon Set:** Ionicons (Ionic Framework icons)

### **3. Popup Menu**
```
react-native-popup-menu: ^0.18.0
```
- **Purpose:** Context menus and popup actions
- **Provider:** `MenuProvider` in `App.js`

### **4. Responsive Dimensions**
```
react-native-responsive-dimensions: ^3.1.1
```
- **Purpose:** Responsive sizing across devices
- **Usage:** 
  ```javascript
  import { rw, rh, rf } from '../constants/responsive';
  // rw = responsive width, rh = responsive height, rf = responsive font
  ```

### **5. Date/Time Picker**
```
@react-native-community/datetimepicker: ^8.4.5
```
- **Purpose:** Date and time selection
- **Platform:** Native pickers for iOS and Android

---

## State Management

### **1. React Context API**
**File:** `src/themes/ThemeContext.js`

- **Purpose:** Theme management (colors, styles)
- **Pattern:** Provider/Consumer pattern
- **Usage:**
  ```javascript
  const { theme, changeTheme } = useTheme();
  ```

### **2. React Hooks (Local State)**
- **useState:** Component-level state
- **useEffect:** Side effects, API calls
- **useRef:** Refs for inputs, animations
- **useCallback:** Memoized callbacks
- **useContext:** Access context values

### **3. AsyncStorage (Persistent Storage)**
```
@react-native-async-storage/async-storage: ^2.2.0
```
- **Purpose:** Local data persistence
- **Stored Data:**
  - Authentication tokens
  - User data
  - Theme preferences
  - Notification permissions

---

## API Architecture

### **HTTP Client: Axios**
```
axios: ^1.12.2
```

**Base Configuration:**
- **Base URL:** `https://smartnoticeboard.codersalpha.com/api`
- **Default Headers:**
  - `Content-Type: application/json`
  - `Accept: application/json`

### **API Client Structure**

**File:** `src/services/apiClient.js`

```javascript
import axios from 'axios';
import AsyncStorage from '@react-native-async-storage/async-storage';

const API_BASE_URL = 'https://smartnoticeboard.codersalpha.com/api';

const apiClient = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
});
```

---

## API Client Configuration

### **1. Request Interceptor**

**Purpose:** Automatically add authentication token to all requests

```javascript
apiClient.interceptors.request.use(
  async (config) => {
    const token = await AsyncStorage.getItem('auth_token');
    if (token) {
      config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
  },
  (error) => Promise.reject(error)
);
```

**How it works:**
1. Intercepts every outgoing request
2. Retrieves token from AsyncStorage
3. Adds `Authorization: Bearer <token>` header
4. Continues with the request

### **2. Response Interceptor**

**Purpose:** Handle authentication errors globally

```javascript
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      await AsyncStorage.removeItem('auth_token');
      // Navigate to login screen (can be implemented)
    }
    return Promise.reject(error);
  }
);
```

**How it works:**
1. Intercepts all responses (success and error)
2. On 401 (Unauthorized): Removes token from storage
3. Rejects promise with error (handled by calling code)

---

## API Calling Patterns

### **Pattern 1: Simple GET Request**

```javascript
// Service file: src/services/notices.js
export const getNotices = (params) => {
  return apiClient.get('/notices', { params });
};

// Usage in component:
const response = await getNotices({ page: 1 });
const notices = response.data.data;
```

**Breakdown:**
- `apiClient.get(url, config)` - GET request
- `{ params }` - Query parameters (e.g., `?page=1`)
- Returns: Axios response object
- Data access: `response.data.data` (Laravel standard format)

### **Pattern 2: GET with Path Parameter**

```javascript
// Service file
export const getNotice = (id) => {
  return apiClient.get(`/notices/${id}`);
};

// Usage:
const response = await getNotice(123);
const notice = response.data.data;
```

### **Pattern 3: POST with JSON Body**

```javascript
// Service file: src/services/auth.js
export const login = (credentials) => {
  return apiClient.post('/login', credentials);
};

// Usage:
const response = await login({
  email: 'user@example.com',
  password: 'password123'
});
const token = response.data.data.token;
```

**Breakdown:**
- `apiClient.post(url, data)` - POST request
- Second parameter: Request body (automatically JSON stringified)
- Headers: `Content-Type: application/json` (default)

### **Pattern 4: POST with FormData (File Upload)**

```javascript
// Service file: src/services/notices.js
export const createNotice = (formData) => {
  return apiClient.post('/notices', formData, {
    headers: { 'Content-Type': 'multipart/form-data' }
  });
};

// Usage in component:
const formData = new FormData();
formData.append('title', 'Notice Title');
formData.append('file', {
  uri: file.uri,
  type: 'image/jpeg',
  name: 'photo.jpg'
});

const response = await createNotice(formData);
```

**Breakdown:**
- `FormData` object for file uploads
- Override headers: `Content-Type: multipart/form-data`
- File object structure: `{ uri, type, name }`

### **Pattern 5: PUT Request (Update)**

```javascript
// Service file: src/services/notices.js
export const updateNotice = (id, data) => {
  return apiClient.put(`/notices/${id}`, data);
};

// Usage:
const response = await updateNotice(123, {
  title: 'Updated Title',
  content: 'Updated content'
});
```

### **Pattern 6: DELETE Request**

```javascript
// Service file: src/services/notices.js
export const deleteNotice = (id) => {
  return apiClient.delete(`/notices/${id}`);
};

// Usage:
await deleteNotice(123);
```

### **Pattern 7: Complex Service Function (Multiple API Calls)**

```javascript
// Service file: src/services/hod.js
export const getHodStats = async () => {
  try {
    // Multiple parallel API calls
    const [allNoticesRes, pendingRes] = await Promise.all([
      apiClient.get('/hod/all-notices'),
      apiClient.get('/hod/pending-notices')
    ]);

    // Process data
    const allNotices = allNoticesRes.data.data.data || allNoticesRes.data.data || [];
    const pendingNotices = pendingRes.data.data.data || pendingRes.data.data || [];

    // Calculate stats
    const stats = {
      pending_approvals: pendingNotices.length,
      // ... more calculations
    };

    // Return formatted response
    return {
      data: {
        success: true,
        data: stats
      }
    };
  } catch (error) {
    throw error;
  }
};
```

**Breakdown:**
- `Promise.all()` for parallel requests
- Data transformation
- Error handling with try/catch
- Returns formatted object matching API response structure

---

## Service Layer Structure

### **Directory Structure**
```
src/services/
├── apiClient.js          # Axios instance configuration
├── index.js              # Barrel exports (single import point)
├── auth.js               # Authentication services
├── notices.js            # Notice CRUD operations
├── hod.js                # HOD-specific operations
├── reactions.js          # Reaction management
├── bookmarks.js          # Bookmark management
├── views.js              # View tracking
├── notifications.js      # In-app notifications
├── expoPushTokens.js     # Push notification tokens
├── categories.js         # Category management
├── departments.js        # Department data
├── users.js              # User management
├── expiredNotices.js     # Expired notices
├── noticeHistory.js      # Notice history
├── pushLogs.js           # Push notification logs
└── websiteSettings.js    # Website settings
```

### **Barrel Export Pattern**

**File:** `src/services/index.js`

```javascript
export * from './auth';
export * from './departments';
export * from './categories';
export * from './notices';
export * from './hod';
export * from './users';
export * from './reactions';
export * from './views';
export * from './bookmarks';
export * from './notifications';
export * from './expoPushTokens';
export * from './expiredNotices';
export * from './pushLogs';
export * from './noticeHistory';
export * from './websiteSettings';
```

**Usage in components:**
```javascript
// Single import for all services
import { 
  login, 
  getNotices, 
  approveNotice,
  reactToNotice 
} from '../../services';
```

**Benefits:**
- Clean imports
- Single source of truth
- Easy to maintain
- Prevents circular dependencies

---

## Error Handling Patterns

### **Pattern 1: Try/Catch with Status Code Handling**

```javascript
// Component usage
try {
  const response = await createNotice(formData);
  if (response.data.success) {
    Alert.alert('Success', 'Notice created successfully!');
  }
} catch (error) {
  if (error.response?.status === 422) {
    // Validation errors
    const errors = error.response?.data?.errors;
    const errorMessages = Object.values(errors).flat();
    Alert.alert('Validation Error', errorMessages.join('\n'));
  } else if (error.response?.status === 500) {
    Alert.alert('Server Error', 'Server encountered an error');
  } else if (error.response?.status === 401) {
    Alert.alert('Unauthorized', 'Please login again');
  } else if (!error.response) {
    Alert.alert('Network Error', 'Check your internet connection');
  } else {
    Alert.alert('Error', error.response?.data?.message || 'Something went wrong');
  }
}
```

### **Pattern 2: Service-Level Error Handling**

```javascript
// Service file: src/services/reactions.js
export const reactToNotice = async (noticeId, reactionType) => {
  console.log("📤 [API] reactToNotice:", { noticeId, reactionType });
  try {
    const res = await apiClient.post(`/student/notices/${noticeId}/react`, {
      reaction_type: reactionType,
    });
    console.log("✅ [API] reactToNotice success:", res.data);
    return res.data;
  } catch (error) {
    console.error("❌ [API] reactToNotice failed:", error.response?.data || error.message);
    throw error; // Re-throw for component handling
  }
};
```

### **Error Response Structure (Laravel Standard)**

```javascript
// Success Response
{
  success: true,
  data: { /* actual data */ },
  message: "Success message"
}

// Error Response (422 Validation)
{
  success: false,
  message: "Validation failed",
  errors: {
    email: ["The email field is required."],
    password: ["The password must be at least 8 characters."]
  }
}

// Error Response (Other)
{
  success: false,
  message: "Error message"
}
```

---

## File Upload Patterns

### **Pattern 1: Image Upload (Profile Picture)**

```javascript
// Service: src/services/auth.js
export const updateProfile = async (profileData) => {
  const formData = new FormData();
  
  // Text fields
  if (profileData.fullName) formData.append('full_name', profileData.fullName);
  if (profileData.email) formData.append('email', profileData.email);
  
  // Image file
  if (profileData.profileImage && profileData.profileImage.startsWith('file://')) {
    const uri = profileData.profileImage;
    const filename = uri.split('/').pop();
    const match = /\.(\w+)$/.exec(filename);
    const type = match ? `image/${match[1]}` : 'image/jpeg';
    
    formData.append('profile_picture', {
      uri: uri,
      name: filename,
      type: type
    });
  }
  
  const response = await apiClient.post('/profile/update', formData, {
    headers: { 'Content-Type': 'multipart/form-data' }
  });
  
  return response;
};
```

### **Pattern 2: Notice with Attachment**

```javascript
// Component usage
const formData = new FormData();

// Basic fields
formData.append('title', noticeForm.title.trim());
formData.append('content', noticeForm.content.trim());
formData.append('category_id', categoryId);

// File attachment
if (noticeForm.attachment) {
  formData.append('notice_type', noticeForm.attachmentType);
  
  const fileToUpload = {
    uri: noticeForm.attachment.uri,
    type: noticeForm.attachment.type || 'application/octet-stream',
    name: noticeForm.attachment.name || `file_${Date.now()}.${noticeForm.attachmentType}`,
  };
  
  formData.append('file', fileToUpload);
} else {
  formData.append('notice_type', 'text');
}

// Submit
const response = await createNotice(formData);
```

### **File Picker Libraries**

1. **expo-image-picker** - For images
   ```javascript
   const result = await ImagePicker.launchImageLibraryAsync({
     mediaTypes: ['images'],
     allowsEditing: true,
     quality: 0.8,
   });
   ```

2. **expo-document-picker** - For documents (PDF, videos, etc.)
   ```javascript
   const result = await DocumentPicker.getDocumentAsync({
     type: ['application/pdf'],
     copyToCacheDirectory: true,
   });
   ```

---

## Authentication Flow

### **1. Login Process**

```javascript
// Service: src/services/auth.js
export const login = (credentials) => {
  return apiClient.post('/login', credentials);
};

// Component usage
const handleLogin = async () => {
  try {
    const response = await login({ email, password });
    
    if (response.data.success) {
      const { token, user } = response.data.data;
      
      // Store token and user data
      await AsyncStorage.setItem('auth_token', token);
      await AsyncStorage.setItem('user_data', JSON.stringify(user));
      
      // Navigate based on role
      navigation.replace(`${user.role}BottomNavigation`);
    }
  } catch (error) {
    // Handle error
  }
};
```

### **2. Token Usage**

- **Storage:** AsyncStorage key `'auth_token'`
- **Header Format:** `Authorization: Bearer <token>`
- **Auto-injection:** Request interceptor adds token automatically
- **Expiration:** 401 response triggers token removal

### **3. Logout Process**

```javascript
// Service
export const logout = () => {
  return apiClient.post('/logout');
};

// Component usage
const handleLogout = async () => {
  try {
    await logout();
  } catch (error) {
    // Even if API fails, clear local data
  } finally {
    await AsyncStorage.clear();
    navigation.replace('Login');
  }
};
```

---

## Complete API Service Reference

### **Authentication Services** (`src/services/auth.js`)

| Function | Method | Endpoint | Purpose |
|----------|--------|----------|---------|
| `register(data)` | POST | `/register` | User registration |
| `login(credentials)` | POST | `/login` | User login |
| `studentLogin(credentials)` | POST | `/student-login` | Student-specific login |
| `logout()` | POST | `/logout` | User logout |
| `getProfile()` | GET | `/profile` | Get user profile |
| `updateProfile(profileData)` | POST | `/profile/update` | Update profile (with image) |
| `updateLanguage(language)` | PUT | `/update-language` | Update preferred language |
| `forgotPassword(email)` | POST | `/forgot-password` | Request password reset OTP |
| `verifyOtp(email, otp)` | POST | `/verify-otp` | Verify OTP |
| `resendOtp(email)` | POST | `/resend-otp` | Resend OTP |
| `resetPassword(...)` | POST | `/reset-password` | Reset password with OTP |
| `deleteProfilePicture()` | DELETE | `/profile/picture` | Delete profile picture |

### **Notice Services** (`src/services/notices.js`)

| Function | Method | Endpoint | Purpose |
|----------|--------|----------|---------|
| `getNotices(params)` | GET | `/notices` | Get published notices |
| `getNotice(id)` | GET | `/notices/{id}` | Get single notice |
| `getMyNotices()` | GET | `/my-notices` | Get user's notices |
| `createNotice(formData)` | POST | `/notices` | Create new notice |
| `updateNotice(id, data)` | PUT | `/notices/{id}` | Update notice |
| `deleteNotice(id)` | DELETE | `/notices/{id}` | Delete notice |
| `getExpiredNotices()` | GET | `/expired-notices` | Get expired notices |
| `getWebsiteNotices(deptId)` | GET | `/website/notices` | Get website notices |

### **HOD Services** (`src/services/hod.js`)

| Function | Method | Endpoint | Purpose |
|----------|--------|----------|---------|
| `getPendingNotices(params)` | GET | `/hod/pending-notices` | Get notices awaiting approval |
| `approveNotice(id, data)` | POST | `/hod/notices/{id}/approve` | Approve notice |
| `rejectNotice(id, data)` | POST | `/hod/notices/{id}/reject` | Reject notice |
| `addNoticeInfo(id, data)` | POST | `/hod/notices/{id}/add-info` | Add info to notice |
| `createHodNotice(formData)` | POST | `/hod/notices` | HOD creates notice (auto-approved) |
| `getAllHodNotices(params)` | GET | `/hod/all-notices` | Get all notices (all statuses) |
| `getAuditTrail(params)` | GET | `/hod/audit-trail` | Get audit trail |
| `getHodStats()` | GET | Multiple | Calculate HOD statistics |

### **Reaction Services** (`src/services/reactions.js`)

| Function | Method | Endpoint | Purpose |
|----------|--------|----------|---------|
| `reactToNotice(id, type)` | POST | `/student/notices/{id}/react` | Add reaction |
| `removeReaction(id)` | DELETE | `/student/notices/{id}/react` | Remove reaction |
| `getNoticeReactions(id)` | GET | `/student/notices/{id}/reactions` | Get reactions |

### **Other Services**

- **bookmarks.js:** Bookmark management
- **views.js:** View tracking
- **notifications.js:** In-app notifications
- **expoPushTokens.js:** Push token registration
- **categories.js:** Category listing
- **departments.js:** Department data
- **users.js:** User management
- **expiredNotices.js:** Expired notices
- **noticeHistory.js:** Notice history
- **pushLogs.js:** Push notification logs
- **websiteSettings.js:** Website settings

---

## API Response Format Standards

### **Success Response (Laravel Pattern)**
```javascript
{
  success: true,
  data: {
    // Single object or array
    id: 1,
    title: "Notice Title",
    // ... more fields
  },
  message: "Operation successful"
}

// Paginated Response
{
  success: true,
  data: {
    data: [ /* array of items */ ],
    current_page: 1,
    per_page: 15,
    total: 100,
    last_page: 7
  }
}
```

### **Error Response**
```javascript
{
  success: false,
  message: "Error message",
  errors: { /* validation errors object */ }
}
```

---

## Development Tools & Utilities

### **File System Access**
```
expo-file-system: ~19.0.17
react-native-fs: ^2.20.0
```
- File reading/writing
- Cache management
- Downloads

### **Media Library**
```
expo-media-library: ~18.2.0
```
- Access device photos/videos
- Save files to gallery

### **Notifications**
```
expo-notifications: ^0.32.12
```
- Push notifications
- Local notifications
- Notification handling

### **Other Expo Modules**
- `expo-av` - Audio/Video playback
- `expo-clipboard` - Clipboard operations
- `expo-sharing` - Share files/links
- `expo-web-browser` - In-app browser
- `expo-linking` - Deep linking
- `expo-device` - Device information

### **Utilities**
- `react-native-get-random-values` - Crypto random values
- `react-native-svg` - SVG rendering
- `react-native-webview` - WebView component

---

## Build & Deployment

### **Build Configuration**
- **EAS Build:** `eas.json` configured
- **Build Profiles:** development, preview, production
- **Platforms:** iOS, Android

### **App Configuration**
- **app.json:** Expo configuration
- **Package Name:** `com.mumtaz666raza.noticeboard`
- **Bundle ID (iOS):** `com.mumtaz666raza.noticeboard`

---

## Summary

### **Key Technologies:**
1. **React Native 0.81.4** - Core framework
2. **Expo SDK 54** - Development platform
3. **React Navigation 7** - Navigation system
4. **Axios 1.12.2** - HTTP client
5. **React Native Paper** - UI components
6. **AsyncStorage** - Local storage
7. **React Context API** - State management

### **API Architecture:**
- **Base URL:** `https://smartnoticeboard.codersalpha.com/api`
- **Authentication:** Bearer token (JWT)
- **Request Interceptor:** Auto-adds token
- **Response Interceptor:** Handles 401 errors
- **Service Layer:** Organized by feature
- **Barrel Exports:** Single import point

### **Patterns Used:**
- Service layer pattern
- Interceptor pattern (axios)
- Provider pattern (Context API)
- Barrel export pattern
- Try/catch error handling
- FormData for file uploads
- Promise.all for parallel requests

This architecture provides:
- ✅ Clean separation of concerns
- ✅ Reusable API functions
- ✅ Centralized error handling
- ✅ Automatic authentication
- ✅ Type-safe service layer
- ✅ Easy testing and maintenance

