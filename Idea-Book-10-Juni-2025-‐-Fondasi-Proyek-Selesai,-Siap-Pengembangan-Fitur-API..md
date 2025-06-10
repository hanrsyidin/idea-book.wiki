## Fase 1: Konseptualisasi dan Perencanaan Proyek
### Definisi Proyek: Kita menetapkan untuk membangun sebuah aplikasi web bernama "Buku Ide".
* Fungsi Inti: Menampilkan daftar ide dan menambahkan ide baru.
* Model Data: Sebuah ide akan memiliki judul, isi, dan tanggal dibuat.
* Pemilihan Arsitektur & Teknologi: Kita sepakat menggunakan arsitektur Decoupled (Terpisah) yang modern.

### Backend (Penyedia API):
* Bahasa: Python
* Framework: Django & Django REST Framework
* Database: PostgreSQL (sebuah pilihan sadar untuk database yang lebih kuat).
### Frontend (Konsumen API):
* Bahasa: JavaScript
* Framework: Next.js (di atas React).

## Fase 2: Penyiapan Lingkungan dan Struktur Proyek
### Struktur Folder Utama: Kita membuat struktur direktori monorepo yang rapi di dalam idea-book/.
* idea-book/backend/: Untuk semua kode Django.
* idea-book/frontend/: Untuk semua kode Next.js.
* Inisialisasi Frontend: Anda berhasil membuat aplikasi Next.js standar di dalam folder frontend/.

### Inisialisasi Backend: Kita menyiapkan lingkungan backend Django dari nol:
* Membuat dan mengaktifkan lingkungan virtual (venv) di dalam backend/ untuk isolasi dependensi.
* Membuat proyek Django (backend) dan aplikasi inti (api) di dalamnya.

## Fase 3: Konfigurasi Backend Django (Langkah Paling Detail)
### Instalasi Dependensi: Kita menginstal semua paket Python yang diperlukan ke dalam venv:

* django & djangorestframework
* django-cors-headers (untuk komunikasi frontend-backend)
* psycopg2-binary (driver untuk PostgreSQL)
* python-decouple & dj-database-url (untuk manajemen konfigurasi yang aman).

### Penyiapan Database: Kita berhasil melakukan konfigurasi PostgreSQL:

* Membuat user baru (ideabook_user) dengan password yang aman.
* Membuat database baru (buku_ide_db) yang dimiliki oleh user tersebut.

### Konfigurasi Keamanan dan Best Practice (settings.py): Ini adalah langkah penting di mana kita maju-mundur untuk mendapatkan hasil terbaik.

* Awalnya, kita berencana menulis kredensial database langsung di settings.py.
* Setelah diskusi, kita sampai pada solusi yang jauh lebih aman dan profesional:
* Membuat file .env di dalam backend/ untuk menyimpan semua informasi rahasia (SECRET_KEY, DATABASE_URL lengkap dengan password).
* Memodifikasi settings.py untuk membaca informasi dari .env menggunakan python-decouple dan dj-database-url.
* Mendaftarkan aplikasi (api, rest_framework, corsheaders) di INSTALLED_APPS dan MIDDLEWARE.

## Fase 4: Manajemen Kode dengan Git & GitHub
### Konfigurasi .gitignore:
* Kita membuat satu file .gitignore utama di folder root (idea-book/) yang berisi aturan untuk mengabaikan file dari Django dan Next.js, sebuah praktik terbaik untuk proyek monorepo.
### Inisialisasi & Pembersihan Git:
* Menjalankan git init di folder root.
* Mengidentifikasi dan menyelesaikan masalah "embedded repository" dengan menghapus folder .git yang otomatis dibuat oleh Next.js di dalam frontend/.

### Commit: Kita berhasil melakukan commit pertama yang bersih, berisi seluruh fondasi proyek yang telah disiapkan.