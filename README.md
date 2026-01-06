
# 🏏 Cricbuzz Live Android App

A modern Android application built with **Kotlin** and **Jetpack Compose** that provides **live cricket scores, match details, scorecards, squads, and real-time updates** using a clean and scalable architecture.

This project follows **Clean Architecture + MVVM** principles and is designed for learning, scalability, and professional Android development practices.

---

## ✨ Features

* 🏏 Live matches, upcoming & results
* 📊 Detailed scorecards (batting, bowling, extras, partnerships)
* ⏱️ Ball-by-ball overs view
* 🧑‍🤝‍🧑 Team squads & Playing XI
* 🔍 Match search functionality
* ⚡ Smooth UI with Jetpack Compose
* 💉 Dependency Injection
* 🌐 API-based real-time data fetching
* ✨ Shimmer loading effects

---

## 🧱 Architecture

The project follows **Clean Architecture** with **MVVM**:

Presentation (UI)
↓
Domain (Business Logic)
↓
Data (API / Repository)

### Why this architecture?

* Clear separation of concerns
* Easy testing
* Scalable for large apps
* Industry-standard approach

---

## 🛠️ Tech Stack

* **Language:** Kotlin
* **UI:** Jetpack Compose
* **Architecture:** Clean Architecture + MVVM
* **Dependency Injection:** Hilt / Manual DI
* **Networking:** Retrofit
* **State Management:** ViewModel + State
* **Asynchronous:** Coroutines
* **Navigation:** Compose Navigation
* **Version Control:** Git & GitHub

---

## 📂 Project Structure

cricbuzzlive
│
├── data
│   ├── remote
│   │   ├── api          – Retrofit API interfaces
│   │   ├── dto          – Network DTOs & mappers
│   │   ├── network      – Network module
│   │   └── repository   – Repository implementations
│   └── repository       – Fake / test repositories
│
├── di                   – Dependency Injection modules
│
├── domain
│   ├── models           – Core business models
│   └── repository       – Repository interfaces
│
├── presentation
│   ├── components       – Reusable UI components
│   ├── navigation       – App navigation graph
│   ├── screens          – Feature-wise UI screens
│   │   ├── home
│   │   ├── matchdetails
│   │   └── search
│   └── viewmodel        – ViewModels & UI state
│
├── ui
│   └── theme            – App theming (colors, typography)
│
└── utils                – Utility classes

---

## 📱 Screens Implemented

* Home Screen (Live / Upcoming / Results)
* Match Details

  * Info
  * Live
  * Overs
  * Scorecard
  * Squads
* Search Screen
* Shimmer Loading UI

---

## ⚙️ Setup & Installation

1. Clone the repository
   git clone [https://github.com/ketakipawar27/cricbuzz-live-android.git](https://github.com/ketakipawar27/cricbuzz-live-android.git)

2. Open the project in **Android Studio**

3. Sync Gradle files

4. Run the app on

* Android Emulator
* Physical Android device

---

## 🔮 Future Enhancements

* 🔔 Live match notifications
* ⭐ Favorite teams & matches
* 🌙 Dark mode
* 👤 User profiles
* 📈 Advanced player statistics
* 🧪 Unit & UI testing

---

## 🎯 Purpose of Project

* Hands-on Android development practice
* Learning Clean Architecture & MVVM
* API integration
* Jetpack Compose mastery
* Portfolio / academic project

---

## 👩‍💻 Author

Ketaki Pawar
GitHub: [https://github.com/ketakipawar27](https://github.com/ketakipawar27)

---

## 📄 Disclaimer

This project is built for **educational and learning purposes**.
All data belongs to their respective sources.

---

If you want, next I can:

* Shorten this for **college submission**
* Add **badges**
* Write **viva explanation**
* Make a **resume-ready summary**

Just tell me 👍
