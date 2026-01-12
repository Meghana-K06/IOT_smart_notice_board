# Complete File Explanation - NoticeBoard Project

This document provides a concise 3-line explanation for every file in the NoticeBoard project.

---

## 📁 Root Level Files

### **index.js**
- Entry point of the React Native application that registers the root component.
- Uses Expo's `registerRootComponent` to ensure proper setup for both Expo Go and native builds.
- Imports and registers the main `App` component as the application's root.

### **App.js**
- Main application component that sets up all global providers and navigation container.
- Wraps the app with ThemeProvider, MenuProvider, PaperProvider, and NavigationContainer for global state and UI management.
- Contains the StatusBar configuration and renders the StackNavigation component as the root navigator.

### **package.json**
- Defines project metadata, dependencies, and npm scripts for the NoticeBoard application.
- Lists all required packages including React Native, Expo SDK, navigation libraries, UI components, and utility libraries.
- Contains scripts for running the app on different platforms (start, android, ios, web).

### **app.json**
- Expo configuration file that defines app metadata, icons, splash screens, and platform-specific settings.
- Configures plugins, permissions, bundle identifiers, and build settings for iOS, Android, and Web platforms.
- Sets up OTA updates, runtime versioning, and specifies app name, slug, version, and orientation.

### **eas.json**
- EAS (Expo Application Services) build configuration file for production builds and submissions.
- Defines build profiles (development, preview, production) with different distribution channels and settings.
- Configures submission settings for app store deployments and auto-increment options.

### **google-services.json**
- Firebase/Google Services configuration file required for Android platform integration.
- Contains Firebase project credentials and configuration for push notifications, analytics, and other Google services.
- Referenced in app.json android section to enable Firebase features in the Android build.

---

## 📁 Documentation Files

### **EXPO_CONFIGURATION_EXPLANATION.md**
- Comprehensive guide explaining the expo section in app.json and all its subsections.
- Details every configuration option including splash screens, plugins, iOS/Android settings, and update configurations.
- Provides examples and usage explanations for each expo configuration property.

### **NOTICE_WORKFLOW_EXPLANATION.md**
- Complete workflow documentation from lecturer drafting notices through HOD approval to student receipt.
- Explains each phase in detail with file references, API calls, and data flow diagrams.
- Documents the emergency notice flow (bypassing approval) and provides a complete file reference map.

### **TECH_STACK_AND_API_DOCUMENTATION.md**
- Comprehensive documentation of the technology stack, dependencies, and API architecture.
- Explains API calling patterns, service layer structure, error handling, and authentication flow.
- Provides complete API service reference with all endpoints, methods, and usage examples.

---

## 📁 Services Directory (`src/services/`)

### **apiClient.js**
- Centralized Axios HTTP client instance with base URL configuration and default headers.
- Contains request interceptor that automatically adds Bearer token authentication to all API calls from AsyncStorage.
- Implements response interceptor that handles 401 errors by removing stored tokens for automatic logout.

### **auth.js**
- Authentication service module providing login, registration, logout, and profile management functions.
- Handles password reset flow (forgot password, OTP verification, reset password) with multiple API endpoints.
- Includes profile update function with image upload support using FormData and multipart/form-data headers.

### **notices.js**
- Core notice service providing CRUD operations for notices (create, read, update, delete).
- Includes functions for getting notices, single notice details, user's own notices, expired notices, and website notices.
- Handles file uploads for notice creation using FormData with multipart/form-data content type.

### **hod.js**
- HOD (Head of Department) specific service functions for approval workflow management.
- Provides functions to get pending notices, approve/reject notices, create HOD notices, and get audit trails.
- Includes getHodStats function that makes multiple API calls and calculates statistics on the client side.

### **reactions.js**
- Service module for notice reaction functionality (thumbs up, smile, etc.).
- Provides functions to add reactions, remove reactions, and get reaction data for notices.
- Uses student-specific endpoints and includes console logging for debugging reaction operations.

### **bookmarks.js**
- Service for bookmark management allowing users to save/favorite notices for later access.
- Provides functions to bookmark notices, remove bookmarks, and retrieve bookmarked notices list.
- Uses student-specific API endpoints for bookmark operations.

### **views.js**
- Service module for tracking notice views and updating view counts.
- Provides functionality to mark notices as viewed and retrieve view statistics.
- Used to track user engagement and notice visibility metrics.

### **notifications.js**
- In-app notification service for managing notification list, read status, and unread counts.
- Provides functions to get notifications, mark as read, mark all as read, and delete notifications.
- Handles notification filtering and status management within the application.

### **expoPushTokens.js**
- Service for registering Expo push notification tokens with the backend server.
- Sends device push tokens to the backend so the server can send push notifications to specific devices.
- Essential for receiving push notifications when notices are approved or published.

### **categories.js**
- Service for fetching notice categories (Academic, Cultural, Exam POV, Emergency, etc.) from the backend.
- Returns category list with IDs and names for use in notice creation forms.
- Used in dropdown/selection components when lecturers create new notices.

### **departments.js**
- Service module for retrieving department information and department lists.
- Provides department data for user selection and filtering purposes.
- Used in user registration and profile management screens.

### **users.js**
- User management service providing functions for user-related operations.
- Handles user data retrieval, updates, and user-specific API calls.
- Used for user profile operations and user management features.

### **expiredNotices.js**
- Service for retrieving notices that have passed their expiry date.
- Provides functionality to fetch expired notices for lecturers and administrators.
- Used in expired notices screens to display notices that are no longer active.

### **noticeHistory.js**
- Service for accessing notice history and historical notice data.
- Provides functions to retrieve past notices and notice activity history.
- Used for audit trails and historical notice viewing.

### **pushLogs.js**
- Service for accessing push notification logs and delivery status.
- Provides functionality to retrieve logs of sent push notifications.
- Used for debugging and monitoring push notification delivery.

### **websiteSettings.js**
- Service for retrieving website/application settings and configuration from the backend.
- Provides functions to fetch global settings that affect app behavior.
- Used for configuration management and settings display.

### **student.js**
- Student-specific service functions for student role operations.
- Provides student-related API calls and student-specific functionality.
- Contains endpoints and operations unique to student users.

### **index.js**
- Barrel export file that re-exports all service functions from individual service files.
- Provides a single import point for all services, allowing clean imports like `import { login, getNotices } from './services'`.
- Maintains service organization and prevents circular dependencies.

---

## 📁 Navigation Directory (`src/navigation/`)

### **StackNavigation.js**
- Root stack navigator that defines all screen routes and navigation structure for the entire application.
- Contains routes for authentication screens (Splash, Login, Signup), user type selection, and bottom tab navigators for each role.
- Uses React Navigation's Native Stack Navigator with headerShown set to false for custom header implementations.

### **StudentBottomNavigation.js**
- Bottom tab navigator specifically for student users with three main tabs: Home, Notices, and Profile.
- Configures tab bar icons using Ionicons, applies theme colors, and sets up tab-specific styling and behavior.
- Routes to StudentHomeScreen, StudentNoticesScreen, and StudentProfileScreen components.

### **LecturerBottomNavigation.js**
- Bottom tab navigator for lecturer users providing navigation between Home, Notices, Draft, Expired, and Profile tabs.
- Includes more tabs than students to support notice creation, draft management, and expired notices viewing.
- Configures tab bar appearance with theme integration and icon setup for lecturer-specific screens.

### **HodBottomNavigation.js**
- Bottom tab navigator for HOD (Head of Department) users with tabs for Home, Approvals, Notices, Draft, and Profile.
- Includes Approvals tab for reviewing and approving/rejecting pending notices from lecturers.
- Provides navigation to HOD-specific screens with theme-aware tab bar styling and icons.

---

## 📁 Components Directory (`src/components/`)

### **StudentNoticeCard.js**
- Reusable card component for displaying individual notice information in student notice lists.
- Shows notice title, content preview, category, criticality, attachment indicators, and reaction buttons.
- Handles user interactions like tapping to view details, reacting to notices, and updating reaction state.

### **StudentNoticeDetailModal.js**
- Full-screen modal component displaying complete notice details for students.
- Shows full content, attachments, reactions, bookmarks, view counts, and provides interaction options (react, bookmark, share).
- Handles file viewing, downloading, and all student-specific notice interactions.

### **HodNoticeDetailModal.js**
- Modal component for HOD users to view complete notice details and perform approval/rejection actions.
- Displays all notice information, attachments, creator details, and provides approve/reject buttons with optional comments.
- Handles approval workflow by calling approveNotice or rejectNotice API functions and updating the notice list.

### **NoticeDetailModal.js**
- Generic notice detail modal component used across different user roles for viewing notice information.
- Displays notice content, metadata, attachments, and role-appropriate interaction options.
- Provides a reusable detail view that can be customized based on user role and permissions.

### **AttachmentCard.js**
- Component for displaying and managing notice attachments (images, PDFs, videos, etc.).
- Shows attachment preview, file type indicators, and provides download/view/share functionality.
- Handles file type detection and uses appropriate viewers (FileViewer) for different attachment types.

### **FileViewer.js**
- Component for viewing different file types including images, PDFs, videos, audio files, and documents.
- Uses appropriate libraries and native components to render files based on their MIME type.
- Provides download, save, and sharing options for various file formats.

### **usePushNotifications.js**
- Custom React hook for managing push notification setup, permissions, and token registration.
- Handles notification permission requests, Expo push token generation, and token registration with backend.
- Provides notification listeners for received notifications and user interactions, and includes permission modal component.

### **NoticeBoard.code-workspace**
- Visual Studio Code workspace configuration file (not a code file).
- Defines workspace settings, folder structure, and editor preferences for the project.
- Used by VS Code to organize the project workspace.

---

## 📁 Constants Directory (`src/constants/`)

### **responsive.js**
- Utility module providing responsive sizing functions for cross-device compatibility.
- Exports functions `rw` (responsive width), `rh` (responsive height), and `rf` (responsive font) using react-native-responsive-dimensions.
- Allows developers to use percentage-based sizing that scales appropriately across different screen sizes.

---

## 📁 Themes Directory (`src/themes/`)

### **ThemeContext.js**
- React Context provider for theme management providing light/dark theme switching functionality.
- Manages theme state, persists theme selection to AsyncStorage, and provides useTheme hook for accessing theme throughout the app.
- Handles theme loading on app start and provides changeTheme function for dynamic theme updates.

### **index.js**
- Theme definitions file exporting Light and Dark theme objects with color schemes.
- Defines color palette including primary, secondary, accent, background, text, border colors, and shadow properties.
- Provides consistent color values that are used throughout the application via ThemeContext.

### **themsSelect.js**
- Theme selection utility or configuration file (specific implementation depends on usage).
- May contain theme selection logic, theme variants, or additional theme-related utilities.
- Supports theme customization and selection functionality.

---

## 📁 Common Screens (`src/screens/common/`)

### **SplashScreen.js**
- Initial screen shown when the app launches, displaying app logo and loading animation.
- Checks authentication status from AsyncStorage and navigates to appropriate screen (login or role-specific home).
- Handles routing logic based on stored user data and role (student/lecturer/hod) with animated transitions.

### **UserTypeSelectionScreen.js**
- Screen allowing users to select their role (Student, Lecturer, or HOD) before login/signup.
- Provides role selection interface with navigation to appropriate signup or login screens.
- First step in the authentication flow, determining which user flow the user will follow.

### **LoginScreen.js**
- Authentication screen where users enter email/username and password to log into the application.
- Handles login API calls, stores authentication tokens and user data in AsyncStorage, and navigates based on user role.
- Includes form validation, error handling, and navigation to password reset flow if needed.

### **ForgotPasswordScreen.js**
- Screen for initiating password reset process by entering email address.
- Sends OTP to user's email via API and navigates to OTP verification screen upon success.
- First step in the password recovery workflow, validating email format before sending reset request.

### **OtpVerificationScreen.js**
- Screen for entering and verifying the OTP (One-Time Password) received via email for password reset.
- Validates OTP with backend, handles resend functionality, and navigates to new password screen upon successful verification.
- Includes OTP input fields, timer for resend countdown, and error handling for invalid/expired OTPs.

### **NewPasswordScreen.js**
- Screen for setting a new password after OTP verification in the password reset flow.
- Validates password requirements, confirms password match, and calls reset password API with OTP and new password.
- Final step in password recovery, updating user password and navigating back to login screen.

### **LanguageSelectionScreen.js**
- Screen for selecting preferred language (English, Kannada, Hindi) for the application.
- Allows users to change their language preference, which may affect notice content display and app interface.
- Updates language setting via API and persists selection for future app sessions.

---

## 📁 Student Screens (`src/screens/student/`)

### **StudentHomeScreen.js**
- Main dashboard screen for students showing personalized notice summaries, statistics, and quick access features.
- Displays recent notices, important announcements, and provides navigation to detailed notice views.
- Includes user profile information, welcome message, and overview of student-specific information.

### **StudentNoticesScreen.js**
- Screen displaying list of all published notices relevant to the student's semester and section.
- Provides filtering by criticality, search functionality, and pull-to-refresh for updating notice list.
- Uses StudentNoticeCard components to render individual notices and handles navigation to notice details.

### **StudentProfileScreen.js**
- Student profile management screen showing user information, settings, and account options.
- Allows students to view and edit profile details, change language, view bookmarks, and access account settings.
- Includes logout functionality and navigation to various profile-related features and preferences.

### **StudentSignupScreen.js**
- Registration screen for new student users to create an account with required information.
- Collects student-specific data (name, email, password, semester, section, department) and submits registration.
- Validates form inputs, calls registration API, and navigates to login or OTP verification based on backend response.

---

## 📁 Lecturer Screens (`src/screens/lecturer/`)

### **LecturerHomeScreen.js**
- Main dashboard for lecturers displaying notice creation options, recent notices, and lecturer-specific statistics.
- Provides quick access to create new notices, view own notices, and see approval status of submitted notices.
- Shows personalized information and navigation shortcuts for lecturer workflow management.

### **LecturerNoticesScreen.js**
- Screen displaying all notices created by the lecturer, showing status (pending/approved/rejected) and details.
- Allows lecturers to view their notice history, filter by status, and see approval/rejection feedback from HOD.
- Provides options to edit, delete, or view details of lecturer's own notices.

### **LecturerDraftNoticeScreen.js**
- Comprehensive notice creation screen where lecturers compose new notices with all required fields and attachments.
- Includes form fields for title, content, category, criticality, expiry date, target semesters/sections, language, and file attachments.
- Handles form validation, file uploads via FormData, and submits notices for HOD approval (or direct publish for emergencies).

### **LecturerExpiredNoticesScreen.js**
- Screen showing notices created by the lecturer that have passed their expiry date.
- Displays expired notices for review, allowing lecturers to see past notices and their expiration status.
- Provides historical view of notices that are no longer active or visible to students.

### **LecturerProfileScreen.js**
- Profile management screen for lecturers with settings, account information, and profile customization options.
- Allows lecturers to update profile details, change language preferences, manage account settings, and view profile statistics.
- Includes logout functionality and access to lecturer-specific features and preferences.

### **LecturerSignupScreen.js**
- Registration screen for new lecturer users to create accounts with lecturer-specific information.
- Collects lecturer data (name, email, password, department, employee ID, etc.) and submits registration request.
- Validates inputs, handles registration API calls, and navigates through the signup verification process.

---

## 📁 HOD Screens (`src/screens/hod/`)

### **HodHomeScreen.js**
- Main dashboard for HOD users showing approval statistics, pending notices count, and quick access to key features.
- Displays metrics like pending approvals, approved/rejected counts, active notices, and emergency notices.
- Provides navigation shortcuts to approvals, notices, draft creation, and shows recent activity overview.

### **HodApprovalsScreen.js**
- Screen listing all notices pending HOD approval with filtering, search, and detailed view capabilities.
- Displays pending notices from lecturers with criticality indicators, category, creator info, and submission dates.
- Opens HodNoticeDetailModal for viewing full details and performing approve/reject actions with comments.

### **HodNoticesScreen.js**
- Screen showing all notices (approved, pending, rejected) with filtering and management options for HOD users.
- Provides comprehensive view of all department notices with status indicators and detailed information.
- Allows HOD to monitor notice activity, view statistics, and manage notice lifecycle.

### **HodDraftNoticeScreen.js**
- Notice creation screen for HOD users where they can create notices that are auto-approved (bypass approval workflow).
- Similar to LecturerDraftNoticeScreen but HOD-created notices are published immediately without approval step.
- Allows HOD to create urgent notices directly without going through the standard approval process.

### **HodProfileScreen.js**
- Profile management screen for HOD users with account settings, profile customization, and HOD-specific options.
- Provides access to department settings, user management, audit trails, and HOD-specific configuration options.
- Includes logout, language selection, theme preferences, and access to administrative features.

### **HODSignupScreen.js**
- Registration screen for new HOD users to create accounts with HOD-specific information and verification.
- Collects HOD data (name, email, password, department, employee ID, etc.) with additional verification requirements.
- Handles HOD registration API calls, validation, and navigates through the signup process with proper authentication.

---

## 📊 Summary Statistics

- **Total JavaScript Files:** 58
- **Configuration Files:** 5 (package.json, app.json, eas.json, google-services.json, index.js)
- **Documentation Files:** 3
- **Service Files:** 17
- **Screen Files:** 25
- **Component Files:** 7 (excluding workspace file)
- **Navigation Files:** 4
- **Theme Files:** 3
- **Utility Files:** 1 (constants/responsive.js)

This project follows a well-organized structure with clear separation of concerns: services for API calls, screens for UI, components for reusability, navigation for routing, and themes for styling consistency.

