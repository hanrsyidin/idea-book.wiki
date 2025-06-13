Luar biasa! Fondasi kita sudah kokoh, sekarang saatnya membangun lantai pertama dari aplikasi kita. Kita akan membuat "jantung" dari backend kita, yaitu API yang bisa melakukan operasi **CRUD** (*Create, Read, Update, Delete*) untuk "Buku Ide" kita.

Kita akan melakukannya dalam 4 langkah utama:
1.  **Model**: Mendefinisikan struktur data "Ide" di database.
2.  **Serializer**: Mengubah data dari database menjadi format JSON yang bisa dikirim lewat internet.
3.  **View**: Menangani logika permintaan HTTP (misalnya, jika ada permintaan GET, kirim daftar ide).
4.  **URL**: Menentukan alamat endpoint API kita (misalnya, `.../api/ideas/`).

Ayo kita mulai!

---

### Langkah 1: Membuat Model `Idea`

Model adalah cetak biru untuk tabel di database kita. Kita akan mendefinisikannya di file `api/models.py`.

Buka file `backend/api/models.py` dan tambahkan kode berikut:

```python
# backend/api/models.py
from django.db import models

class Idea(models.Model):
    title = models.CharField(max_length=255)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.title
```

> **Dokumentasi:**
> * `class Idea(models.Model)`: Kita membuat sebuah kelas bernama `Idea` yang mewarisi semua fungsionalitas model dari Django.
> * `title` & `content`: Ini adalah kolom di tabel database kita, masing-masing untuk teks singkat dan teks panjang.
> * `created_at = models.DateTimeField(auto_now_add=True)`: Ini adalah kolom spesial. `auto_now_add=True` memberitahu Django untuk secara otomatis mengisi kolom ini dengan waktu saat sebuah ide pertama kali dibuat.
> * `def __str__(self)`: Ini adalah metode bantuan agar saat kita melihat objek `Idea` di admin Django, yang ditampilkan adalah judulnya, bukan `Idea object (1)`.

---

### Langkah 2: Membuat `IdeaSerializer`

Serializer bertugas sebagai penerjemah. Ia mengambil data dari model Python kita dan mengubahnya menjadi format JSON yang bisa dimengerti oleh frontend Next.js.

1.  Buat file baru di dalam folder `api` bernama `serializers.py`.
2.  Buka file `backend/api/serializers.py` tersebut dan isi dengan kode ini:

```python
# backend/api/serializers.py
from rest_framework import serializers
from .models import Idea

class IdeaSerializer(serializers.ModelSerializer):
    class Meta:
        model = Idea
        fields = ['id', 'title', 'content', 'created_at']
```

> **Dokumentasi:**
> * `class IdeaSerializer(serializers.ModelSerializer)`: Kita menggunakan `ModelSerializer` yang secara ajaib akan menangani sebagian besar pekerjaan penerjemahan berdasarkan model yang kita berikan.
> * `class Meta`: Ini adalah kelas konfigurasi untuk serializer.
> * `model = Idea`: Memberitahu serializer untuk menggunakan model `Idea` kita.
> * `fields = [...]`: Menentukan kolom mana saja dari model `Idea` yang ingin kita ekspos ke dunia luar melalui API. `id` adalah Primary Key yang dibuat otomatis oleh Django.

---

### Langkah 3: Membuat `IdeaViewSet`

*View* adalah tempat logika inti API berada. Ia menerima permintaan web dan memutuskan respons apa yang harus dikirim kembali. Kita akan menggunakan `ModelViewSet`, sebuah kelas super dari Django REST Framework yang sudah menyediakan semua logika CRUD untuk kita.

Buka file `backend/api/views.py` dan ganti isinya dengan:

```python
# backend/api/views.py
from rest_framework import viewsets
from .models import Idea
from .serializers import IdeaSerializer

class IdeaViewSet(viewsets.ModelViewSet):
    """
    API endpoint that allows ideas to be viewed or edited.
    """
    queryset = Idea.objects.all().order_by('-created_at')
    serializer_class = IdeaSerializer
```

> **Dokumentasi:**
> * `class IdeaViewSet(viewsets.ModelViewSet)`: Dengan hanya mewarisi `ModelViewSet`, kita secara otomatis mendapatkan fungsionalitas untuk `list` (GET), `create` (POST), `retrieve` (GET by id), `update` (PUT), dan `destroy` (DELETE).
> * `queryset = Idea.objects.all().order_by('-created_at')`: Memberitahu view ini data apa yang harus diambil. Kita mengambil semua objek `Idea` dan mengurutkannya berdasarkan tanggal dibuat (yang paling baru akan muncul pertama kali).
> * `serializer_class = IdeaSerializer`: Memberitahu view ini untuk menggunakan `IdeaSerializer` sebagai "penerjemah"-nya.

---

### Langkah 4: Mengatur URL API

Langkah terakhir adalah membuat alamat atau "endpoint" untuk API kita. Kita ingin agar saat seseorang mengakses `http://.../api/ideas/`, mereka akan terhubung ke `IdeaViewSet` kita.

1.  Buat file baru di dalam folder `api` bernama `urls.py`.
2.  Buka file `backend/api/urls.py` tersebut dan isi dengan kode ini:

    ```python
    # backend/api/urls.py
    from django.urls import path, include
    from rest_framework.routers import DefaultRouter
    from .views import IdeaViewSet

    # Membuat sebuah router
    router = DefaultRouter()
    # Mendaftarkan ViewSet kita dengan router
    router.register(r'ideas', IdeaViewSet, basename='idea')

    # URL patterns sekarang di-generate otomatis oleh router
    urlpatterns = router.urls
    ```
3.  Sekarang, kita perlu memberitahu proyek Django utama kita untuk menyertakan URL dari aplikasi `api` ini. Buka file `backend/backend/urls.py` dan modifikasi:

    ```python
    # backend/backend/urls.py
    from django.contrib import admin
    from django.urls import path, include # Pastikan 'include' sudah di-import

    urlpatterns = [
        path('admin/', admin.site.urls),
        # Tambahkan baris ini
        path('api/', include('api.urls')),
    ]
    ```

> **Dokumentasi:** `DefaultRouter` adalah alat canggih lain dari DRF yang secara otomatis membuat semua pola URL yang dibutuhkan untuk `ViewSet` (seperti `/api/ideas/` untuk daftar dan `/api/ideas/1/` untuk detail ide dengan id 1).

---

### Langkah 5: Migrasi Database dan Uji Coba

Karena kita telah membuat model database baru, kita perlu memberitahu Django untuk menerapkannya ke PostgreSQL.

1.  Di terminal Anda (pastikan `venv` aktif dan Anda berada di folder `backend`), jalankan:

    ```bash
    # Membuat file instruksi migrasi
    python manage.py makemigrations

    # Menjalankan instruksi tersebut ke database
    python manage.py migrate
    ```
2.  Terakhir, jalankan server pengembangan:
    ```bash
    python manage.py runserver
    ```

3.  **Uji Coba!** Buka browser Anda dan kunjungi:
    **`http://127.0.0.1:8000/api/ideas/`**

Anda akan disambut oleh antarmuka **Browsable API** dari Django REST Framework. Saat ini, datanya masih kosong `[]`.

**Untuk mengetes:**
* Scroll ke bawah ke bagian form "HTML form".
* Isi `title` dan `content`, lalu klik tombol "POST".
* Halaman akan me-refresh, dan sekarang Anda akan melihat ide yang baru saja Anda buat muncul di daftar!

Selamat! Anda baru saja membangun sebuah API fungsional penuh dengan Django. Backend Anda sekarang siap untuk mengirim dan menerima data.