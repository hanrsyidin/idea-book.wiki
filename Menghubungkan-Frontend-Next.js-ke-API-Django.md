Bagus sekali! Backend kita sudah seperti stasiun radio yang siap mengudara dengan data. Sekarang, saatnya kita membangun "radionya"—yaitu frontend Next.js kita—untuk menangkap siaran tersebut dan menampilkannya kepada pendengar (pengguna).

Langkah selanjutnya adalah **Menghubungkan Frontend Next.js ke API Django** yang sudah kita buat.

Ini akan kita pecah menjadi dua bagian utama:
1.  **Mengambil dan Menampilkan Daftar Ide**: Kita akan membuat halaman Next.js memanggil `http://.../api/ideas/` dan menampilkan semua ide yang ada di database.
2.  **Membuat Form untuk Menambah Ide Baru**: Setelah bisa menampilkan, kita akan menambahkan form agar pengguna bisa mengirim ide baru dari Next.js ke database Django kita.

Ayo kita mulai dengan bagian pertama.

---

### **Langkah 6: Menampilkan Daftar Ide di Next.js**

Kita akan memodifikasi halaman utama aplikasi Next.js untuk mengambil data dari API Django kita.

**1. Pastikan Kedua Server Berjalan**

Sebelum memulai, pastikan Anda sudah menjalankan kedua server di **dua terminal yang terpisah**:
* **Terminal 1 (Backend):**
    ```bash
    # Di dalam folder /idea-book/backend/
    # Pastikan (venv) aktif
    python manage.py runserver
    ```
* **Terminal 2 (Frontend):**
    ```bash
    # Di dalam folder /idea-book/frontend/
    npm run dev
    ```

**2. Modifikasi Halaman Utama Next.js**

Buka file halaman utama Next.js Anda. Tergantung pada pilihan Anda saat instalasi, filenya kemungkinan besar adalah `frontend/app/page.js` atau `frontend/src/app/page.js`.

Hapus semua isi file tersebut dan ganti dengan kode di bawah ini:

```javascript
// frontend/app/page.js

// Fungsi ini akan berjalan di sisi server untuk mengambil data
async function getIdeas() {
  // Kita panggil API Django kita yang berjalan di port 8000
  // `cache: 'no-store'` penting agar kita selalu mendapatkan data terbaru
  const res = await fetch('http://127.0.0.1:8000/api/ideas/', { cache: 'no-store' });

  // Jika respons tidak OK (misalnya server Django mati), tampilkan error
  if (!res.ok) {
    throw new Error('Gagal mengambil data dari API Django');
  }

  return res.json();
}


// Ini adalah komponen halaman utama kita
export default async function HomePage() {
  // Panggil fungsi getIdeas dan tunggu datanya datang
  const ideas = await getIdeas();

  return (
    <main style={{ fontFamily: 'sans-serif', maxWidth: '800px', margin: 'auto', padding: '2rem' }}>
      <header style={{ borderBottom: '1px solid #ccc', paddingBottom: '1rem' }}>
        <h1 style={{ fontSize: '2.5rem', color: '#333' }}>Buku Ide 💡</h1>
        <p style={{ color: '#666' }}>Semua ide brilian Anda, di satu tempat.</p>
      </header>

      <section style={{ marginTop: '2rem' }}>
        <h2 style={{ fontSize: '1.8rem', color: '#333' }}>Daftar Ide</h2>
        
        {/* Jika tidak ada ide, tampilkan pesan */}
        {ideas.length === 0 && (
          <p style={{ color: '#888', fontStyle: 'italic' }}>Belum ada ide. Jadilah yang pertama!</p>
        )}

        {/* Jika ada ide, tampilkan dalam bentuk daftar */}
        <ul style={{ listStyle: 'none', padding: 0 }}>
          {ideas.map((idea) => (
            <li key={idea.id} style={{ background: '#f9f9f9', border: '1px solid #eee', borderRadius: '8px', padding: '1rem', marginBottom: '1rem' }}>
              <h3 style={{ margin: '0 0 0.5rem 0', color: '#0070f3' }}>{idea.title}</h3>
              <p style={{ margin: 0, color: '#444' }}>{idea.content}</p>
              <small style={{ display: 'block', marginTop: '1rem', color: '#999' }}>
                Dibuat pada: {new Date(idea.created_at).toLocaleString('id-ID')}
              </small>
            </li>
          ))}
        </ul>
      </section>
    </main>
  );
}
```

> **Dokumentasi Kode:**
> * `async function HomePage()`: Dengan `async`, kita memberitahu Next.js bahwa komponen ini adalah **React Server Component (RSC)**. Artinya, proses pengambilan data (`fetch`) akan terjadi di server sebelum halamannya dikirim ke browser pengguna. Ini membuat website lebih cepat.
> * `fetch('http://127.0.0.1:8000/api/ideas/', { cache: 'no-store' })`: Ini adalah perintah JavaScript untuk membuat permintaan GET ke API Django kita. Opsi `{ cache: 'no-store' }` memastikan bahwa setiap kali Anda membuka halaman, datanya akan diambil ulang dari server, bukan dari cache.
> * `ideas.map((idea) => ...)`: Ini adalah cara standar di React/JSX untuk melakukan *looping* pada array `ideas`. Untuk setiap `idea` di dalam array, kita membuat sebuah elemen `<li>` (list item) yang menampilkan judul dan kontennya.
> * `new Date(idea.created_at).toLocaleString('id-ID')`: Kita mengubah format tanggal dari string ISO menjadi format yang lebih mudah dibaca oleh orang Indonesia.

**3. Lihat Hasilnya di Browser**

Sekarang, buka browser Anda dan kunjungi alamat `http://localhost:3000`.

Jika semuanya berjalan lancar, Anda tidak lagi melihat halaman default Next.js, melainkan sebuah halaman berjudul "Buku Ide" yang menampilkan daftar semua ide yang sebelumnya telah Anda masukkan melalui API Django!

Ini adalah tonggak sejarah besar dalam proyek kita. Kedua bagian aplikasi (backend dan frontend) sekarang sudah bisa berkomunikasi.