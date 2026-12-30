# Smart Campus Services (`SmartCampus`)

A unified web and Android (`com.mad738.smartcampus`) platform for streamlining **campus food ordering**, **Xerox/document printing**, and **intra-campus delivery** at Kalasalingam Academy of Research and Education (KARE).

---

## 1. Key Features

- **Authentication:** Email/Password login, sign-up, password reset, email verification, and Google Sign-In (Web + Native Android via Capacitor).
- **Student Portal (`home.html`):** Browse campus food and Xerox services, track live order status, and manage user profile (`profile.html`).
- **Food Ordering (`food.html`):** Browse menu items, add to cart, and place orders.
- **Xerox / Printing (`xerox.html`):** Upload PDF/document files directly from phone or PC and specify print settings.
- **Fast Checkout (`checkout.html`):** 1-click mobile drawer checkout with instant Cloud Firestore order creation.
- **Vendor Portal (`vendor.html`):** Real-time order queue, vendor-specific order filtering, direct Xerox document download, and order status updates.
- **Delivery Portal (`delivery.html`):** Intra-campus delivery assignment, pickup, and drop-off completion tracking.
- **Admin Dashboard (`admin.html`):** Platform-wide oversight of users, vendors, and orders.

---

## 2. Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript (ES Modules)
- **Backend / BaaS:** Firebase v10.12.0 (Firebase Authentication & Cloud Firestore)
- **Mobile Runtime:** Capacitor 8 (`@capacitor/core`, `@capacitor/android`, `@codetrix-studio/capacitor-google-auth`)
- **Local Dev Server:** Python 3 `http.server`

---

## 3. Project Structure

```text
samrt campus services/
├── index.html              # Login / Sign-up entry point
├── script.js               # Auth & landing logic
├── home.html / home.js     # Student dashboard
├── food.html / food.css    # Food ordering interface
├── xerox.html              # Xerox document upload & print options
├── checkout.html           # Fast checkout drawer & order confirmation
├── vendor.html             # Vendor order management & Xerox download
├── delivery.html           # Delivery partner tracking portal
├── admin.html              # Admin oversight dashboard
├── profile.html            # User profile management
├── firebase-init.js        # Firebase App, Auth & Firestore initialization
├── capacitor.config.json   # Capacitor 8 app config (com.mad738.smartcampus)
├── package.json            # npm dependencies & start script
├── android/                # Native Android Gradle project
├── www/                    # Web assets synced to Android
├── create_test_users.py    # Utility: create test accounts
├── fix_profiles.py         # Utility: normalize user profile documents
├── clear_history.py        # Utility: clear test order history
└── SmartCampus-v7.0-XeroxDownload-FastCheckout.apk
```

---

## 4. Prerequisites

1. **Node.js** (v18 or higher) & **npm**
2. **Python 3** (for local HTTP server and utility scripts)
3. **Git**
4. **Android Studio & JDK 17+** *(only required if rebuilding the Android APK from source)*

---

## 5. Installation & Local Web Execution

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mad738/smart-campus-services.git
   cd smart-campus-services
   ```

2. **Install npm dependencies:**
   ```bash
   npm install
   ```

3. **Start the local web server:**
   ```bash
   npm start
   ```
   This runs `python -m http.server 3000`.

4. **Open in browser:**
   Navigate to `http://localhost:3000/index.html`.

---

## 6. Android APK Installation & Build (Capacitor 8)

### Option A: Install Pre-Built APK
1. Copy `SmartCampus-v7.0-XeroxDownload-FastCheckout.apk` to your Android phone.
2. Tap the APK file and allow **Install from Unknown Sources** if prompted.
3. Open **SmartCampus** and sign in.

### Option B: Rebuild APK from Source
1. Sync web assets to the Android project:
   ```bash
   npx cap sync android
   ```
2. Build the debug APK using Gradle:
   ```bash
   cd android
   ./gradlew assembleDebug
   ```
3. The generated APK will be at:
   `android/app/build/outputs/apk/debug/app-debug.apk`

---

## 7. Role-Based Usage Guide

1. **Students:** Sign in at `index.html` → choose **Food** (`food.html`) or **Xerox** (`xerox.html`) → confirm at `checkout.html` → track status on `home.html`.
2. **Vendors:** Open `vendor.html` → filter incoming orders → download attached Xerox files → update order status (*Preparing* → *Ready*).
3. **Delivery Partners:** Open `delivery.html` → accept ready orders → mark as *Delivered* upon handoff.
4. **Administrators:** Open `admin.html` to monitor users and overall order activity.

---

## 8. Troubleshooting

- **Google Sign-In fails on `localhost`:** Ensure `http://localhost:3000` is added to **Authorized Domains** in Firebase Console → Authentication → Settings.
- **Orders not appearing in real time:** Check internet connectivity and verify Cloud Firestore rules allow authenticated read/write access.
- **Capacitor build errors:** Run `npx cap sync android` after any HTML/CSS/JS changes before running `./gradlew assembleDebug`.

---

## 9. Firebase Configuration, Commands & Database Schema

> **Security Note:** Never commit raw/unmasked secret keys to public reports. Replace the masked placeholders below with your own Firebase Console project credentials in `firebase-init.js`.

### A. Firebase Initialization (`firebase-init.js`)
```javascript
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-app.js";
import { getAuth, GoogleAuthProvider } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-auth.js";
import { getFirestore } from "https://www.gstatic.com/firebasejs/10.12.0/firebase-firestore.js";

const firebaseConfig = {
  apiKey: "YOUR_FIREBASE_API_KEY",
  authDomain: "smart-campus-services-f1857.firebaseapp.com",
  projectId: "smart-campus-services-f1857",
  storageBucket: "smart-campus-services-f1857.firebasestorage.app",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID",
  measurementId: "YOUR_MEASUREMENT_ID"
};

const app = initializeApp(firebaseConfig);
export const auth = getAuth(app);
export const db = getFirestore(app);
export const provider = new GoogleAuthProvider();
```

### B. Firebase Authentication Commands Used
- `createUserWithEmailAndPassword(auth, email, password)` – Register new student/vendor accounts
- `signInWithEmailAndPassword(auth, email, password)` – Email/Password login
- `signInWithPopup(auth, provider)` – Google Sign-In on Web
- `signInWithCredential(auth, credential)` – Native Google Sign-In on Android (Capacitor)
- `sendEmailVerification(user)` & `sendPasswordResetEmail(auth, email)` – Account verification & recovery
- `onAuthStateChanged(auth, callback)` & `signOut(auth)` – Session state & logout

### C. Cloud Firestore Database Commands Used
- **Create Order:** `addDoc(collection(db, "orders"), { ...orderData, createdAt: serverTimestamp() })`
- **Read / Listen Real-Time:** `onSnapshot(query(collection(db, "orders"), where("status", "==", "pending"), orderBy("createdAt", "desc")), callback)`
- **Read Single Document:** `getDoc(doc(db, "users", uid))`
- **Create / Update Profile:** `setDoc(doc(db, "users", uid), profileData)` / `updateDoc(doc(db, "orders", orderId), { status: "ready" })`
- **Delete Record:** `deleteDoc(doc(db, "orders", orderId))`

### D. Firestore Database Collections
1. **`users` Collection** (Document ID = `uid`)
   ```json
   {
     "name": "Student Name",
     "email": "student@klu.ac.in",
     "role": "student",
     "phone": "9876543210"
   }
   ```
2. **`orders` Collection** (Auto-generated Document ID)
   ```json
   {
     "userId": "uid_student_01",
     "serviceType": "food | xerox",
     "vendorId": "vendor_01",
     "items": [{ "name": "Item Name", "qty": 1, "price": 50 }],
     "totalAmount": 50,
     "status": "pending | preparing | ready | delivered",
     "createdAt": "serverTimestamp()"
   }
   ```

---

## 10. Detailed Module-by-Module Breakdown

### 10.1 Authentication (`index.html`, `script.js`)
- Supports **Email/Password** login and registration.
- Supports **Google Sign-In** on both Web (`signInWithPopup`) and Android (`@codetrix-studio/capacitor-google-auth` + `signInWithCredential`).
- Includes **Password Reset** (`sendPasswordResetEmail`) and **Email Verification** (`sendEmailVerification`).
- Automatically routes authenticated users based on their role (`student`, `vendor`, `delivery`, `admin`) stored in Firestore.

### 10.2 Student Dashboard (`home.html`, `home.js`)
- Displays quick-access cards for **Campus Food** and **Xerox / Printing**.
- Shows live order status updates (*Pending* → *Preparing* → *Ready* → *Delivered*) using Firestore `onSnapshot` listeners.
- Provides navigation to `profile.html` and logout functionality.

### 10.3 Food Ordering (`food.html`, `food.css`)
- Lists available campus food items with prices and vendor tags.
- Allows students to add/remove items from their cart and proceed to `checkout.html`.

### 10.4 Xerox / Printing Service (`xerox.html`)
- Enables students to upload PDF/image documents directly from their phone or PC.
- Allows selection of print options (B&W / Color, single/double-sided, number of copies).
- Eliminates the need to log into WhatsApp Web or use USB drives at shop computers.

### 10.5 Fast Checkout (`checkout.html`)
- Implements a **1-Click mobile drawer** checkout experience.
- Validates cart items and delivery/pickup details before writing the order to Cloud Firestore.
- Redirects or updates the order confirmation view immediately.

### 10.6 Vendor Portal (`vendor.html`)
- Displays incoming orders in real time for the logged-in vendor.
- Supports **vendor-specific order filtering** (introduced in `v5.0`).
- Provides a **direct Xerox document download** button (fixed in `v7.0`) so shop staff can print files immediately.
- Allows vendors to update order status (*Preparing* / *Ready*).

### 10.7 Delivery Portal (`delivery.html`)
- Lists orders marked *Ready* for intra-campus delivery to hostels or academic blocks.
- Allows delivery partners to claim an order and mark it *Delivered* upon handoff.

### 10.8 Admin Dashboard (`admin.html`) & Profile (`profile.html`)
- `admin.html` provides platform-wide visibility into registered users, vendors, and active orders.
- `profile.html` allows users to view and update their name, phone number, and account details.

---

## 11. Deployment Environments & Architecture

```text
+-------------------------------------------------------------------+
|                        CLIENT LAYER                               |
|  Web Browser (localhost:3000)  |  Android APK (Capacitor 8)       |
|  HTML5 / CSS3 / Vanilla JS     |  com.mad738.smartcampus          |
+-------------------------------------------------------------------+
                                 |
                                 v
+-------------------------------------------------------------------+
|                   FIREBASE CLOUD BACKEND (BaaS)                   |
|  Project: smart-campus-services-f1857                             |
|  - Firebase Authentication (Email/Password + Google OAuth)        |
|  - Cloud Firestore (Real-time NoSQL: users, orders collections)   |
+-------------------------------------------------------------------+
```

---

## 12. Utility Scripts (Python)

The repository includes helper Python scripts for testing and maintenance:
- **`create_test_users.py`**: Creates sample student, vendor, and delivery test accounts for local/staging verification.
- **`fix_profiles.py`**: Normalizes missing or inconsistent fields in Firestore `users` documents.
- **`clear_history.py`**: Clears old test order records from Firestore before a clean demo.

Run any utility script with:
```bash
python create_test_users.py
```

---

## 13. Android APK Release History

| Version | APK Filename | Key Changes |
| :--- | :--- | :--- |
| **v1.0** | `SmartCampus-v1.0.apk` | Initial Capacitor Android build with core UI |
| **v2.0** | `SmartCampus-v2.0-GoogleAuth.apk` | Integrated native Capacitor Google Sign-In |
| **v3.0** | `SmartCampus-v3.0-CleanUI.apk` | UI/UX cleanup across student pages |
| **v4.0** | `SmartCampus-v4.0-CleanMaster.apk` | Consolidated master build |
| **v5.0** | `SmartCampus-v5.0-VendorFilter.apk` | Added vendor-side order filtering |
| **v6.0** | `SmartCampus-v6.0-DeliveryFix.apk` | Fixed delivery routing and status updates |
| **v7.0** | `SmartCampus-v7.0-XeroxDownload-FastCheckout.apk` | Fixed Xerox document download & added 1-Click fast checkout |

---

## 14. Team & Academic Information

- **Course:** Community Service Project (`216CSE4221`)
- **Institution:** Kalasalingam Academy of Research and Education (KARE), Krishnankoil - 626126
- **Team Members:**
  - `N. ROHITH` (`99240041124`)
  - `T. REKSON SILVA` (`99240041134`)
  - `P. KESA VARDHAN` (`99240041239`)
  - `B. SHIVA NAGA SAI` (`99240041123`)
- **Supervisor:** `MR. SATHISH KUMAR NR`, Department of Computer Science and Engineering
- **License:** ISC

---

## 15. Future Enhancements

- **Push Notifications (FCM):** Instant alerts via Firebase Cloud Messaging when an order status changes to *Ready*.
- **Live UPI Payment Gateway:** Direct UPI/QR payment verification inside `checkout.html`.
- **Analytics Dashboard:** Peak-hour demand charts in `admin.html` for vendor inventory planning.
- **Additional Campus Services:** Expansion to hostel laundry, stationery, and auditorium/hall bookings.
-
- <img width="1227" height="602" alt="image" src="https://github.com/user-attachments/assets/bc539dd1-470f-42ab-a102-5d97e41915a7" />
<img width="916" height="793" alt="image" src="https://github.com/user-attachments/assets/373aaf2b-289a-4c87-8979-0310c6b7b4ed" />
<img width="1312" height="826" alt="image" src="https://github.com/user-attachments/assets/5c1b4428-87d8-46d8-bc71-93185819dffe" />
<img width="1445" height="727" alt="image" src="https://github.com/user-attachments/assets/3ae92b69-1143-4f49-97ae-8d8c569654d7" />

