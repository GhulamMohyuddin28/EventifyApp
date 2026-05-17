# Eventify

Eventify is a Flutter-based event management and ticketing application built with Firebase.  
The application allows users to discover events, save favorite events, manage bookings, and generate digital QR-based tickets.

---

## 🚀 Features

- Firebase Authentication
- Google Sign-In
- Event Discovery
- Event Details Screen
- Favorite Events
- Ticket Booking System
- QR Code Digital Tickets
- Admin Panel
- User Profile Management
- Dark & Light Theme Support
- Firebase Firestore Database
- Firebase Storage Integration

---

## 🛠️ Tech Stack

### Frontend
- Flutter
- Dart

### Backend & Services
- Firebase Core
- Firebase Authentication
- Cloud Firestore
- Firebase Storage

### Packages & Libraries
- Google Sign-In
- QR Flutter
- HTTP
- URL Launcher
- Image Picker
- Intl
- Location

---

## 📁 Project Structure

```bash
lib/
├── models/
│   └── event_model.dart
│
├── screens/
│   ├── auth/
│   ├── admin_screen.dart
│   ├── digital_ticket_screen.dart
│   ├── event_detail_screen.dart
│   ├── favorite_screen.dart
│   ├── home_screen.dart
│   ├── main_screen.dart
│   ├── profile_screen.dart
│   ├── splash_screen.dart
│   └── tickets_screen.dart
│
├── services/
│   ├── auth_service.dart
│   ├── favorites_service.dart
│   ├── theme_service.dart
│   └── tickets_service.dart
│
├── widgets/
│   ├── event_card.dart
│   └── ticket_card.dart
│
├── firebase_options.dart
└── main.dart
