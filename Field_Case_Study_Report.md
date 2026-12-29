# SMART CAMPUS SERVICES: A DIGITAL PLATFORM FOR CAMPUS FOOD, XEROX, AND DELIVERY OPERATIONS

**COMMUNITY SERVICE PROJECT REPORT**  
**(216CSE4221)**

**Submitted by**  
**N. ROHITH – 99240041124**  
**T. REKSON SILVA – 99240041134**  
**P. KESA VARDHAN – 99240041239**  
**B. SHIVA NAGA SAI – 99240041123**

in partial fulfilment for the award of the degree of  
**BACHELOR OF TECHNOLOGY**  
IN  
**COMPUTER SCIENCE AND ENGINEERING**

**SCHOOL OF COMPUTING**  
**COMPUTER SCIENCE AND ENGINEERING**  
**KALASALINGAM ACADEMY OF RESEARCH AND EDUCATION**  
**KRISHNANKOIL 626 126**  

November 2026

---

## DECLARATION

We affirm that the project work titled **“SMART CAMPUS SERVICES: A DIGITAL PLATFORM FOR CAMPUS FOOD, XEROX, AND DELIVERY OPERATIONS”** being submitted in partial fulfilment for the award of the degree of **Bachelor of Technology in Computer Science and Engineering** is the original work carried out by us. It has not formed part of any other project work submitted for the award of any degree or diploma, either in this or any other University.

| Student Name | Register Number |
| :--- | :--- |
| N. ROHITH | 99240041124 |
| T. REKSON SILVA | 99240041134 |
| P. KESA VARDHAN | 99240041239 |
| B. SHIVA NAGA SAI | 99240041123 |

This is to certify that the above statement made by the candidate is correct to the best of my knowledge.  
Date:

**Signature of supervisor**  
**MR. SATHISH KUMAR NR**  
Associate/Assistant Professor  
Department of Computer Science and Engineering

---

## BONAFIDE CERTIFICATE

Certified that this project report **“SMART CAMPUS SERVICES: A DIGITAL PLATFORM FOR CAMPUS FOOD, XEROX, AND DELIVERY OPERATIONS”** is the bonafide work of **“N. ROHITH (99240041124), T. REKSON SILVA (99240041134), P. KESA VARDHAN (99240041239), B. SHIVA NAGA SAI (99240041123)”** who carried out the project work under my supervision.

| **Guide Name** | **Dr. R. RAJA SUBRAMANIAN** |
| :--- | :--- |
| **MR. SATHISH KUMAR NR** | **HEAD OF THE DEPARTMENT** |
| Associate/Assistant Professor | Professor & Head |
| Computer Science and Engineering | Computer Science and Engineering |
| Kalasalingam Academy of Research and Education | Kalasalingam Academy of Research and Education |
| Krishnankoil 626126, Virudhunagar District. | Krishnankoil 626126, Virudhunagar District. |

Submitted for the Project final review and Viva-voce held on ……………………………

**Internal Examiner** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **External Examiner**

---

## ACKNOWLEDGEMENT

We would like to begin by expressing our heartfelt gratitude to the Supreme Power for the immense grace that enabled us to complete this project.

We are deeply grateful to the late "Kalvivallal" Thiru T. Kalasalingam, Chairman of the Kalasalingam Group of Institutions, and to late "Illayavallal" Dr. K. Sridharan, Chancellor, as well as Dr. S. Shasi Anand, Vice President, who has been a guiding light in all our university’s endeavours.

Our sincere thanks go to our Vice Chancellor, Dr. S. Narayanan, for his inspiring leadership, guidance, and for instilling in us the strength and enthusiasm to work towards our goals.

We would like to express our sincere appreciation to Dr. P. Deepalakshmi, Professor & Dean-(SoC), Director Accreditation & Ranking, for her valuable guidance. Our heartfelt gratitude also goes to our esteemed Head of Department, Dr. R. Raja Subramanian, whose unwavering support has been crucial to the successful advancement of our project.

We are especially thankful to our Project Supervisor, **MR. SATHISH KUMAR NR**, for his patience, motivation, enthusiasm, and vast knowledge, which greatly supported us throughout this work.

Our sincere thanks to our internal Reviewer, **MRS. KALAIRASI P**, and External Reviewer, **[External Reviewer Name]**, for their valuable feedback which have significantly enhanced the quality of our project.

Our sincere gratitude also goes to CSP Coordinators, for their constant encouragement and support in completing this Community Service Project.

Finally, we would like to thank our parents, faculty, non-teaching staff, and friends for their unwavering moral support throughout this journey.

---

## PROJECT SUMMARY

| Field | Details |
| :--- | :--- |
| **Project Title** | SMART CAMPUS SERVICES: A DIGITAL PLATFORM FOR CAMPUS FOOD, XEROX, AND DELIVERY OPERATIONS |
| **Project Team Members** | N. ROHITH (99240041124), T. REKSON SILVA (99240041134), P. KESA VARDHAN (99240041239), B. SHIVA NAGA SAI (99240041123) |
| **Guide Name/Designation** | MR. SATHISH KUMAR NR, Associate/Assistant Professor |
| **Program Concentration Area** | Web Application Development, Mobile Hybrid Apps (Capacitor), Cloud Database (Firebase) |
| **Technical Requirements** | HTML5, CSS3, JavaScript (ES Modules), Firebase Authentication & Cloud Firestore, Capacitor 8 Android Runtime |

### Engineering Standards and Realistic Constraints

| Area | Codes & Standards / Realistic Constraints | Tick |
| :--- | :--- | :---: |
| **Economic** | Cost-effective development using open-source web tools and Firebase free-tier BaaS. | ✓ |
| **Environmental** | Reduces paper slips and manual receipts through digital order tracking and Xerox file uploads. | ✓ |
| **Social** | Improves student convenience, reduces counter crowding, and supports campus vendors. | ✓ |
| **Ethical** | Ensures secure authentication (Google/Email) and private handling of student Xerox documents. | ✓ |
| **Health and Safety** | Reduces physical overcrowding at campus food and Xerox counters during peak hours. | ✓ |
| **Manufacturability** | Software-based web and Android APK platform deployable on standard smartphones. | ✓ |
| **Sustainability** | Supports continuous campus utility management with scalable cloud storage. | ✓ |

---

## ABSTRACT

In large residential university campuses such as Kalasalingam Academy of Research and Education (KARE), students and staff rely heavily on campus food outlets and Xerox/printing centres between tight academic schedules. Traditional walk-in, manual ordering workflows cause severe peak-hour congestion, long waiting times, verbal order errors, and insecure file-sharing practices (such as logging into WhatsApp Web on shared shop computers).

The proposed **Smart Campus Services (`SmartCampus`)** platform is a unified web and Android mobile application (`com.mad738.smartcampus`) designed to digitize and streamline campus food ordering, Xerox/document printing, and intra-campus delivery. Built using **HTML5, CSS3, Vanilla JavaScript**, **Capacitor 8**, and **Firebase (Authentication & Cloud Firestore)**, the system provides dedicated role-based portals for **Students**, **Vendors**, **Delivery Partners**, and **Administrators**. Students can browse menus, upload Xerox documents, complete fast checkout, and track order status in real time, while vendors can filter orders, download print files directly, and update fulfillment status.

**Keywords:** Smart Campus, Food Ordering, Xerox Automation, Firebase Firestore, Capacitor Android, Role-Based Access.

---

## TABLE OF CONTENTS

| TITLE | PAGE NO. |
| :--- | :---: |
| ABSTRACT | |
| LIST OF TABLES | |
| LIST OF FIGURES | |
| LIST OF ABBREVIATIONS | |
| CHAPTER I: INTRODUCTION | |
| CHAPTER II: LITERATURE REVIEW | |
| CHAPTER III: PROBLEM DEFINITION AND PROJECT OBJECTIVES | |
| CHAPTER IV: PROPOSED METHODOLOGY | |
| CHAPTER V: REQUIREMENTS AND MODULE DESCRIPTION | |
| CHAPTER VI: SYSTEM IMPLEMENTATION | |
| CHAPTER VII: RESULTS AND DISCUSSION | |
| CHAPTER VIII: COMMUNITY IMPACT | |
| CHAPTER IX: CONCLUSION AND FUTURE SCOPE | |
| REFERENCES | |
| CERTIFICATIONS / TECHNICAL-EVENT / GITHUB / INTEGRATION / TESTING | |

---

## LIST OF TABLES
- Table 1: Stakeholders of Smart Campus Services
- Table 2: Comparison Between Existing and Proposed Systems
- Table 3: Technology Stack Components
- Table 4: Test Execution Summary

## LIST OF FIGURES
- Figure 1: System Architecture of SmartCampus
- Figure 2: Student Login & Home Dashboard (`index.html`, `home.html`)
- Figure 3: Food Ordering & Xerox Upload Interfaces (`food.html`, `xerox.html`)
- Figure 4: Vendor & Delivery Management Portals (`vendor.html`, `delivery.html`)

## LIST OF ABBREVIATIONS
- **KARE**: Kalasalingam Academy of Research and Education
- **CSP**: Community Service Project
- **APK**: Android Package Kit
- **BaaS**: Backend as a Service
- **UI**: User Interface

---

## CHAPTER-I: INTRODUCTION

### 1.1 Introduction
Campus utility services—such as canteens, food courts, and Xerox/printing shops—are essential to daily student life. However, manual walk-in ordering creates long queues during lunch breaks and pre-examination periods. **Smart Campus Services (`SmartCampus`)** addresses this by providing a centralized digital platform for food ordering, document printing, and intra-campus delivery.

### 1.2 Background of the Project
Currently, students must physically visit food counters to check availability and wait for preparation. For Xerox services, students transfer PDFs via WhatsApp Web or USB drives at the counter, causing delays and privacy risks. Digitizing these workflows with real-time cloud synchronization eliminates idle waiting time.

### 1.3 Overview of Smart Campus Services
The application is built with **HTML5, CSS3, JavaScript (ES Modules)**, **Firebase v10.12.0** (Authentication + Cloud Firestore), and **Capacitor 8** for Android (`com.mad738.smartcampus`). It supports four roles: Students (`home.html`, `food.html`, `xerox.html`, `checkout.html`), Vendors (`vendor.html`), Delivery Partners (`delivery.html`), and Administrators (`admin.html`).

### 1.4 Need for the Project
1. Reduce 15–30 minute peak-hour queues at campus food and Xerox counters.
2. Eliminate USB/WhatsApp Web file transfer bottlenecks for printing.
3. Provide real-time order status visibility to students.
4. Enable organized intra-campus delivery to hostels and academic blocks.

### 1.5 Objectives of the Project
1. Develop a cross-platform web and Android application for campus services.
2. Implement secure user authentication (Email/Password and Google Sign-In).
3. Build dedicated interfaces for Food Ordering, Xerox File Upload, Checkout, Vendor Fulfillment, Delivery, and Admin Oversight.
4. Synchronize order states in real time using Cloud Firestore.

### 1.6 Scope of the Project
- **Included:** Campus food ordering, Xerox document printing, checkout, vendor order filtering, delivery tracking, and user profile management.
- **Excluded:** Off-campus restaurants and external university ERP systems.

### 1.7 Stakeholders of the Project

| Stakeholder | Role |
| :--- | :--- |
| **Students & Staff** | Browse services, place food/Xerox orders, track delivery status. |
| **Campus Vendors** | View incoming orders, download Xerox files, update order status. |
| **Delivery Partners** | Accept delivery tasks and update drop-off completion. |
| **Administrators** | Monitor platform users, orders, and overall service operations. |

---

## CHAPTER-II: LITERATURE REVIEW

| S.No | Author(s) & Year | Title / Focus | Methodology | Relevance to SmartCampus |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Firebase / Google (2025) | Real-Time Cloud Firestore for Mobile Apps | NoSQL real-time listeners | Enables instant order status sync between students and vendors. |
| 2 | Ionic / Capacitor (2025) | Hybrid Android App Packaging | Web-to-Native bridge | Packages our web app into `SmartCampus-v7.0.apk`. |
| 3 | Campus Utility Studies (2024) | Queue Reduction in University Canteens | Pre-ordering & digital tokens | Validates that pre-ordering cuts peak-hour counter crowding. |

---

## CHAPTER-III: PROBLEM DEFINITION AND PROJECT OBJECTIVES

### 3.1 Existing System & Limitations
- Manual walk-in ordering with no advance queue visibility.
- Verbal or paper-slip tracking prone to errors during rush hours.
- Insecure/slow Xerox file transfers via shared shop computers.

### 3.2 Proposed System
**SmartCampus** replaces manual queues with a cloud-connected web and Android app:
- **Frontend:** HTML5, CSS3, Vanilla JS
- **Mobile Runtime:** Capacitor 8 (`@capacitor/android`)
- **Backend / Database:** Firebase Authentication & Cloud Firestore

### 3.3 Comparison Between Existing and Proposed Systems

| S.No | Existing System | Proposed SmartCampus System |
| :---: | :--- | :--- |
| 1 | Physical walk-in queues | Digital pre-ordering from anywhere on campus |
| 2 | WhatsApp/USB Xerox file transfer | Direct upload in `xerox.html` & download in `vendor.html` |
| 3 | No order status visibility | Real-time Firestore status updates |
| 4 | No organized campus delivery | Dedicated `delivery.html` tracking portal |

---

## CHAPTER-IV: PROPOSED METHODOLOGY

### 4.1 System Architecture
The system follows a client-cloud architecture:
1. **Presentation Layer:** Responsive HTML/CSS/JS pages (`index.html`, `home.html`, `food.html`, `xerox.html`, `checkout.html`, `vendor.html`, `delivery.html`, `admin.html`, `profile.html`).
2. **Mobile Bridge:** Capacitor 8 wraps the `www/` web assets into an Android APK (`com.mad738.smartcampus`) with native Google Auth (`@codetrix-studio/capacitor-google-auth`).
3. **Cloud Backend (BaaS):** Firebase Authentication handles user sessions; Cloud Firestore stores users, menus, orders, and Xerox file references.

### 4.2 Overall System Workflow
1. User logs in via Email/Password or Google Sign-In (`index.html`).
2. Student selects Food (`food.html`) or Xerox (`xerox.html`) and confirms at Checkout (`checkout.html`).
3. Order is saved to Cloud Firestore in real time.
4. Vendor (`vendor.html`) views, filters, and processes the order (downloading Xerox files if needed).
5. Delivery partner (`delivery.html`) delivers the order and marks it complete.

---

## CHAPTER-V: REQUIREMENTS AND MODULE DESCRIPTION

### 5.1 Hardware & Software Requirements
- **Hardware:** Android Smartphone (Android 8.0+) or PC/Laptop with 4 GB+ RAM and internet connection.
- **Software:** Modern Web Browser / Android OS, VS Code, Node.js, Capacitor CLI, Firebase SDK v10.12.0.

### 5.2 Major Modules
1. **Authentication Module (`index.html`, `script.js`):** Email/Password & Google Sign-In.
2. **Student Dashboard (`home.html`, `home.js`):** Service navigation and order tracking.
3. **Food Ordering Module (`food.html`, `food.css`):** Menu browsing and cart selection.
4. **Xerox Module (`xerox.html`):** Document upload and print specification.
5. **Checkout Module (`checkout.html`):** Fast order confirmation.
6. **Vendor Module (`vendor.html`):** Order filtering, status updates, and Xerox file download.
7. **Delivery Module (`delivery.html`):** Intra-campus delivery queue and completion.
8. **Admin & Profile Modules (`admin.html`, `profile.html`):** System oversight and user profile management.

---

## CHAPTER-VI: SYSTEM IMPLEMENTATION

The project was developed iteratively across 7 Android APK releases:
- `SmartCampus-v1.0.apk` to `SmartCampus-v3.0-CleanUI.apk`: Core UI, Firebase setup, and basic ordering.
- `SmartCampus-v2.0-GoogleAuth.apk`: Integrated native Google Sign-In via Capacitor.
- `SmartCampus-v5.0-VendorFilter.apk`: Added vendor-side order filtering.
- `SmartCampus-v6.0-DeliveryFix.apk`: Improved delivery partner workflow.
- `SmartCampus-v7.0-XeroxDownload-FastCheckout.apk`: Added direct Xerox file download for vendors and streamlined checkout.

---

## CHAPTER-VII: RESULTS AND DISCUSSION

All core modules were tested end-to-end across web and Android (`SmartCampus-v7.0-XeroxDownload-FastCheckout.apk`).
- **Authentication:** Verified Email/Password and Google Sign-In.
- **Real-Time Sync:** Verified instant order appearance in `vendor.html` upon `checkout.html` submission.
- **Xerox Workflow:** Verified file upload in `xerox.html` and download in `vendor.html`.
- **Delivery Workflow:** Verified order pickup and completion status updates in `delivery.html`.

---

## CHAPTER-VIII: COMMUNITY IMPACT

- **Benefits to Students:** Saves 15–30 minutes daily during peak lunch and exam hours; eliminates waiting in physical queues.
- **Benefits to Campus Vendors:** Organizes incoming orders digitally, reduces counter chaos, and eliminates verbal order mistakes.
- **Environmental Impact:** Reduces paper order slips and manual receipts.

---

## CHAPTER-IX: CONCLUSION AND FUTURE SCOPE

### 9.1 Conclusion
**Smart Campus Services (`SmartCampus`)** successfully demonstrates how a lightweight web and Capacitor Android application backed by Firebase can modernize campus food, Xerox, and delivery operations.

### 9.2 Future Scope
1. Automated push notifications via Firebase Cloud Messaging (FCM) when orders are ready.
2. Live UPI payment gateway integration.
3. Expansion to additional campus services (laundry, stationery, hall booking).

---

## REFERENCES

[1] Google, "Firebase Documentation: Authentication & Cloud Firestore," 2026. [Online]. Available: https://firebase.google.com/docs  
[2] Ionic, "Capacitor 8 Android Runtime Documentation," 2026. [Online]. Available: https://capacitorjs.com/docs  
[3] SmartCampus Team, "Smart Campus Services Repository," GitHub, 2026. [Online]. Available: https://github.com/mad738/smart-campus-services.git  

---

## GITHUB REPOSITORY AND INDIVIDUAL CONTRIBUTION

| Field | Details |
| :--- | :--- |
| **Project Title** | Smart Campus Services (SmartCampus) |
| **Repository Name** | `smart-campus-services` |
| **Repository URL** | https://github.com/mad738/smart-campus-services.git |
| **Latest Release / Version** | `SmartCampus-v7.0-XeroxDownload-FastCheckout.apk` |

### Team Contribution Summary

| Student Name | Registration Number | Modules / Responsibilities |
| :--- | :--- | :--- |
| N. ROHITH | 99240041124 | [Modules / Responsibilities] |
| T. REKSON SILVA | 99240041134 | [Modules / Responsibilities] |
| P. KESA VARDHAN | 99240041239 | [Modules / Responsibilities] |
| B. SHIVA NAGA SAI | 99240041123 | [Modules / Responsibilities] |
