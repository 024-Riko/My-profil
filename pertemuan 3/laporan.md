# TUGAS PENDAHULUAN – 3

**Nama:** Riko Adisetiawan  
**NIM:** 2024620024

## Soal 1 — Bandingkan Bootstrap dan Tailwind CSS

Bootstrap dan Tailwind CSS sama-sama digunakan untuk membangun tampilan web, tetapi keduanya memiliki pendekatan yang berbeda. Bootstrap menyediakan komponen siap pakai, sedangkan Tailwind CSS menyediakan utility class untuk menyusun tampilan secara langsung di HTML.

| Aspek | Bootstrap | Tailwind CSS |
|---|---|---|
| Pendekatan | Berbasis komponen siap pakai | Berbasis utility class |
| Class kartu | `card`, `card-body`, `card-title`, `card-text` | `bg-white`, `rounded-lg`, `shadow-md`, `p-6` |
| Class tombol | `btn`, `btn-primary`, `btn-success` | `bg-blue-500`, `text-white`, `px-4`, `py-2`, `rounded` |
| Penulisan CSS | Style dasar komponen sudah disediakan | Tampilan dirangkai dari utility class |
| Kemudahan awal | Mudah karena komponen tersedia | Perlu memahami utility class |
| Fleksibilitas desain | Fleksibel dengan pola komponen | Sangat fleksibel untuk mengatur detail |

**Contoh kartu menggunakan Bootstrap:**

```html
<div class="card" style="width: 18rem;">
  <div class="card-body">
    <h5 class="card-title">Riko Adisetiawan</h5>
    <p class="card-text">Mahasiswa Teknik Informatika</p>
    <a href="#" class="btn btn-primary">Lihat Profil</a>
  </div>
</div>
```

**Contoh kartu menggunakan Tailwind CSS:**

```html
<div class="w-72 bg-white rounded-lg shadow-md p-6">
  <h2 class="text-xl font-bold">Riko Adisetiawan</h2>
  <p class="text-gray-600 mb-4">Mahasiswa Teknik Informatika</p>
  <button class="bg-blue-500 text-white px-4 py-2 rounded">
    Lihat Profil
  </button>
</div>
```

**Kesimpulan:** Menurut saya, Bootstrap lebih mudah digunakan oleh pemula karena menyediakan komponen siap pakai seperti card dan button, sehingga pengguna tidak perlu menyusun semua gaya dari awal.

## Soal 2 — Rancang Satu Kartu Biodata dengan Dua Pendekatan

**Sketsa kartu biodata:**

```text
┌─────────────────────────────┐
│          [ FOTO ]           │
│                             │
│       Riko Adisetiawan      │
│       NIM: 2024620024       │
│                             │
│       [ Lihat Profil ]      │
└─────────────────────────────┘
```

### A. Versi Komponen — Bootstrap

```html
<div class="card" style="width: 18rem;">
  <img src="foto.jpg" class="card-img-top" alt="Foto Riko">
  <div class="card-body">
    <h5 class="card-title">Riko Adisetiawan</h5>
    <p class="card-text">NIM: 2024620024</p>
    <a href="#" class="btn btn-primary">Lihat Profil</a>
  </div>
</div>
```

Class utama yang digunakan: `card`, `card-img-top`, `card-body`, `card-title`, `card-text`, `btn`, dan `btn-primary`.

Jumlah aturan CSS yang perlu ditulis secara manual untuk tampilan dasar adalah 0, dengan asumsi Bootstrap sudah dipasang dan gaya bawaan Bootstrap digunakan. Ada 7 class komponen Bootstrap yang digunakan pada HTML.

### B. Versi Utility — Tailwind CSS

```html
<div class="w-72 bg-white rounded-lg shadow-md overflow-hidden">
  <img src="foto.jpg"
       class="w-full h-48 object-cover"
       alt="Foto Riko">
  <div class="p-5">
    <h2 class="text-xl font-bold text-gray-800">
      Riko Adisetiawan
    </h2>
    <p class="text-gray-600 mb-4">NIM: 2024620024</p>
    <button class="bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-600">
      Lihat Profil
    </button>
  </div>
</div>
```

Jumlah class utility yang digunakan adalah 20: `w-72`, `bg-white`, `rounded-lg`, `shadow-md`, `overflow-hidden`, `w-full`, `h-48`, `object-cover`, `p-5`, `text-xl`, `font-bold`, `text-gray-800`, `text-gray-600`, `mb-4`, `bg-blue-500`, `text-white`, `px-4`, `py-2`, `rounded`, dan `hover:bg-blue-600`.

**Kesimpulan:** Versi Tailwind lebih mudah diubah warnanya karena warna dapat diganti langsung melalui utility class, misalnya `bg-blue-500` menjadi `bg-red-500`.

## Soal 3 — Amati Isi Token JWT

**Token yang dianalisis:**

```text
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvaG4gRG9lIiwiaWF0IjoxNTE2MjM5MDIyfQ.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

JWT terdiri dari 3 bagian yang dipisahkan oleh tanda titik: Header.Payload.Signature.

**Header** berisi informasi algoritma dan tipe token:

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload** berisi data berikut:

```json
{
  "sub": "1234567890",
  "name": "John Doe",
  "iat": 1516239022
}
```

| Nama data | Nilai |
|---|---|
| sub | 1234567890 |
| name | John Doe |
| iat | 1516239022 |

Signature adalah bagian ketiga token dan digunakan untuk membantu memverifikasi integritas token.

Password tidak boleh disimpan dalam payload JWT karena payload dapat didekode dan dibaca oleh siapa pun yang memperoleh token. JWT biasa tidak mengenkripsi payload. Password sebaiknya disimpan di database dalam bentuk hash yang aman, bukan sebagai teks biasa atau isi token.

## Soal 4 — Analogi Gerbang Kampus

### Authentication

Authentication adalah proses memeriksa identitas seseorang. Ketika masuk gerbang UNIRA, mahasiswa dapat diminta menunjukkan kartu identitas atau login menggunakan akun mahasiswa. Petugas atau sistem memeriksa apakah identitas tersebut valid.

Authentication menjawab pertanyaan, **“Siapa kamu?”**

### Authorization

Authorization adalah proses menentukan sumber daya atau tempat yang boleh diakses seseorang. Setelah masuk kampus, mahasiswa yang ingin masuk ruang server laboratorium harus diperiksa apakah memiliki izin.

Authorization menjawab pertanyaan, **“Kamu boleh mengakses apa?”**

Contohnya, seorang mahasiswa berhasil login dengan akun yang valid, tetapi bukan administrator atau teknisi laboratorium. Authentication berhasil, sedangkan authorization gagal karena mahasiswa tersebut tidak memiliki izin memasuki ruang server.

## Soal 5 — Peran di Aplikasi Nyata: GitHub

GitHub digunakan sebagai contoh aplikasi untuk menyimpan dan mengelola repository proyek. Hak akses pada GitHub dapat berbeda berdasarkan peran dan izin yang diberikan pada repository.

| No. | Peran | Contoh hak/fungsi |
|---|---|---|
| 1 | Owner | Mengatur repository, anggota, dan pengaturan akses sesuai kewenangannya |
| 2 | Maintainer | Membantu mengelola repository dan perubahan kode sesuai izin |
| 3 | Contributor | Mengajukan perubahan kode, misalnya melalui Pull Request |
| 4 | Viewer / Read-only | Melihat kode dan informasi repository tanpa hak mengubahnya |

Contoh fitur terbatas: mengubah pengaturan repository dan mengelola akses anggota hanya dapat dilakukan oleh pengguna yang memiliki izin yang sesuai, misalnya Owner. Contributor biasa tidak otomatis memiliki hak tersebut.

### Pengguna belum login — HTTP 401

```http
HTTP/1.1 401 Unauthorized
```

Status 401 digunakan ketika permintaan membutuhkan autentikasi tetapi pengguna belum terautentikasi atau kredensialnya tidak valid. Server belum dapat memastikan identitas pengguna.

### Pengguna sudah login tetapi tidak memiliki izin — HTTP 403

```http
HTTP/1.1 403 Forbidden
```

Status 403 digunakan ketika identitas pengguna sudah diketahui, tetapi pengguna tidak mempunyai izin untuk mengakses fitur atau resource tersebut.

| Status | Kondisi | Alasan |
|---|---|---|
| 401 Unauthorized | Belum login atau belum terautentikasi | Identitas pengguna belum berhasil diverifikasi |
| 403 Forbidden | Sudah login tetapi tidak memiliki izin | Identitas diketahui, tetapi akses tidak diperbolehkan |

---

**Nama:** Riko Adisetiawan  
**NIM:** 2024620024