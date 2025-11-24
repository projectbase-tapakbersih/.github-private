# System Tapak Bersih - Aplikasi Layanan Perawatan Sepatu

**System Tapak Bersih** adalah platform digital yang menyediakan layanan perawatan sepatu secara online dengan sistem penjemputan dan pengantaran. Aplikasi ini memberikan pengalaman yang transparan melalui tracking status pengerjaan real-time dan integrasi pembayaran multi-channel.

---

## 🎯 Tujuan Proyek

Platform ini bertujuan untuk memberikan kemudahan akses layanan perawatan sepatu melalui sistem pemesanan online, memperluas jangkauan pasar digital, meningkatkan efisiensi operasional, dan memberikan pengalaman customer yang transparan melalui status tracking real-time.


**DoD Checklist Daily Use**
Untuk setiap task dalam Sprint Backlog:
- [ ] Code complete dan committed ke repository
- [ ] Peer review done (min 1 approval)
- [ ] Unit tests written dan passing
- [ ] Integration tests passing (jika applicable)
- [ ] Manual testing selesai tanpa critical bugs
- [ ] Documentation updated
- [ ] Acceptance criteria met dan verified oleh PO
- [ ] Deployed ke staging environment
- [ ] Demo-ready untuk Sprint Review

## 🧩 Fitur Utama

### **Autentikasi dan Otorisasi**
- Registrasi dan login dengan email/nomor telepon
- Opsi login dengan OTP via WhatsApp/email
- Guest checkout tanpa registrasi
- Reset password melalui email/WhatsApp

### **Landing Page dan Katalog Layanan**
- Display katalog layanan perawatan (basic cleaning, deep cleaning, waterproofing)
- Informasi harga dan durasi pengerjaan
- Gallery hasil pekerjaan sebelum-sesudah
- Informasi cabang dan coverage area
- Section testimoni customer

### **Manajemen Pemesanan**
- Pemilihan jenis perawatan dan input detail sepatu
- Pemilihan lokasi, tanggal, dan jam penjemputan
- Validasi konfirmasi penggunaan kantong plastik (wajib)
- Aplikasi kode promo dan kalkulasi otomatis
- Simpan preferensi untuk pesanan berikutnya

### **Sistem Pembayaran**
- Integrasi QRIS untuk pembayaran instant
- Transfer bank (Mandiri, BNI) dengan virtual account
- Validasi pembayaran otomatis/manual
- Management status pembayaran dan notifikasi

### **Tracking dan Status Pengerjaan**
- Real-time status tracking dengan timeline estimasi:
  - Menunggu penjemputan
  - Dalam perjalanan ke workshop
  - Sedang dikerjakan
  - Selesai dikerjakan
  - Dalam pengantaran
  - Selesai
- Riwayat pesanan dengan filter dan opsi repeat order

### **Integrasi WhatsApp**
- Notifikasi otomatis untuk konfirmasi pesanan, update status, reminder
- Broadcast promo dengan template terpersonalisasi
- Scheduling broadcast

### **Management Promo dan Diskon**
- Sistem kode promo dengan berbagai jenis diskon
- Minimal pembelian, masa berlaku, dan kuota penggunaan
- Tracking penggunaan kode promo

### **Admin Dashboard**
- Overview pesanan harian (total, pending, proses, selesai)
- Monitoring pembayaran dan manajemen customer
- Report pendapatan dan management cabang

---

## 🔐 Keamanan & Performa

### **Persyaratan Performa**
- Response time create pesanan maksimal 2 detik
- Load halaman landing page maksimal 3 detik
- Mendukung 50 concurrent users
- Uptime sistem minimal 99%

### **Persyaratan Keamanan**
- Enkripsi data sensitif (pembayaran dan data pribadi)
- Secure session management
- Protection against SQL injection dan XSS
- Role-based access control untuk admin
- Audit trail untuk aktivitas penting

### **Usability**
- Responsive design dengan mobile-first approach
- Intuitive navigation dengan minimal clicks
- Dukungan browser modern dan berbagai device sizes

---

## 👥 Stakeholders

### **Primary Stakeholders**
- **Customer/Pengguna**: Pelanggan yang menggunakan jasa perawatan sepatu
- **Admin/Customer Service**: Tim yang mengelola pemesanan dan komunikasi
- **Manajemen**: Penerima laporan bisnis dan analisis performa

### **Secondary Stakeholders**
- **Kurir/Petugas Penjemputan**: Tim lapangan untuk penjemputan dan pengantaran
- **Teknisi**: Tim yang melakukan perawatan sepatu di workshop
- **Partner Pembayaran**: Provider QRIS, Bank Mandiri, BNI

---

## 📋 Aturan Bisnis

### **Aturan Customer**
- Konfirmasi penggunaan kantong plastik wajib sebelum pesanan
- Pembatalan maksimal 1 jam sebelum jadwal penjemputan
- Pembayaran harus dilakukan sebelum proses pengerjaan
- Kode promo hanya dapat digunakan 1x per customer

### **Aturan Operasional**
- Waktu operasional penjemputan: 08:00 - 20:00
- Durasi pengerjaan standar: 1-3 hari tergantung jenis perawatan
- Biaya antar-jemput gratis dalam radius 5km dari cabang
- Jam tunggu kurir maksimal 15 menit di lokasi penjemputan

### **Aturan Sistem**
- Notifikasi WhatsApp otomatis pada setiap update status
- Reminder pembayaran dikirim 2 jam sebelum deadline
- Auto-cancel pesanan jika pembayaran tidak dilakukan dalam 24 jam
- Data pesanan disimpan selama 2 tahun

---

## 🛠️ Teknologi

### **Technical Stack**
- **Frontend**: React.js dengan responsive design
- **Backend**: Laravel/Lumen API
- **Database**: MySQL/PostgreSQL
- **Mobile Support**: PWA (Progressive Web App)
- **Payment**: QRIS, Bank Transfer (Mandiri, BNI)
- **Notification**: WhatsApp Business API, Email SMTP

---

## 📅 Timeline Implementasi

### **Sprint 1 (Minggu 10-11): Core Development**
- Setup infrastruktur dan database
- Development landing page dan katalog
- Development sistem pemesanan dan pembayaran
- Integrasi payment gateway

### **Sprint 2 (Minggu 12-13): Notification & Tracking**
- Integrasi WhatsApp Business API
- Development status tracking system
- Admin dashboard basic

### **Sprint 3 (Minggu 14-15): Testing & Launch**
- User acceptance testing
- Production deployment
- Training admin dan customer service

---

## ✅ Kriteria Keberhasilan

- 95% customer menyelesaikan pemesanan dalam ≤3 menit
- 100% notifikasi WhatsApp terkirim dalam ≤1 menit setelah status update
- 99% accuracy dalam kalkulasi biaya dan penerapan promo
- System uptime ≥99% selama bulan pertama operasional
- Konversi pembayaran sukses ≥85% dari total pesanan

---

## ⚠️ Asumsi dan Kendala

### **Asumsi**
- Customer memiliki akses smartphone dan internet
- Customer familiar dengan pembayaran digital (QRIS, transfer bank)
- Partner payment gateway tersedia dan reliable
- WhatsApp Business API accessible untuk integrasi

### **Kendala**
- Integrasi dengan sistem akuntansi existing tidak termasuk dalam scope awal
- Fitur loyalty program excluded untuk MVP
- Multi-language support excluded untuk phase 1
- Integrasi dengan kurir third-party untuk future enhancement

## 📖 Glosarium

- **QRIS**: Quick Response Code Indonesian Standard - sistem pembayaran QR code standar Indonesia
- **Guest Checkout**: Proses pemesanan tanpa registrasi akun
- **Kantong Plastik Confirmation**: Persetujuan penggunaan packaging plastik untuk sepatu

---

## 📚 Referensi

- Standar UI/UX untuk e-commerce dan service platforms
- API documentation WhatsApp Business
- Payment gateway provider documentation
- Best practices untuk booking systems

> **System Tapak Bersih** - Memberikan pengalaman terbaik dalam perawatan sepatu dengan kemudahan digital dan layanan berkualitas.
