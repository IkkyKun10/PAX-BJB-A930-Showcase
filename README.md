<div align="center">

<img src="docs/images/hero_pax_bjb_a930.jpg" alt="PAX BJB A930 EDC Payment Banner" width="100%" />

# 💳 PAX BJB A930 — Aplikasi EDC Payment Bank BJB

**Showcase & Technical Overview aplikasi Terminal Electronic Data Capture (EDC) Android untuk layanan Perbankan, Mini Banking, PPOB, QRIS, Penerimaan Negara (MPN G2/G3), dan Pembayaran Kartu EMV pada perangkat PAX A930.**

[![Source](https://img.shields.io/badge/Source%20Code-Private%20Repository-64748b?style=for-the-badge&logo=github&logoColor=white)](#)
[![Platform](https://img.shields.io/badge/Platform-Android%20(API%2019--25)-173d71?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Device](https://img.shields.io/badge/Terminal-PAX%20A930-2f6ab8?style=for-the-badge)](https://www.paxtechnology.com)
[![Language](https://img.shields.io/badge/Java-8-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![EMV](https://img.shields.io/badge/EMV-Contact%20%26%20Contactless-FD4800?style=for-the-badge)](#)

</div>

> **Catatan Portofolio:** Repositori ini merupakan **etalase dokumentasi publik** (*Public Portfolio Showcase*). Source code utama aplikasi bersifat *proprietary / private* untuk menjaga kerahasiaan parameter perbankan dan integrasi internal.

---

## 📖 Tentang Project

**PAX BJB A930** adalah aplikasi pembayaran dan layanan keagenan perbankan berbasis Android yang dirancang khusus untuk terminal **EDC PAX A930** milik **Bank BJB**. Aplikasi ini mengintegrasikan pemrosesan kartu **EMV (Swipe, Insert Chip, dan Contactless NFC)** melalui modul kernel `:eemv` dan **PAX NeptuneLite SDK**, serta menyediakan berbagai layanan transaksi finansial maupun non-finansial bagi agen dan merchant.

### 🎯 Highlight Pengembangan & Kontribusi Teknis
- **Implementasi Layanan Pembayaran & Penerimaan Negara**: Pengembangan alur transaksi **MPN G3**, **BPJS Ketenagakerjaan** (pendaftaran, verifikasi, & pembayaran), **PBB-P2**, **E-Samsat**, dan **PPOB**.
- **Keamanan Sesi & Stabilitas Terminal**: Perbaikan bug *session logout* dan implementasi mekanisme *session inactivity timeout* otomatis saat terminal tidak digunakan.
- **Integrasi Perangkat Keras EDC**: Pemanfaatan **PAX NeptuneLiteApi** untuk pembacaan kartu EMV/NFC, *PIN Entry Device* (PED), serta pencetakan struk termal.

---

## ✨ Fitur Utama

<table>
  <tr>
    <td width="50%" valign="top">

### 🏦 Mini Banking & Kartu EMV
- **Setor & Tarik Tunai** (*Deposit & Cash Withdrawal*)
- **Transfer Dana**: Transfer Antar Rekening BJB & Antar Bank
- **Pembayaran Kartu EMV**: Mendukung *Magnetic Swipe*, *IC Chip*, dan *Contactless NFC*
- **Pre-Auth, Void, Installment & Offline**: Dukungan transaksi kartu lengkap serta *Info Saldo* & *Mini Statement*

### 📱 QRIS & Dompet Digital
- **QRIS Dinamis & Statis**: Generate QR transaksi merchant & *Inquiry* status pembayaran
- **Scan QR**: Pemindaian kode QR langsung dari kamera terminal
- **Layanan E-Cash & Dana**: Dukungan transaksi uang elektronik & saldo

    </td>
    <td width="50%" valign="top">

### 🧾 Payment, PPOB & Layanan Negara
- **BPJS Ketenagakerjaan**: Pendaftaran peserta, verifikasi, dan pembayaran iuran bulanan
- **MPN G2 & MPN G3**: Pembayaran Penerimaan Negara (pajak & PNBP)
- **PBB-P2 & E-Samsat**: Pembayaran Pajak Bumi & Bangunan serta pajak kendaraan daerah
- **PPOB Lengkap**: Pulsa & Paket Data, Token/Tagihan PLN, PDAM, dan Pascabayar

### 🛡️ Manajemen Terminal & Keamanan
- **Operator Login & Session Timeout**: Otentikasi operator dengan fitur *auto-logout* saat terminal tidak aktif (*inactivity timeout*)
- **Settlement & Cetak Struk**: Rekapitulasi total amount & fee per layanan, cetak ulang (*reprint*), dan *audit trail*
- **Terminal & Key Management**: Dukungan PED (*PIN Entry Device*), TMK/UART key loading, dan integrasi **PAXSTORE**

    </td>
  </tr>
</table>

---

## 🎨 UI Showcase

Ilustrasi antarmuka aplikasi di bawah ini dibuat berdasarkan struktur layout XML aktual dan palet warna resmi aplikasi (`#173d71`, `#2f6ab8`, `#0ca1f7`, `#FD4800`):

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/ui_login_operator.png" alt="Login Operator" width="240" /><br />
      <b>1. Login Operator</b><br />
      <sub>Otentikasi ID & PIN operator dengan keypad POS bawaan.</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/ui_main_menu.png" alt="Menu Utama" width="240" /><br />
      <b>2. Menu Utama</b><br />
      <sub>Grid menu 3 kolom untuk akses cepat seluruh layanan EDC.</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/ui_card_payment.png" alt="Pembayaran Kartu EMV" width="240" /><br />
      <b>3. Pembayaran Kartu (EMV)</b><br />
      <sub>Pembacaan kartu Swipe, Insert Chip, dan Tap NFC.</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/ui_qris_scan.png" alt="QRIS Payment" width="240" /><br />
      <b>4. QRIS Payment</b><br />
      <sub>Tampilan kode QR dinamis beserta nominal & timer berlaku.</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/ui_ppob_services.png" alt="Layanan Khusus BPJS TK & PPOB" width="240" /><br />
      <b>5. BPJS TK, MPN G3 & PPOB</b><br />
      <sub>Layanan pembayaran iuran, pajak daerah, & penerimaan negara.</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/ui_settlement.png" alt="Total Settlement" width="240" /><br />
      <b>6. Settlement & Rekap</b><br />
      <sub>Rekapitulasi batch per layanan, total nominal, fee, & cetak struk.</sub>
    </td>
  </tr>
</table>

---

## 🏗️ Arsitektur Sistem

Aplikasi menggunakan arsitektur multi-modul Gradle yang memisahkan lapisan logika bisnis/transaksi dengan kernel pemrosesan kartu EMV:

```text
PAX BJB A930 Architecture
├── :app  (Application Layer)
│   ├── Menu & UI Flow      — MiniBanking, Payment, QRIS, MPN G3, BPJS TK, PPOB
│   ├── Transaction Engine  — State machine transaksi, settlement, & cetak struk
│   ├── Security & Session  — Operator logon, inactivity timeout, & TMK/PED key handling
│   └── Device Abstraction  — Wrapper untuk PAX NeptuneLiteApi & thermal printer
│
└── :eemv (EMV Kernel Layer)
    ├── Contact EMV         — Pemrosesan kartu IC Chip (L1/L2)
    └── Contactless (CLSS)  — Pemrosesan Tap NFC & manajemen parameter EMV
```

---

## 🛠️ Tech Stack

| Komponen | Teknologi / SDK |
| :--- | :--- |
| **Bahasa & Runtime** | Java 8 (`JavaVersion.VERSION_1_8`) |
| **Platform** | Android SDK (API 19 – API 25) |
| **PAX Hardware SDK** | `PaxNeptuneLiteApi` (Card Reader, PED, Thermal Printer) |
| **PAX Cloud / Store** | `paxstore-sdk-java` |
| **UI & Komponen** | Android Support Library (`appcompat-v7`, `recyclerview-v7`), `bga-banner`, `SearchableSpinner` |
| **Image & Utilitas** | `Glide`, `NineOldAndroids`, `SLF4J-Android`, `LeakCanary` |
