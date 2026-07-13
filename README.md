# 🛡️ Libra Shield - Smart Productivity & Financial Vault App

> **An AI-powered, offline-first personal vault for Productivity, Meal Planning, and Secure Financial Tracking.**
> 
> *Developed by Libra Tech*

---

## 🇮🇩 Ringkasan Proyek (Bahasa Indonesia)

**Libra Shield** adalah aplikasi asisten pribadi terenkripsi yang dirancang untuk menjaga produktivitas harian dan keamanan finansial lo secara maksimal. Dibangun dengan kombinasi teknologi modern **Flutter** dan **Android Kotlin Native**, aplikasi ini berjalan 100% secara lokal (*offline-first*) untuk menjamin privasi data lo.

### 🌟 Fitur Utama
1. **🧠 AI Brain Dump (To-Do List):** Tulis catatan berantakan lo, lalu otomatisasi AI akan memotongnya menjadi poin tugas terstruktur lengkap dengan prioritas, estimasi, dan alarm pengingat otomatis.
2. **🛡️ Fort Knox Financial Vault (Kas Terenkripsi):** Catatan keuangan lo dilindungi enkripsi **AES-256 (SQLCipher)** tingkat militer dan sistem keamanan biometrik (Sidik Jari / FaceID).
3. **⏱️ Strict Pomodoro (Focus Mode):** Mode fokus tanpa toleransi yang memblokir aplikasi pengalih perhatian secara native (pembatasan foreground app). Dilengkapi fitur **Music App Whitelisting** (e.g. tetap bisa putar Spotify saat fokus) dan toleransi kunci layar HP.
4. **🍳 Meal Planner & Recipe Vault:** Rencanakan menu makanan mingguan lo, simpan resep dengan gambar tersembunyi, dan biarkan aplikasi menyusun daftar belanja secara otomatis.
5. **🔗 Anti-Phishing Link Manager:** Detektor tautan mencurigakan/typosquatting untuk menganalisis risiko phishing sebelum membuka URL.
6. **💡 AI Financial Advisor:** Bedah kesehatan keuangan lo dengan konsultasi interaktif berbasis otomatisasi AI secara lokal.

---

## 🇬🇧 Project Overview (English)

**Libra Shield** is an encrypted personal assistant application designed to maximize daily productivity and financial security. Built with a modern combination of **Flutter** and **Android Kotlin Native**, this application runs 100% locally (*offline-first*) to guarantee ultimate data privacy.

### 🌟 Core Features
1. **🧠 AI Brain Dump:** Write down your messy thoughts, and AI automation will automatically convert them into structured todo items with priorities, time estimates, and scheduled alarms.
2. **🛡️ Fort Knox Financial Vault:** Keep your transactions secure under **AES-256 (SQLCipher)** encryption protected by device biometrics (Fingerprint / FaceID).
3. **⏱️ Strict Pomodoro:** A zero-tolerance focus timer that natively blocks distracting apps. Features **Music App Whitelisting** (e.g., listening to Spotify while focusing) and lock screen compatibility.
4. **🍳 Meal Planner & Recipe Vault:** Plan weekly meals, store recipes securely, and auto-generate grocery shopping lists.
5. **🔗 Anti-Phishing Link Manager:** Intercepts and detects suspicious links (typosquatting, fishy TLDs) before opening them in the browser.
6. **💡 AI Financial Advisor:** Consult the AI advisor directly inside the app to analyze your spending habits and get saving tips.

---

## 📸 Screenshots (Tampilan Aplikasi)

> [!TIP]
> **Cara Menambahkan Screenshot:** 
> Silakan tangkap layar aplikasi di HP lo, buat folder `assets/screenshots/` di repositori ini, lalu simpan file gambar lo ke folder tersebut dengan nama yang sesuai di bawah ini agar otomatis tampil di halaman GitHub lo!

| Dashboard | Financial Vault | Strict Pomodoro | Meal Planner |
| :---: | :---: | :---: | :---: |
| ![Dashboard](assets/screenshots/dashboard.jpeg) | ![Vault](assets/screenshots/vault.jpeg) | ![Pomodoro](assets/screenshots/pomodoro.jpeg) | ![Meal Planner](assets/screenshots/meal.jpeg) |

---

## 🛠️ Tech Stack & Architecture (Teknologi & Arsitektur)

```mermaid
graph TD
    A[Flutter UI Layer] --> B[Dart Services]
    B --> C[Generative AI Engine]
    B --> D[Method Channels]
    D --> E[Kotlin Native Android]
    E --> F[Foreground App Blocker Service]
    B --> G[(SQLite Standar)]
    B --> H[(SQLCipher Enkripsi - AES-256)]
    
    style A fill:#4785FF,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#00E676,stroke:#333,stroke-width:2px,color:#fff
    style H fill:#E64A19,stroke:#333,stroke-width:2px,color:#fff
```

*   **UI Framework:** Flutter (Dart)
*   **Native Controller:** Android Kotlin Native (MainActivity, Background App Monitoring Service, Notification Interceptor)
*   **Databases:**
    1.  `brain_dump.db` (SQLite Standard) - To-Do lists.
    2.  `meal_planner.db` (SQLite Standard) - Recipes & Meal plans.
    3.  `financial_vault_secure.db` (SQLCipher AES-256) - Encrypted transactions.
*   **AI Engine:** Generative AI SDK
*   **Security:** Android Biometric API (`local_auth`)

---

## 🚀 Download & Installation (Panduan Instalasi)

### 📥 Direct Installation (Instalasi Langsung)
Bagi pengguna umum yang ingin langsung mencoba aplikasi tanpa perlu mengompilasi kode, Anda dapat langsung mengunduh file APK siap pasang:
1. Pergi ke halaman [GitHub Releases](https://github.com/Libra2694/libra-shield/releases) proyek ini.
2. Unduh file **`libra_shield.apk`** versi terbaru.
3. Buka file APK tersebut di HP Android Anda dan ikuti petunjuk instalasi.

---

### 💻 Development Setup (Build dari Kode Sumber)
Bagi developer yang ingin berkontribusi, memodifikasi, atau menjalankan aplikasi dalam mode debugging:

#### Prerequisites (Prasyarat)
*   Flutter SDK (^3.11.5)
*   Android SDK & JDK 17

#### Run the App (Jalankan Aplikasi)
1. Kloning repositori ini ke komputer Anda:
    ```bash
    git clone https://github.com/Libra2694/libra-shield.git
    cd libra_shield
    ```
2. Unduh semua dependensi pub:
    ```bash
    flutter pub get
    ```
3. Hubungkan HP Android dalam mode debugging (USB Debugging aktif), lalu jalankan:
    ```bash
    flutter run
    ```

---

## 🛡️ License & Developed By

*   **Developer:** Libra Tech Team
*   **License:** [MIT License](LICENSE) - Bebas digunakan, dimodifikasi, dan didistribusikan.

*Aplikasi ini dirancang demi keamanan data lokal tingkat tinggi. Semua data pribadi lo tetap berada di tangan lo sendiri.*
