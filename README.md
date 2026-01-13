# 🎓 SaaS Digitalisasi Sekolah

Platform **SaaS Digitalisasi Sekolah/Madrasah/Pesantren** yang berfokus pada membantu kegiatan operasional sekolah seperti **absensi, akademik, konten publik, keuangan, dan manajemen data sekolah**, dengan dukungan **multi-tenant**, **custom domain**, dan **subscription-based system**.

---

## ✨ Fitur Utama

### 🏫 Core SaaS

* Multi-tenant (multi sekolah dalam satu aplikasi)
* Subscription & plan management
* Feature gating (fitur berdasarkan paket)
* Custom domain & subdomain sekolah
* Role & permission system

### 📚 Modul Sekolah

* Absensi siswa (manual / QR / geo-location)
* Akademik & rapor
* Manajemen kelas, guru, siswa
* Keuangan (SPP, koperasi – modular)
* Perpustakaan (opsional)

### 🌐 Public Profile Sekolah

* Profil sekolah
* Artikel / berita
* Galeri
* Pengumuman

### 🔔 Notifikasi

* WhatsApp API (queue-based)
* Email (opsional)

---

## 🧱 Arsitektur Sistem

### High-Level Architecture

```
Client (Browser / Mobile)
        │
        ▼
Web Server (Nginx)
        │
        ▼
Laravel Application
├── Core SaaS Layer
├── Internal Modules
├── Public Modules
├── REST API
└── Queue & Scheduler
        │
        ▼
PostgreSQL Database
```

---

## 🏗️ Technology Stack

### Backend

* **Laravel** (Monolith SaaS-ready)
* REST API oriented
* Queue & Scheduler

### Frontend

* Blade + Alpine.js
* Tailwind CSS

### Database

* **PostgreSQL**
* UUID primary keys
* Single database multi-tenant

### Infrastructure

* Nginx
* Cloudflare (SSL & domain proxy)
* VPS / Cloud Hosting

---

## 🧠 Multi-Tenant Strategy

* **Single database**
* Semua tabel tenant memiliki `school_id`
* Isolasi data melalui middleware

### Tenant Resolution Flow

1. Cek `custom_domain`
2. Jika tidak ada, cek `subdomain.platform.id`
3. Set konteks `school_id`

---

## 🌍 Domain Management

### Default Domain (Wajib)

```
{school}.platform.id
```

### Custom Domain (Paket Pro)

```
www.sekolahku.sch.id → CNAME → platform.id
```

### Kontrol Domain

* Input domain oleh sekolah
* Status: `pending`, `active`, `rejected`
* Aktivasi manual oleh Super Admin

---

## 🔐 Authentication & Authorization

### Role Utama

* Super Admin (Platform Owner)
* Admin Sekolah
* Guru / Staff
* Editor Konten

### Security Layer

* Middleware tenant isolation
* Policy & Gate per modul
* Subscription & feature check

---

## 🔁 Request Flow

### Public Request

```
Domain → Resolve School → Public Controller → View
```

### Internal Request

```
Auth → Resolve School → Subscription Check → Feature Check → Controller
```

### Action + Notification

```
Controller → DB → Event → Queue → WA API
```

---

## 🗄️ Database Design (Ringkas)

### Core Tables

* schools
* plans
* subscriptions
* features
* users
* roles

### School Modules

* students
* teachers
* classes
* attendances
* scores
* payments

### Public Content

* posts
* galleries

---

## 📦 Folder Structure (Laravel)

```
app/
├── Http/
│   ├── Controllers/
│   ├── Middleware/
│   └── Requests/
├── Models/
├── Services/
├── Events/
├── Jobs/
routes/
├── web.php
├── api.php
resources/
├── views/
├── js/
```

---

## 🚀 Deployment Strategy

### Initial Setup

* 1 VPS
* 1 PostgreSQL instance
* Queue worker
* Scheduler

### Scaling Plan

* Redis cache
* Separate queue workers
* CDN for public assets

---

## 🧩 Roadmap

### Phase 1 – MVP (0–3 bulan)

* Core SaaS
* Absensi
* Public profile sekolah

### Phase 2

* Keuangan & akademik
* Mobile API

### Phase 3

* Mobile App
* Advanced reporting

---

## 👨‍💻 Developer Notes

* Designed for **solo developer friendly**
* Modular & extensible
* Future-ready for React / Mobile App

---

## 📄 License

Private / Commercial SaaS

---

## 📬 Contact

Maintained by **Mitro (Muchamad Mitro Ubaidillah)**

GitHub: [https://github.com/mitro-ubaidillah](https://github.com/mitro-ubaidillah)
