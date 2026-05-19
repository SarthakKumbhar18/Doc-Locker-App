# Doc Locker App

A secure Android application for storing and managing important personal documents using Firebase cloud services. The application allows users to upload, organize, and access documents securely with password protection and biometric authentication support.

---

## Features

* User Authentication using Firebase Authentication
* Secure document upload and storage
* Password protected document access
* Category-based document management
* Firebase Realtime Database integration
* Firebase Cloud Storage integration
* Beneficiary contact feature
* Biometric authentication support
* Simple and user-friendly Android UI

---

## Tech Stack

### Frontend

* Java
* XML Layouts
* Android Studio

### Backend & Cloud

* Firebase Authentication
* Firebase Realtime Database
* Firebase Storage

---

## Application Flow

1. User registers or logs into the application.
2. User uploads important documents with:

   * Document Name
   * Password
   * Category
3. Documents are securely stored in Firebase Storage.
4. Metadata and document details are stored in Firebase Realtime Database.
5. Users can access documents using password or biometric authentication.
6. Beneficiary contacts can be added for credential sharing purposes.

---

## Screenshots

### Login Screen

<img width="610" height="1356" alt="WhatsApp Image 2026-05-19 at 11 57 37" src="https://github.com/user-attachments/assets/e9c75bd6-5ecd-4090-a4cd-e0edefcea36b" />

### Signup Screen

<img width="610" height="1356" alt="WhatsApp Image 2026-05-19 at 11 57 37" src="https://github.com/user-attachments/assets/643c7130-8d0d-40c5-ab63-a640d5d210e2" />

### Home Screen

<img width="610" height="1356" alt="WhatsApp Image 2026-05-19 at 11 57 37 (2)" src="https://github.com/user-attachments/assets/8aba53a0-528d-4569-ad89-96a4e1ba6884" />


### Upload Document

<img width="610" height="1356" alt="WhatsApp Image 2026-05-19 at 11 57 38" src="https://github.com/user-attachments/assets/dda99b03-42ec-43c6-a32e-6a3acd2a4577" />

<img width="610" height="1356" alt="WhatsApp Image 2026-05-19 at 11 57 38 (1)" src="https://github.com/user-attachments/assets/5b9dce75-6828-41c3-89bd-24e21ef65c0c" />


### Upload Progress

<img width="610" height="1356" alt="WhatsApp Image 2026-05-19 at 11 57 38 (2)" src="https://github.com/user-attachments/assets/29d94c1f-3fb1-44ae-924c-cf62ba24b129" />


---

## Project Structure

```bash
app/
 ├── activities/
 ├── adapters/
 ├── firebase/
 ├── models/
 ├── layouts/
 └── utilities/
```

---

## Installation Steps

1. Clone the repository

```bash
git clone https://github.com/SarthakKumbhar18/Doc-Locker-App.git
```

2. Open project in Android Studio

3. Sync Gradle files

4. Connect Firebase configuration

5. Run the application on emulator or Android device

---

## Future Improvements

* End-to-end document encryption
* OTP verification
* File sharing system
* Admin dashboard
* AI-based document categorization
* Multi-device synchronization

---

## Learning Outcomes

* Android application development using Java
* Firebase Authentication integration
* Firebase Storage handling
* Cloud database integration
* Secure document handling
* Android UI/UX implementation

