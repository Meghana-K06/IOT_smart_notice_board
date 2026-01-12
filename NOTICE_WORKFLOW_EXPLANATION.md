# Complete Notice Workflow: From Drafting to Student Receipt

This document explains the complete workflow of how a notice flows from a Lecturer drafting it, through HOD approval, to students receiving it. It includes all the files involved at each step.

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Phase 1: Lecturer Drafts Notice](#phase-1-lecturer-drafts-notice)
3. [Phase 2: Notice Submission & Routing](#phase-2-notice-submission--routing)
4. [Phase 3: HOD Approval Process](#phase-3-hod-approval-process)
5. [Phase 4: Students Receive Notice](#phase-4-students-receive-notice)
6. [Emergency Notice Flow (Bypass Approval)](#emergency-notice-flow-bypass-approval)
7. [File Reference Map](#file-reference-map)

---

## Overview

The NoticeBoard application follows a structured workflow:

```
Lecturer → Draft Notice → Submit → [Emergency?] → [If No] → HOD Approval → [If Approved] → Published → Students Receive
                                                                    ↓
                                                              [If Rejected] → Lecturer Notified
```

**Key Decision Point:** If the notice is marked as "Emergency" category, it bypasses HOD approval and is published directly to students.

---

## Phase 1: Lecturer Drafts Notice

### 📁 **Primary File:** `src/screens/lecturer/LecturerDraftNoticeScreen.js`

### Step-by-Step Process:

#### **1. Screen Initialization**
- **Location:** Component mount (`useEffect`)
- **Action:** 
  - Fetches available categories from backend
  - Initializes form state with default values
  - Sets default expiry date (10 days from today)

```javascript
// Lines 89-91
useEffect(() => {
    fetchCategories();
}, []);
```

#### **2. Category Loading**
- **Function:** `fetchCategories()` (Lines 93-140)
- **Service Call:** `getCategories()` from `src/services/categories.js`
- **API Endpoint:** `GET /api/categories`
- **Purpose:** 
  - Loads predefined categories (Academic, Cultural, Exam POV, Emergency, etc.)
  - Maps category names to IDs for backend submission
  - Adds special handling for "Emergency" category (bypasses approval)
  - Allows "Custom" category creation

#### **3. Form State Management**
- **State Object:** `noticeForm` (Lines 25-37)
  - `title`: Notice title (required)
  - `content`: Notice content/body (required)
  - `category`: Selected category (required)
  - `customCategory`: Name if custom category selected
  - `criticality`: High/Moderate/Low (required)
  - `expiryDate`: Date when notice expires (required)
  - `language`: English/Kannada/Hindi
  - `semester`: Array of target semesters (required)
  - `section`: Array of target sections (required)
  - `attachmentType`: Type of attachment (image/video/audio/pdf/text/csv)
  - `attachment`: File object if attachment added

#### **4. Attachment Handling**
- **Location:** Attachment Modal (Lines 800-992)
- **File Pickers Used:**
  - `expo-image-picker`: For images
  - `expo-document-picker`: For all other file types (PDF, video, audio, text, CSV)
- **Process:**
  1. User selects attachment type from modal
  2. Appropriate file picker opens
  3. File metadata (URI, name, type, size) stored in state
  4. File preview shown to user
  5. File is added to FormData during submission

#### **5. Form Validation**
- **Function:** `validateForm()` (Lines 221-260)
- **Validates:**
  - Title and content are not empty
  - Category is selected
  - Custom category name if custom selected
  - Criticality level selected
  - Expiry date is valid and in the future
  - At least one semester selected
  - At least one section selected
- **Error Display:** Shows inline error messages below each field

#### **6. Submit Preparation**
- **Function:** `handleSubmit()` (Lines 264-443)
- **Decision Point:** Checks if category is "Emergency"
  - **Emergency:** Will bypass HOD approval
  - **Regular:** Will require HOD approval

### 📁 **Supporting Files:**

1. **`src/services/categories.js`**
   - Service function: `getCategories()`
   - Fetches categories from backend API

2. **`src/services/index.js`**
   - Barrel export for all services
   - Allows clean imports: `import { getCategories, createNotice } from '../../services'`

3. **`src/themes/ThemeContext.js`**
   - Provides theme (colors, styles) to the component
   - Used via `useTheme()` hook

4. **`src/constants/responsive.js`**
   - Provides responsive sizing functions (`rw`, `rh`, `rf`)
   - Ensures UI scales properly across devices

---

## Phase 2: Notice Submission & Routing

### 📁 **Primary File:** `src/screens/lecturer/LecturerDraftNoticeScreen.js` (handleSubmit function)

### Step-by-Step Process:

#### **1. Form Data Construction**
- **Location:** Lines 283-364 in `handleSubmit()`
- **Process:**
  ```javascript
  const formData = new FormData();
  
  // Text fields
  formData.append('title', noticeForm.title.trim());
  formData.append('content', noticeForm.content.trim());
  
  // Category (ID if exists, name if new/custom)
  if (noticeForm.category === 'Custom') {
      formData.append('category_name', noticeForm.customCategory.trim());
  } else if (categoryMap[noticeForm.category]) {
      formData.append('category_id', categoryMap[noticeForm.category]);
  }
  
  // Criticality (maps 'moderate' to 'medium' for backend)
  formData.append('criticality', mappedCriticality);
  
  // Date (converts DD-MM-YYYY to YYYY-MM-DD)
  formData.append('expiry_date', formattedDate);
  
  // Language, semesters, sections
  formData.append('language', noticeForm.language);
  noticeForm.semester.forEach((sem, index) => {
      formData.append(`target_semesters[${index}]`, parseInt(sem));
  });
  noticeForm.section.forEach((sec, index) => {
      formData.append(`target_sections[${index}]`, sec);
  });
  
  // Emergency flag (crucial for routing!)
  formData.append('is_emergency', isEmergency ? '1' : '0');
  
  // Attachment (if present)
  if (noticeForm.attachment) {
      formData.append('notice_type', noticeForm.attachmentType);
      formData.append('file', fileToUpload);
  }
  ```

#### **2. API Call**
- **Service Function:** `createNotice(formData)`
- **Location:** `src/services/notices.js` (Lines 26-30)
- **API Endpoint:** `POST /api/notices`
- **Headers:** `Content-Type: multipart/form-data` (required for file uploads)
- **Request Interceptor:** 
  - Location: `src/services/apiClient.js` (Lines 18-27)
  - Adds authentication token from AsyncStorage
  - Format: `Authorization: Bearer <token>`

#### **3. Backend Processing** (Server-side, not in this codebase)
The backend:
- Saves notice to database with status:
  - **Emergency:** `status = 'approved'` immediately
  - **Regular:** `status = 'pending'` (awaiting approval)
- Stores file attachment (if present) in storage
- Links notice to lecturer (creator)
- Sets target semesters and sections
- Creates database records for targeting

#### **4. Response Handling**
- **Success Response:** 
  - Shows success alert
  - Clears form
  - Navigates back to previous screen
  - **Message differs:**
    - Emergency: "Emergency notice has been published directly to students!"
    - Regular: "Notice has been sent to HOD for approval. You will be notified once it is reviewed."

- **Error Handling:**
  - Validation errors (422): Shows field-specific errors
  - Server errors (500): Shows generic error message
  - Network errors: Shows connection error
  - Authentication errors (401/403): May trigger re-login

### 📁 **Supporting Files:**

1. **`src/services/notices.js`**
   - `createNotice(formData)` - Main API call function
   - Handles FormData for file uploads

2. **`src/services/apiClient.js`**
   - Axios instance with base URL configuration
   - Request interceptor: Adds auth token automatically
   - Response interceptor: Handles 401 errors (auto-logout)
   - Base URL: `https://smartnoticeboard.codersalpha.com/api`

3. **`src/services/auth.js`**
   - Contains authentication-related services
   - Token is stored via login process

---

## Phase 3: HOD Approval Process

### 📁 **Primary Files:**
- `src/screens/hod/HodApprovalsScreen.js` (List view)
- `src/components/HodNoticeDetailModal.js` (Approval actions)
- `src/services/hod.js` (API calls)

### Step-by-Step Process:

#### **1. HOD Views Pending Notices**
- **Screen:** `HodApprovalsScreen`
- **Initialization:** 
  - `useEffect` calls `fetchPendingNotices()` (Lines 19-21)
  
- **API Call:**
  - **Function:** `getPendingNotices()`
  - **Location:** `src/services/hod.js` (Lines 8-10)
  - **Endpoint:** `GET /api/hod/pending-notices`
  - **Response:** List of notices with `status = 'pending'`

#### **2. Notice List Display**
- **Data Formatting:** (Lines 34-50)
  - Extracts notice details (title, lecturer, category, criticality, etc.)
  - Formats dates for display
  - Groups semesters and sections
  - Shows criticality with color coding

- **Filtering:**
  - By criticality (All/Urgent/Moderate/Normal)
  - By search query (title, lecturer, category)
  - Functions: `getFilteredNotices()` (Lines 75-91)

#### **3. HOD Opens Notice Details**
- **Action:** Tap on notice card
- **Function:** `openDetailModal(notice)` (Lines 103-107)
- **Component:** `HodNoticeDetailModal`

#### **4. Fetching Notice Details**
- **Function:** `fetchNoticeDetails()` in `HodNoticeDetailModal.js` (Lines 28-78)
- **API Call:**
  - **Function:** `getNotice(noticeId)`
  - **Location:** `src/services/notices.js` (Lines 14-16)
  - **Endpoint:** `GET /api/notices/{id}`
- **Data Retrieved:**
  - Full notice content
  - Creator (lecturer) information
  - Category, criticality, status
  - Attachment details (file path, name, type)
  - Target semesters and sections
  - Expiry date
  - Current status (pending/approved/rejected)
  - HOD comments (if any)
  - Rejection reason (if rejected)

#### **5. HOD Decision: Approve or Reject**

##### **A. Approve Notice**
- **Function:** `handleApprove()` (Lines 80-120 in `HodNoticeDetailModal.js`)
- **Process:**
  1. Confirmation alert shown
  2. If confirmed:
     - Optional: HOD can add additional info/comment
     - **API Call:** `approveNotice(noticeId, payload)`
     - **Location:** `src/services/hod.js` (Lines 13-15)
     - **Endpoint:** `POST /api/hod/notices/{id}/approve`
     - **Payload:** `{ hod_additional_info: "..." }` (optional)
  3. **Backend Action:**
     - Updates notice status to `'approved'`
     - Sets `approved_at` timestamp
     - Stores HOD additional info (if provided)
     - **Triggers notification system** (server-side)
     - Sends push notifications to target students
  4. **Frontend Response:**
     - Shows success alert
     - Closes modal
     - Refreshes pending notices list
     - Notice no longer appears in pending list

##### **B. Reject Notice**
- **Function:** `handleReject()` (Lines 122-165 in `HodNoticeDetailModal.js`)
- **Process:**
  1. Requires rejection reason (mandatory)
  2. Confirmation alert shown
  3. If confirmed:
     - **API Call:** `rejectNotice(noticeId, data)`
     - **Location:** `src/services/hod.js` (Lines 18-20)
     - **Endpoint:** `POST /api/hod/notices/{id}/reject`
     - **Payload:** `{ rejection_reason: "..." }`
  4. **Backend Action:**
     - Updates notice status to `'rejected'`
     - Sets `rejected_at` timestamp
     - Stores rejection reason
     - **Sends notification to lecturer** (server-side)
  5. **Frontend Response:**
     - Shows success alert
     - Closes modal
     - Refreshes pending notices list
     - Notice removed from pending list

#### **6. List Refresh**
- **Callback:** `onActionComplete()` (Lines 281-284 in `HodApprovalsScreen.js`)
- **Action:** 
  - Closes modal
  - Calls `fetchPendingNotices()` again
  - Updates list to reflect changes

### 📁 **Supporting Files:**

1. **`src/services/hod.js`**
   - `getPendingNotices()` - Fetch notices awaiting approval
   - `approveNotice(id, data)` - Approve a notice
   - `rejectNotice(id, data)` - Reject a notice with reason

2. **`src/services/notices.js`**
   - `getNotice(id)` - Get detailed notice information

3. **`src/components/AttachmentCard.js`**
   - Displays attachment preview in modal
   - Handles file viewing/downloading

4. **`src/services/apiClient.js`**
   - Adds HOD's auth token to all requests
   - Ensures authorization for HOD endpoints

---

## Phase 4: Students Receive Notice

### 📁 **Primary Files:**
- `src/screens/student/StudentNoticesScreen.js` (Notice list)
- `src/components/StudentNoticeCard.js` (Individual notice display)
- `src/services/notices.js` (API calls)
- `src/components/usePushNotifications.js` (Push notification handling)

### Step-by-Step Process:

#### **1. Student Opens Notices Screen**
- **Screen:** `StudentNoticesScreen`
- **Initialization:**
  - `useEffect` calls `fetchNotices()` (Lines 35-37)
  
#### **2. Fetching Published Notices**
- **Function:** `fetchNotices()` (Lines 39-72)
- **API Call:**
  - **Function:** `getNotices({ page: 1 })`
  - **Location:** `src/services/notices.js` (Lines 10-12)
  - **Endpoint:** `GET /api/notices?page=1`
  - **Backend Filtering:**
    - Only returns notices with `status = 'approved'`
    - Filters by student's semester and section
    - Excludes expired notices
    - Orders by creation date (newest first)

- **Response Data:**
  - Notice details (title, content, category, etc.)
  - Creator information
  - Attachment information
  - Reaction counts (thumbs up, smile, etc.)
  - User's reaction status (if reacted)
  - View count

#### **3. Display Notice List**
- **Component:** `StudentNoticeCard` (for each notice)
- **Location:** `src/components/StudentNoticeCard.js`
- **Features:**
  - Notice title and content preview
  - Category badge
  - Criticality indicator (color-coded)
  - Attachment indicator (if present)
  - Reaction buttons (thumbs up, smile)
  - View count
  - Time since creation
  - Tap to view full details

#### **4. Filtering & Search**
- **Functions:** (Lines 92-110)
  - Filter by criticality (All/Urgent/Moderate/Normal)
  - Search by title, content, or category
  - Real-time filtering as user types

#### **5. Viewing Notice Details**
- **Action:** Tap on notice card
- **Component:** `StudentNoticeDetailModal`
- **Features:**
  - Full notice content
  - Attachment viewing/downloading
  - Reaction buttons
  - Bookmark functionality
  - Share functionality
  - View tracking (marks as viewed)

#### **6. Push Notifications (Background)**

##### **A. Notification Registration**
- **File:** `src/components/usePushNotifications.js`
- **Process:**
  1. On app launch/login, requests notification permission
  2. Gets Expo Push Token from device
  3. Sends token to backend via `registerPushToken()`
  4. **Location:** `src/services/expoPushTokens.js`
  5. **Endpoint:** `POST /api/expo-push-tokens`
  6. Backend stores token linked to user account

##### **B. Receiving Notifications**
- **When Backend Sends Notification:**
  - After notice approval (server-side triggers)
  - After emergency notice creation (server-side triggers)
  - Backend uses stored Expo Push Tokens
  - Sends via Expo Push Notification service

- **Frontend Handling:**
  - Notification listener: `Notifications.addNotificationReceivedListener()` (Lines 146-149)
  - Response listener: `Notifications.addNotificationResponseReceivedListener()` (Lines 151-157)
  - When notification tapped: Can navigate to notice detail
  - Badge count updates automatically

##### **C. Notification Content**
- **Backend generates:**
  - Title: Notice title or generic "New Notice"
  - Body: Notice content preview or category info
  - Data: Notice ID (for navigation)

#### **7. Student Interactions**

##### **A. Viewing Notice**
- **Action:** Opens notice detail modal
- **Tracking:** 
  - Increments view count
  - Marks notice as viewed for user
  - **API:** View tracking (likely `POST /api/notices/{id}/view`)

##### **B. Reacting to Notice**
- **Components:** Reaction buttons in `StudentNoticeCard`
- **Functions:**
  - `reactToNotice(noticeId, reactionType)` - Add reaction
  - `removeReaction(noticeId)` - Remove reaction
  - **Location:** `src/services/reactions.js`
- **Real-time Update:**
  - Updates local state immediately
  - Syncs with backend
  - Updates reaction counts

##### **C. Bookmarking**
- **Functions:**
  - `bookmarkNotice(noticeId)` - Add bookmark
  - `removeBookmark(noticeId)` - Remove bookmark
  - **Location:** `src/services/bookmarks.js`

##### **D. Downloading/Viewing Attachments**
- **Components:** `FileViewer.js`, `AttachmentCard.js`
- **Process:**
  - Downloads file to device
  - Opens in appropriate viewer
  - Uses `expo-file-system` for downloads
  - Uses `expo-media-library` for saving images/videos

### 📁 **Supporting Files:**

1. **`src/services/notices.js`**
   - `getNotices(params)` - Fetch published notices
   - `getNotice(id)` - Get single notice details

2. **`src/components/StudentNoticeCard.js`**
   - Displays notice in list
   - Handles reactions, taps, interactions

3. **`src/components/StudentNoticeDetailModal.js`**
   - Full notice detail view
   - Attachment viewing
   - All interactions

4. **`src/services/reactions.js`**
   - `reactToNotice(id, type)` - Add reaction
   - `removeReaction(id)` - Remove reaction

5. **`src/services/views.js`**
   - Tracks notice views
   - Updates view counts

6. **`src/services/bookmarks.js`**
   - Bookmark management
   - Fetch bookmarked notices

7. **`src/components/usePushNotifications.js`**
   - Push notification setup
   - Token registration
   - Notification listeners

8. **`src/services/expoPushTokens.js`**
   - `registerPushToken(token)` - Register device token

9. **`src/components/FileViewer.js`**
   - Displays different file types
   - Handles PDF, images, videos, etc.

10. **`src/components/AttachmentCard.js`**
    - Attachment preview and actions
    - Download/share functionality

---

## Emergency Notice Flow (Bypass Approval)

### Key Difference:

When a lecturer selects **"Emergency"** category:

1. **During Submission:**
   - `is_emergency` flag set to `'1'` in FormData
   - Alert shown: "This is an Emergency notice. It will be sent directly to students without HOD approval."

2. **Backend Processing:**
   - Notice created with `status = 'approved'` immediately
   - **Bypasses** `status = 'pending'` state
   - No entry in HOD pending approvals list

3. **Notification:**
   - Push notifications sent immediately to target students
   - No approval step required

4. **Student View:**
   - Notice appears in student notices list immediately
   - Marked as "Emergency" category
   - May have different styling/priority

### Code Reference:
- **File:** `src/screens/lecturer/LecturerDraftNoticeScreen.js`
- **Line 267:** `const isEmergency = noticeForm.category === 'Emergency';`
- **Line 338:** `formData.append('is_emergency', isEmergency ? '1' : '0');`
- **Lines 389-393:** Success message differs for emergency notices

---

## File Reference Map

### **Lecturer Side:**
| Function | File | Purpose |
|----------|------|---------|
| Draft Notice Screen | `src/screens/lecturer/LecturerDraftNoticeScreen.js` | Main drafting interface |
| Create Notice API | `src/services/notices.js` | `createNotice()` function |
| Get Categories | `src/services/categories.js` | `getCategories()` function |
| API Client | `src/services/apiClient.js` | Axios configuration & interceptors |

### **HOD Side:**
| Function | File | Purpose |
|----------|------|---------|
| Approvals List | `src/screens/hod/HodApprovalsScreen.js` | View pending notices |
| Approval Modal | `src/components/HodNoticeDetailModal.js` | Approve/reject actions |
| Get Pending | `src/services/hod.js` | `getPendingNotices()` |
| Approve Notice | `src/services/hod.js` | `approveNotice()` |
| Reject Notice | `src/services/hod.js` | `rejectNotice()` |
| Get Notice Details | `src/services/notices.js` | `getNotice()` |

### **Student Side:**
| Function | File | Purpose |
|----------|------|---------|
| Notices List | `src/screens/student/StudentNoticesScreen.js` | View published notices |
| Notice Card | `src/components/StudentNoticeCard.js` | Individual notice display |
| Notice Detail | `src/components/StudentNoticeDetailModal.js` | Full notice view |
| Get Notices | `src/services/notices.js` | `getNotices()` |
| Reactions | `src/services/reactions.js` | React to notices |
| Views | `src/services/views.js` | Track views |
| Bookmarks | `src/services/bookmarks.js` | Bookmark management |
| Push Notifications | `src/components/usePushNotifications.js` | Notification setup |
| Push Token Reg | `src/services/expoPushTokens.js` | Register device token |

### **Shared Services:**
| File | Purpose |
|------|---------|
| `src/services/apiClient.js` | Centralized API client with auth |
| `src/services/index.js` | Barrel exports for all services |
| `src/themes/ThemeContext.js` | Theme management |
| `src/constants/responsive.js` | Responsive sizing utilities |

---

## Data Flow Summary

```
┌─────────────────────────────────────────────────────────────┐
│                    LECTURER DRAFTS NOTICE                    │
│  LecturerDraftNoticeScreen.js                                │
│  - Form inputs                                               │
│  - Validation                                                │
│  - Attachment handling                                       │
└───────────────────┬─────────────────────────────────────────┘
                    │
                    │ FormData + createNotice()
                    ↓
┌─────────────────────────────────────────────────────────────┐
│                    BACKEND PROCESSING                        │
│  POST /api/notices                                           │
│  - Save to database                                          │
│  - Store attachment (if any)                                 │
│  - Set status: 'pending' or 'approved' (if emergency)        │
└───────────────────┬─────────────────────────────────────────┘
                    │
        ┌───────────┴───────────┐
        │                       │
        │                       │
    EMERGENCY?              REGULAR
        │                       │
        │                       ↓
        │           ┌───────────────────────────┐
        │           │  HOD APPROVALS SCREEN     │
        │           │  HodApprovalsScreen.js    │
        │           │  - Fetch pending notices  │
        │           │  - Display list           │
        │           └───────────┬───────────────┘
        │                       │
        │                       │ User taps notice
        │                       ↓
        │           ┌───────────────────────────┐
        │           │  HOD DETAIL MODAL         │
        │           │  HodNoticeDetailModal.js  │
        │           │  - View full details      │
        │           │  - Approve or Reject      │
        │           └───────────┬───────────────┘
        │                       │
        │           ┌───────────┴───────────┐
        │           │                       │
        │       APPROVE                REJECT
        │           │                       │
        │           │                       │
        │           │                       ↓
        │           │           ┌───────────────────┐
        │           │           │ Lecturer notified │
        │           │           │ Status: rejected  │
        │           │           └───────────────────┘
        │           │
        │           ↓
        │   ┌───────────────────┐
        │   │ Status: approved  │
        │   │ Send notifications│
        │   └─────────┬─────────┘
        │             │
        └─────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────────────────────┐
│              STUDENTS RECEIVE NOTICE                         │
│  StudentNoticesScreen.js                                     │
│  - Fetch approved notices                                    │
│  - Display in list                                           │
│  - Push notifications sent                                   │
│  - Students can view, react, bookmark                        │
└─────────────────────────────────────────────────────────────┘
```

---

## Key API Endpoints Used

| Endpoint | Method | Used By | Purpose |
|----------|--------|---------|---------|
| `/api/categories` | GET | Lecturer | Get available categories |
| `/api/notices` | POST | Lecturer | Create new notice |
| `/api/hod/pending-notices` | GET | HOD | Get notices awaiting approval |
| `/api/notices/{id}` | GET | HOD, Student | Get notice details |
| `/api/hod/notices/{id}/approve` | POST | HOD | Approve notice |
| `/api/hod/notices/{id}/reject` | POST | HOD | Reject notice |
| `/api/notices` | GET | Student | Get published notices |
| `/api/expo-push-tokens` | POST | All | Register push token |

---

## Status Flow Diagram

```
CREATED (Draft)
    │
    │ [Submit]
    ↓
┌─────────────────┐
│   is_emergency? │
└─────┬───────┬───┘
      │       │
   YES│       │NO
      │       │
      │       ↓
      │   PENDING
      │       │
      │       │ [HOD Approves]
      │       ↓
      │   APPROVED ────┐
      │                │
      └────────────────┘
                │
                │ [Published to Students]
                ↓
            ACTIVE (Visible to students)
                │
                │ [Expiry date reached]
                ↓
            EXPIRED (Hidden from students)

Alternative Path:
PENDING
    │
    │ [HOD Rejects]
    ↓
REJECTED (Visible only to lecturer)
```

---

## Conclusion

This workflow ensures:
1. **Quality Control:** Regular notices require HOD approval
2. **Urgency Handling:** Emergency notices bypass approval for speed
3. **Targeting:** Notices reach only relevant students (semester/section)
4. **Transparency:** Lecturers see rejection reasons, students see approved content
5. **Engagement:** Students can react, bookmark, and interact with notices
6. **Notifications:** Real-time alerts via push notifications

Each phase is handled by specific files and services, maintaining separation of concerns and making the codebase maintainable and scalable.

