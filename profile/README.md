# 🐝 BeeSa OS — The Business Operating System

> **Satu Ekosistem Terpadu untuk Seluruh Skala Bisnis: Dari 1 Kasir UMKM hingga Grup Korporasi / Holding Multi-Entitas.**

Selamat datang di repositori resmi **BeeSa OS** (`@beesa-os`). 

BeeSa dirancang dengan filosofi **"Ecosystem ala Google Workspace"** untuk dunia operasional bisnis dan ritel: menyediakan antarmuka aplikasi kerja yang spesifik dan terfokus pada masing-masing peran staf lapangan, namun seluruhnya bermuara pada **satu pondasi data dan mesin backend terpadu (*Single Source of Truth*)**.

---

## 🎯 Visi & Filosofi Arsitektur

Banyak aplikasi bisnis di Indonesia terfragmentasi: aplikasi kasir POS terpisah dari pembukuan akuntansi, inventori gudang tidak sinkron dengan toko cabang, dan sistem HR penggajian berdiri sendiri di aplikasi lain.

BeeSa memecahkan masalah ini dengan membangun **arsitektur holistik**:

1. **Business-First & Invariants-Driven:** Logika proses bisnis, siklus hidup entitas, dan aturan akuntansi didefinisikan secara baku dalam spesifikasi formal sebelum baris kode ditulis.
2. **Contract-Driven & Single Source of Truth:** Komunikasi antar-produk terikat kontrak resmi OpenAPI 3.0 (REST) dan JSON Schema (Domain Events).
3. **Offline-First Resilience:** Kasir di toko tetap dapat memproses penjualan, mencetak struk thermal, dan menerima pembayaran secara instan meskipun internet padam total, dan otomatis tersinkronisasi saat koneksi pulih.
4. **Skalabilitas Tanpa Batas:** Dirancang dengan konsep hierarki kanonis:
   $$\text{Tenant (Akun SaaS)} \longrightarrow \text{Entity (Badan Hukum / PT / CV)} \longrightarrow \text{Business Line (Lini Usaha)} \longrightarrow \text{Location (Outlet / Gudang)}$$
   Satu sistem yang sama dapat digunakan oleh warung kelontong 1 outlet hingga grup korporasi yang memiliki multi-usaha (kafe, apotek, dan butik) dengan laporan konsolidasi finansial otomatis.

---

## 🏗️ Peta Arsitektur Ekosistem

```mermaid
flowchart TD
    subgraph CLIENTS ["Aplikasi Klien (Front-of-House & Back-of-House)"]
        POS_TOKO["BeeSa Toko (Retail POS)"]
        POS_FARMA["BeeSa Farma (Apotek POS)"]
        POS_RESTO["BeeSa Resto (F&B POS)"]
        WEB_ADMIN["BeeSa Web Console (Backoffice)"]
        ESS_APP["BeeSa People (Mobile Absensi)"]
    end

    subgraph GATEWAY ["Lapisan Integrasi (BFF & API Gateway)"]
        GW["beesa-gateway (Go / Reverse Proxy / Aggregator)"]
        AUTH_IDP["Authentik IdP (OIDC / RS256 JWT)"]
    end

    subgraph CORE ["Domain Kernel (beesa-core - 31 Microservices)"]
        ORG["Identity & Organization"]
        INV["Inventory (Batch & FEFO)"]
        SALES["Sales / POS Engine"]
        PROD["Production & Recipes"]
        RX["Prescription & Healthcare"]
        FIN["Finance & Double-Entry Ledger"]
        HR["HR & Payroll"]
        CRM["CRM & Customer Loyalty"]
        SYNC["Offline Sync Foundation"]
    end

    subgraph INFRA ["Infrastruktur Penyimpanan & Event Bus"]
        PG[("PostgreSQL 16 (Row-Level Security)")]
        NATS[("NATS JetStream (Transactional Outbox)")]
    end

    POS_TOKO --> GW
    POS_FARMA --> GW
    POS_RESTO --> GW
    WEB_ADMIN --> GW
    ESS_APP --> GW

    GW <--> AUTH_IDP
    GW --> ORG
    GW --> INV
    GW --> SALES
    GW --> PROD
    GW --> RX
    GW --> FIN
    GW --> HR
    GW --> CRM
    GW --> SYNC

    CORE --> PG
    CORE --> NATS
```

---

## 📦 Repositori Utama dalam Organisasi `@beesa-os`

Ekosistem BeeSa dikelola menggunakan strategi **Federated Multi-Repo (Hub-and-Spoke)** untuk menjaga isolasi teknologi dan kecepatan rilis:

| Repositori | Bahasa / Stack | Peran & Deskripsi |
|---|---|---|
| 🧠 [**`beesa-core`**](https://github.com/beesa-os/beesa-core) | **Go** + OpenAPI + JSON Schema | **Konstitusi & Single Source of Truth.** Memuat 31 modul domain *microservices*, aturan bisnis formal, conformance tests, dan database model dengan PostgreSQL RLS. |
| 🌐 [**`beesa-gateway`**](https://github.com/beesa-os/beesa-gateway) | **Go** | **BFF & API Gateway.** Pintu gerbang publik tunggal (`api.beesa.id`), validasi autentikasi RS256 Authentik, agregasi panggilan kasir, dan penanganan webhook pembayaran (QRIS/VA). |
| 📱 [**`beesa-pos`**](https://github.com/beesa-os/beesa-pos) | **Flutter (Dart)** | **Aplikasi Kasir Operasional (Android & Windows Desktop).** Menggunakan arsitektur *Single Engine, Pluggable Flavors* (`toko`, `farma`, `resto`) dengan mesin SQLite *offline-sync* dan driver printer thermal ESC/POS. |
| 💻 [**`beesa-web-console`**](https://github.com/beesa-os/beesa-web-console) | **Next.js & Tailwind CSS** | **Portal Manajemen Backoffice.** Dashboard terpusat untuk pemilik bisnis, staf gudang, supervisor, akuntan, dan HRD dengan navigasi dinamis berbasis hak akses (*RBAC*). |
| 🚀 [**`beesa-infra`**](https://github.com/beesa-os/beesa-infra) | **Docker Compose, Terraform & Bash** | **DevOps & Cloud Orchestration.** Konfigurasi tumpukan server produksi (Postgres 16 RLS, NATS JetStream, Authentik IdP), Traefik reverse proxy, dan prosedur Disaster Recovery. |
| 🎨 [**`beesa-design-system`**](https://github.com/beesa-os/beesa-design-system) | **DTCG Tokens + Dart & CSS Adapters** | **Pondasi Desain & Antarmuka Terpadu (BDS v2.0).** Sumber kebenaran desain, token warna WCAG AAA, spesifikasi 65 komponen, pola UX kasir offline, dan adapter native untuk Flutter dan Tailwind CSS v4. |

---

## 🛍️ Rangkaian Solusi Produk

### 1. Front-of-House (Aplikasi Kasir Operasional)
- 🛒 **BeeSa Toko (Retail):** Kasir berkecepatan tinggi dengan pemindai barcode intensif, multi-satuan/grosir, dan pencetakan struk instan.
- 💊 **BeeSa Farma (Apotek & Farmasi):** Pengelolaan resep dokter digital, penegakan batas kedaluwarsa berbasis **FEFO (*First-Expired, First-Out*)**, obat racikan (*Beyond-Use-Date*), dan perlindungan data pasien sesuai UU PDP.
- ☕ **BeeSa Resto (Kafe & Kuliner):** Manajemen denah meja, modifier menu (level gula/es/topping), sistem layar dapur (*Kitchen Display System / KDS*), dan pemecahan tagihan (*split bill*).

### 2. Back-of-House (Pusat Kontrol Bisnis)
- 📊 **BeeSa Console:** Pengelolaan master produk, stok multi-gudang (*Stock Opname*), penerimaan surat jalan *Purchase Order*, pembukuan akuntansi otomatis (*General Ledger*), dan laporan Laba Rugi real-time.
- 👥 **BeeSa People (HR & Payroll):** Absensi online staf berbasis GPS & selfie, pengaturan jadwal shift kerja, dan penggajian otomatis yang langsung terjurnal ke buku besar keuangan.
- 🎯 **BeeSa CRM:** Database pelanggan lintas unit usaha, pencatatan poin loyalitas otomatis dari kasir, dan pengiriman pesan promosi via WhatsApp.

---

## 💰 Strategi Monetisasi (Hybrid SaaS + Take-Rate)

1. **Subscription Berjenjang (Predictable ARR):**
   - **Starter Plan:** Sangat terjangkau untuk kasir tunggal UMKM mikro.
   - **Growth / Pro Plan:** Multi-cabang, inventori FEFO, mutasi gudang, dan akuntansi *double-entry*.
   - **Enterprise / Holding:** Multi-badan hukum (PT/CV), transaksi cermin *intercompany*, konsolidasi laporan grup, dan SLA khusus.
2. **Embedded Payment Take-Rate (The Core Cash Cow):**
   - Komisi bagi hasil transaksi (*MDR Sharing*) dari pemrosesan pembayaran digital QRIS, Virtual Account, dan settlement perbankan.
3. **Value-Added Vertical Modules:**
   - Add-on berbayar untuk kepatuhan farmasi/BPOM, manajemen produksi dapur pusat (*central kitchen*), dan kuota notifikasi WhatsApp Business API.
4. **Embedded Finance:**
   - Penyaluran pinjaman modal kerja (*Working Capital Financing*) bekerjasama dengan mitra perbankan/fintech terpercaya dengan skor kredit berbasis data perputaran stok dan arus kas yang tercatat di BeeSa Core.

---

## 🗺️ Roadmap Eksekusi

```
┌─────────────────────────┐     ┌─────────────────────────┐     ┌─────────────────────────┐
│   FASE 1: RETAIL POS    │ ──► │ FASE 2: FARMA & RESTO   │ ──► │   FASE 3: HOLDING &     │
│   (Bulan 1 - 3)         │     │   (Bulan 4 - 6)         │     │   EMBEDDED FINANCE      │
├─────────────────────────┤     ├─────────────────────────┤     ├─────────────────────────┤
│ • Gateway BFF Setup     │     │ • Modul Apotek (FEFO/RX)│     │ • Multi-Entity Holding  │
│ • Flutter POS Retail    │     │ • Modul Resto & KDS     │     │ • Konsolidasi Finansial │
│ • Web Backoffice Dasar  │     │ • Modul Pajak PPN 11%   │     │ • Modal Kerja (Fintech) │
│ • QRIS Payment Live     │     │ • Modul HR & Absensi    │     │ • Analytics Enterprise  │
└─────────────────────────┘     └─────────────────────────┘     └─────────────────────────┘
```

---

## 🤝 Standar Rekayasa & Kontribusi

Seluruh kontributor dan agent AI yang bekerja pada ekosistem ini wajib mematuhi standar berikut:
- **Konstitusi Arsitektur:** Wajib membaca dan mematuhi panduan di [`beesa-core/AGENTS.md`](https://github.com/beesa-os/beesa-core/blob/main/AGENTS.md).
- **Integritas Kontrak:** Setiap modifikasi API/Event wajib lulus verifikasi formal `node tooling/schema-validation/validate.mjs` dengan hasil **0 error, 0 warning**.
- **Dokumentasi Keputusan:** Perubahan arsitektural yang mengikat wajib dibukukan melalui Architecture Decision Records (ADR).

---

<p align="center">
  <b>BeeSa OS</b> &bull; Built with precision, engineered for scale.<br>
  &copy; 2026 BeeSa Ecosystem. All rights reserved.
</p>
