Luar biasa! Halaman kita sekarang sudah bisa 'membaca' dan menampilkan data dari backend. Ini adalah pencapaian besar.

Sekarang, mari kita lengkapi siklusnya dengan memberikan kemampuan 'menulis' atau **membuat ide baru langsung dari halaman Next.js kita**.

Kita akan menambahkan sebuah form di halaman tersebut. Saat form diisi dan disubmit, kita akan mengirim data tersebut ke API Django kita menggunakan `POST` request.

---

### Langkah 7: Membuat Form untuk Menambah Ide Baru

Untuk membuat form yang interaktif (bisa diketik, bisa diklik), kita perlu mengubah komponen halaman kita dari *Server Component* menjadi **Client Component**. Ini karena interaksi pengguna seperti `onClick` atau `onChange` hanya bisa ditangani di browser (klien), bukan di server.

**1. Ubah Menjadi Client Component dan Tambahkan Hooks**

Buka kembali file `frontend/app/page.js` dan kita akan melakukan beberapa modifikasi signifikan.

* Tambahkan `"use client";` di baris paling atas file.
* Import `useState` dari React untuk mengelola input form.
* Import `useRouter` dari Next.js untuk me-refresh halaman setelah berhasil submit.

**2. Ganti Kode `page.js` Anda**

Ganti seluruh isi file `frontend/app/page.js` Anda dengan kode yang sudah diperbarui di bawah ini. Saya sudah menambahkan form dan logika untuk mengirim data.

```javascript
// frontend/app/page.js

// Langkah 1: Tambahkan ini di baris paling atas untuk menjadikannya Client Component
"use client"; 

// Langkah 2: Import hooks yang kita butuhkan
import { useState, useEffect } from 'react';
import { useRouter } from 'next/navigation';

// Definisikan bentuk (shape) dari objek Idea
interface Idea {
  id: number;
  title: string;
  content: string;
  created_at: string;
}

// Komponen utama kita
export default function HomePage() {
  // State untuk menyimpan daftar ide
  const [ideas, setIdeas] = useState<Idea[]>([]);
  // State untuk mengelola input dari form
  const [title, setTitle] = useState('');
  const [content, setContent] = useState('');
  // Gunakan router untuk navigasi/refresh
  const router = useRouter();

  // Fungsi untuk mengambil data ide
  const fetchIdeas = async () => {
    const res = await fetch('http://127.0.0.1:8000/api/ideas/', { cache: 'no-store' });
    if (!res.ok) {
      console.error('Gagal mengambil data');
      return;
    }
    const data = await res.json();
    setIdeas(data);
  };

  // Gunakan useEffect untuk mengambil data saat komponen pertama kali dimuat
  useEffect(() => {
    fetchIdeas();
  }, []);

  // Langkah 3: Fungsi untuk menangani submit form
  const handleSubmit = async (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault(); // Mencegah form me-refresh halaman secara default

    // Kirim data ke API Django
    const res = await fetch('http://127.0.0.1:8000/api/ideas/', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ title, content }),
    });

    if (res.ok) {
      // Jika berhasil, kosongkan form
      setTitle('');
      setContent('');
      // Dan refresh data untuk menampilkan ide baru
      router.refresh();
    } else {
      console.error('Gagal menyimpan ide');
    }
  };

  return (
    <main style={{ fontFamily: 'sans-serif', maxWidth: '800px', margin: 'auto', padding: '2rem' }}>
      <header style={{ borderBottom: '1px solid #ccc', paddingBottom: '1rem', marginBottom: '2rem' }}>
        <h1 style={{ fontSize: '2.5rem', color: '#333' }}>Buku Ide 💡</h1>
        <p style={{ color: '#666' }}>Semua ide brilian Anda, di satu tempat.</p>
      </header>

      {/* Langkah 4: Tambahkan Form di sini */}
      <section style={{ marginBottom: '2rem' }}>
        <h2 style={{ fontSize: '1.8rem', color: '#333' }}>Tambah Ide Baru</h2>
        <form onSubmit={handleSubmit} style={{ display: 'flex', flexDirection: 'column', gap: '1rem' }}>
          <input
            type="text"
            placeholder="Judul Ide"
            value={title}
            onChange={(e) => setTitle(e.target.value)}
            required
            style={{ padding: '0.8rem', fontSize: '1rem', borderRadius: '4px', border: '1px solid #ccc' }}
          />
          <textarea
            placeholder="Jelaskan idemu..."
            value={content}
            onChange={(e) => setContent(e.target.value)}
            required
            rows={4}
            style={{ padding: '0.8rem', fontSize: '1rem', borderRadius: '4px', border: '1px solid #ccc', resize: 'vertical' }}
          />
          <button type="submit" style={{ padding: '0.8rem', fontSize: '1rem', color: 'white', backgroundColor: '#0070f3', border: 'none', borderRadius: '4px', cursor: 'pointer' }}>
            Simpan Ide
          </button>
        </form>
      </section>

      <section>
        <h2 style={{ fontSize: '1.8rem', color: '#333' }}>Daftar Ide</h2>
        
        {ideas.length === 0 && (
          <p style={{ color: '#888', fontStyle: 'italic' }}>Belum ada ide. Jadilah yang pertama!</p>
        )}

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

### Perubahan Utama yang Kita Lakukan

1.  **`"use client";`**: Mengubah komponen menjadi *Client Component* agar bisa interaktif.
2.  **`useState`**: Kita menggunakan `useState` untuk membuat variabel "state". `ideas` untuk menyimpan daftar ide, `title` dan `content` untuk menyimpan teks yang diketik pengguna di form.
3.  **`useEffect`**: Kita memindahkan logika `fetch` data ke dalam `useEffect` agar ia dijalankan di sisi klien saat komponen pertama kali dimuat.
4.  **`<form>`**: Kita menambahkan elemen form JSX yang rapi.
5.  **`handleSubmit`**: Ini adalah fungsi yang akan dijalankan saat tombol "Simpan Ide" diklik.
    * Ia mencegah perilaku default form.
    * Ia mengirim data `title` dan `content` ke API Django kita menggunakan `fetch` dengan `method: 'POST'`.
    * Ia mengirim `headers: { 'Content-Type': 'application/json' }` untuk memberitahu Django bahwa kita mengirim data dalam format JSON.
6.  **`router.refresh()`**: Jika POST berhasil, `router.refresh()` akan memuat ulang data dari server dengan cara yang cerdas (tanpa me-refresh seluruh halaman) sehingga ide baru Anda akan langsung muncul di daftar.

### Apa yang Harus Dilakukan Sekarang?

1.  Simpan file `page.js` yang sudah diperbarui.
2.  Pastikan kedua server (Django dan Next.js) masih berjalan.
3.  Lihat halaman `http://localhost:3000` di browser Anda.

Anda sekarang akan melihat sebuah form "Tambah Ide Baru" di atas daftar ide Anda. Coba isi formnya, klik **"Simpan Ide"**, dan saksikan ide baru Anda muncul di daftar secara instan!