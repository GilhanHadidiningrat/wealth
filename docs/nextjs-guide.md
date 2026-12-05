# Belajar Next.js untuk Pemula

## 1. Apa Itu Next.js?

**Next.js adalah alat untuk membantu kita membuat website dan aplikasi web menggunakan JavaScript dan React.**

Supaya lebih mudah dipahami, bayangkan kamu ingin membangun sebuah rumah.

Untuk membangun rumah, kamu membutuhkan:
- Bahan bangunan.
- Alat untuk membangun.
- Denah rumah.
- Sistem listrik dan air.
- Aturan agar rumah bisa dibangun dengan baik.

Membangun website juga mirip seperti membangun rumah.

| Teknologi | Ibarat Membangun Rumah |
|---|---|
| JavaScript | Alat dan bahan untuk membangun |
| React | Cara menyusun bagian-bagian rumah |
| Next.js | Sistem pembangunan yang menyediakan struktur dan aturan |
| Database | Gudang untuk menyimpan barang |
| Browser | Tempat orang melihat dan menggunakan rumah |

Jadi, **React membantu kita membuat tampilan website, sedangkan Next.js membantu kita membangun website dengan sistem yang lebih lengkap.**

Next.js dibuat menggunakan React. Artinya, Next.js bukan pengganti React, tetapi teknologi yang dibangun di atas React.

---

## 2. Apa Fungsi Next.js?

Bayangkan kamu sedang membuat aplikasi keuangan bernama WEALTH.

Di dalam aplikasi tersebut ada halaman dashboard, transaksi, profil, dan pengaturan.

Next.js membantu kita membuat dan mengatur bagian-bagian tersebut.

### A. Membuat dan Mengatur Halaman (Routing)

Routing adalah sistem yang mengatur halaman apa yang harus dibuka ketika pengguna memilih alamat website tertentu.

**Analogi:**

Bayangkan sebuah sekolah memiliki banyak ruangan:
- Ruang kelas.
- Ruang guru.
- Perpustakaan.
- Ruang kepala sekolah.

Setiap ruangan memiliki alamat atau lokasi masing-masing.

Website juga seperti itu. Setiap halaman memiliki alamat yang berbeda.

Contoh:

| Alamat Website | Halaman |
|---|---|
| `wealth.com` | Halaman utama |
| `wealth.com/dashboard` | Dashboard |
| `wealth.com/transactions` | Halaman transaksi |
| `wealth.com/profile` | Halaman profil |

Di Next.js, kita bisa membuat halaman hanya dengan menyusun folder dan file.

Contoh:

```text
app/
├── page.tsx
├── dashboard/
│   └── page.tsx
├── transactions/
│   └── page.tsx
└── profile/
    └── page.tsx
```

Artinya:
- `page.tsx` membuat halaman utama.
- Folder `dashboard` membuat halaman dashboard.
- Folder `transactions` membuat halaman transaksi.
- Folder `profile` membuat halaman profil.

Kita tidak perlu membuat sistem perpindahan halaman dari nol.

### B. Membuat Tampilan Website (UI)

UI adalah singkatan dari User Interface, yaitu tampilan yang dilihat dan digunakan oleh pengguna.

Contohnya:
- Tombol.
- Menu.
- Form.
- Grafik.
- Tabel.
- Sidebar.

**Analogi:**

Jika website adalah sebuah rumah, UI adalah semua bagian yang bisa kamu lihat, seperti pintu, jendela, meja, dan kursi.

Next.js menggunakan React untuk membantu kita membuat bagian-bagian tersebut.

Bagian kecil ini disebut **Component**.

Contohnya, kita membuat satu komponen tombol. Tombol tersebut bisa digunakan berkali-kali tanpa harus menulis ulang seluruh kodenya.

### C. Mengambil Data

Aplikasi biasanya membutuhkan data untuk ditampilkan.

Contohnya, aplikasi WEALTH membutuhkan data:
- Total pemasukan.
- Total pengeluaran.
- Saldo.
- Riwayat transaksi.

Next.js bisa membantu mengambil data dari database atau API, kemudian menampilkannya di halaman website.

**Analogi:**

Bayangkan database adalah gudang penyimpanan barang.

Ketika kamu membutuhkan barang tertentu, kamu meminta petugas gudang untuk mengambilnya.

Next.js berperan membantu proses pengambilan data tersebut agar bisa ditampilkan kepada pengguna.

### D. Membuat API

API adalah perantara yang memungkinkan dua sistem saling berkomunikasi dan bertukar data.

**Analogi:**

Bayangkan kamu sedang makan di restoran.

1. Kamu memilih makanan dari menu.
2. Kamu menyampaikan pesanan kepada pelayan.
3. Pelayan menyampaikan pesanan ke dapur.
4. Dapur menyiapkan makanan.
5. Pelayan mengantarkan makanan kepadamu.

Dalam aplikasi:
- Pengguna adalah pelanggan.
- API adalah pelayan.
- Server adalah dapur.
- Database adalah tempat penyimpanan bahan dan data.

Next.js memiliki fitur bernama **Route Handlers** untuk membuat API sendiri.

Contoh alamat API:

```text
/api/transactions
```

API tersebut bisa digunakan untuk mengambil atau menyimpan data transaksi.

### E. Membantu Website Ditemukan Google (SEO)

SEO adalah cara membuat website lebih mudah ditemukan melalui Google.

Contohnya, ketika seseorang mencari "aplikasi pengelola keuangan", kita ingin website kita bisa muncul di hasil pencarian.

**Analogi:**

Bayangkan website adalah sebuah toko.

SEO seperti memasang papan nama, memberikan petunjuk lokasi, dan membuat toko mudah ditemukan oleh orang yang sedang mencari produk tertentu.

Next.js menyediakan beberapa fitur yang membantu SEO, seperti pengaturan judul halaman, deskripsi, dan cara menampilkan konten kepada mesin pencari.

---

## 3. Bagaimana Cara Kerja Next.js?

Untuk memahami Next.js, kita perlu mengenal istilah bernama Rendering.

**Rendering adalah proses mengubah kode program menjadi tampilan website yang bisa dilihat oleh pengguna.**

Bayangkan kamu memesan sebuah kue.

Ada beberapa cara kue tersebut disiapkan.

### A. CSR (Client-Side Rendering)

CSR adalah cara membuat tampilan website menggunakan browser milik pengguna.

**Analogi:**

Kamu membeli kue yang masih berupa bahan-bahan.

Setelah sampai di rumah, kamu sendiri yang mengolah bahan tersebut sampai menjadi kue.

Cara kerjanya:

1. Pengguna membuka website.
2. Browser menerima kode JavaScript.
3. Browser menjalankan kode tersebut.
4. Tampilan website dibuat di browser.

Kelebihan:
- Cocok untuk website yang banyak interaksi.
- Banyak perubahan tampilan bisa dilakukan langsung di browser.

Kekurangan:
- Tampilan awal terkadang membutuhkan waktu lebih lama.
- SEO membutuhkan pengaturan tambahan.

### B. SSR (Server-Side Rendering)

SSR adalah cara membuat tampilan website di server sebelum dikirim ke browser.

**Analogi:**

Kamu memesan kue di toko.

Kamu tidak perlu membuatnya sendiri karena toko sudah menyiapkan kue tersebut. Kamu tinggal menerima dan menikmatinya.

Cara kerjanya:

1. Pengguna membuka website.
2. Server menyiapkan halaman.
3. Server mengirimkan halaman ke browser.
4. Browser menampilkan halaman.

Kelebihan:
- Konten awal sudah disiapkan oleh server.
- Cocok untuk halaman yang datanya sering berubah.

Kekurangan:
- Server harus bekerja setiap kali halaman perlu dibuat.
- Membutuhkan sumber daya server.

### C. SSG (Static Site Generation)

SSG adalah cara membuat halaman website terlebih dahulu sebelum ada pengguna yang membukanya.

**Analogi:**

Toko membuat banyak kue terlebih dahulu sebelum pelanggan datang.

Ketika pelanggan datang, kue sudah tersedia. Pelanggan tidak perlu menunggu proses pembuatan.

Contoh penggunaan:
- Blog.
- Dokumentasi.
- Halaman informasi.
- Artikel.

Kelebihan:
- Halaman bisa dibuka dengan cepat.
- Tidak perlu membuat ulang halaman setiap kali ada pengunjung.

Kekurangan:
- Data tidak otomatis berubah ketika database berubah.
- Perlu proses pembaruan halaman.

### D. ISR (Incremental Static Regeneration)

ISR adalah cara memperbarui halaman statis secara bertahap tanpa harus membangun ulang seluruh website.

**Analogi:**

Toko sudah membuat banyak kue untuk dijual.

Ketika stok kue tertentu habis atau resep berubah, toko hanya memperbarui bagian yang diperlukan, bukan membuat ulang semua kue.

Contohnya:
- Katalog produk.
- Halaman berita.
- Daftar artikel.

---

## 4. Apa Kelebihan Next.js?

Berikut beberapa kelebihan Next.js.

1. **Mudah mengatur halaman:** Kita bisa membuat halaman melalui folder dan file.
2. **Menggunakan React:** Bisa memanfaatkan komponen React.
3. **Mendukung SEO:** Membantu website lebih mudah dibaca mesin pencari.
4. **Optimasi gambar:** Memiliki fitur untuk membantu gambar dimuat dengan lebih baik.
5. **Bisa membuat API:** Tidak harus membuat backend terpisah untuk semua kebutuhan.
6. **Mendukung Server Components:** Sebagian pekerjaan bisa dilakukan di server.
7. **Bisa dikembangkan:** Cocok untuk aplikasi yang nantinya memiliki banyak fitur.

**Analogi:**

Next.js seperti paket peralatan membangun rumah yang sudah menyediakan banyak kebutuhan dasar. Kita tidak perlu mencari dan memasang semuanya satu per satu.

---

## 5. Apa Kekurangan Next.js?

Meskipun memiliki banyak kelebihan, Next.js juga memiliki kekurangan.

### A. Lebih Sulit untuk Pemula

Sebelum memahami Next.js, kita perlu mengenal beberapa hal:
- JavaScript.
- React.
- TypeScript.
- Cara kerja server.
- Cara kerja browser.

**Analogi:**

Kamu tidak bisa langsung mengendarai mobil balap jika belum bisa mengendarai sepeda.

Kamu perlu belajar dari dasar terlebih dahulu.

### B. Memiliki Banyak Aturan

Next.js memiliki aturan tertentu dalam menyusun file dan folder.

Contohnya:

| Nama File | Kegunaan |
|---|---|
| `page.tsx` | Membuat halaman |
| `layout.tsx` | Membuat kerangka halaman |
| `loading.tsx` | Menampilkan halaman loading |
| `error.tsx` | Menampilkan halaman ketika terjadi error |
| `route.ts` | Membuat API |

**Analogi:**

Seperti sekolah yang memiliki aturan penggunaan setiap ruangan. Kita harus mengetahui fungsi setiap ruangan agar tidak salah menggunakannya.

### C. Bisa Terlalu Rumit untuk Project Sederhana

Jika hanya ingin membuat website sederhana yang berisi tulisan dan gambar, Next.js mungkin tidak diperlukan.

**Analogi:**

Kamu tidak perlu menggunakan truk untuk mengantarkan satu buah pensil.

Gunakan alat sesuai kebutuhan.

### D. Perlu Memahami Server dan Browser

Ada kode yang berjalan di server dan ada kode yang berjalan di browser.

Jika tidak memahami perbedaannya, kita bisa mengalami error.

Contohnya, kode yang membutuhkan interaksi pengguna tidak bisa sembarangan dijalankan sebagai Server Component.

---

## 6. Kapan Sebaiknya Menggunakan Next.js?

Next.js cocok untuk membuat aplikasi yang memiliki banyak halaman, fitur, dan kebutuhan pengelolaan data.

Contoh:

| Project | Cocok Menggunakan Next.js? |
|---|---|
| Blog | Ya |
| Website perusahaan | Ya |
| Toko online | Ya |
| Dashboard keuangan | Ya |
| Aplikasi manajemen keuangan | Ya |
| Aplikasi SaaS | Ya |
| Website sederhana berisi satu halaman | Belum tentu |

### Kapan Tidak Perlu Menggunakan Next.js?

Jika project hanya membutuhkan:
- Satu halaman sederhana.
- Tampilan informasi tanpa banyak interaksi.
- Website statis sederhana.

Maka menggunakan HTML, CSS, dan JavaScript biasa bisa lebih sederhana.

**Ingat:** Teknologi yang bagus bukan berarti harus selalu digunakan. Pilih teknologi berdasarkan masalah yang ingin diselesaikan.

---

## 7. Apa Perbedaan React dan Next.js?

Pertanyaan ini sering membingungkan pemula.

Sederhananya:

- React adalah library untuk membuat tampilan website.
- Next.js adalah framework yang menggunakan React dan menyediakan fitur tambahan.

**Analogi:**

Bayangkan React adalah mesin mobil.

Mesin membantu mobil bergerak, tetapi kamu masih membutuhkan bagian lain seperti roda, rem, setir, dan sistem lainnya.

Next.js seperti paket sistem mobil yang menggunakan mesin tersebut dan menyediakan banyak bagian tambahan agar mobil bisa digunakan dengan lebih lengkap.

| React | Next.js |
|---|---|
| Library | Framework |
| Fokus membuat tampilan | Membantu membangun aplikasi web |
| Routing perlu ditambahkan jika dibutuhkan | Routing tersedia secara bawaan |
| Pengaturan rendering lebih banyak ditentukan oleh developer dan tools yang digunakan | Menyediakan berbagai pilihan rendering |
| Tidak menyediakan API server bawaan | Memiliki fitur untuk membuat API |

---

## 8. Apa Itu App Router?

App Router adalah sistem yang digunakan Next.js untuk mengatur halaman website.

**Analogi:**

Bayangkan sebuah gedung memiliki banyak ruangan.

Setiap ruangan memiliki nama dan fungsi masing-masing.

App Router membantu mengatur ruangan tersebut berdasarkan folder dan file.

Contoh struktur project:

```text
my-app/
│
├── app/
│   ├── page.tsx
│   ├── layout.tsx
│   │
│   ├── dashboard/
│   │   └── page.tsx
│   │
│   ├── transactions/
│   │   └── page.tsx
│   │
│   └── profile/
│       └── page.tsx
│
├── components/
│   ├── Navbar.tsx
│   └── Sidebar.tsx
│
├── public/
│
└── package.json
```

Penjelasan:

| Folder/File | Fungsi |
|---|---|
| `app/` | Tempat mengatur halaman |
| `page.tsx` | Isi halaman |
| `layout.tsx` | Kerangka halaman |
| `components/` | Tempat menyimpan komponen |
| `public/` | Tempat menyimpan gambar dan ikon |
| `package.json` | Menyimpan informasi dan daftar kebutuhan project |

---

## 9. Apa Itu Server Components dan Client Components?

Ini adalah salah satu konsep paling penting dalam Next.js.

Bayangkan sebuah restoran memiliki dua jenis pekerjaan:

1. Pekerjaan di dapur.
2. Pekerjaan yang berhubungan langsung dengan pelanggan.

Dalam Next.js, kita juga memiliki dua jenis komponen.

### A. Server Components

Server Components adalah komponen yang dijalankan di server.

Server Components merupakan jenis komponen default di App Router.

**Analogi:**

Dapur restoran bertugas memasak makanan. Pelanggan tidak perlu masuk ke dapur untuk melihat proses memasak.

Contoh pekerjaan Server Components:
- Mengambil data dari database.
- Menampilkan daftar transaksi.
- Mengolah data di server.
- Menampilkan informasi dari server.

Contoh kode:

```tsx
export default function DashboardPage() {
  return (
    <div>
      <h1>Dashboard WEALTH</h1>
      <p>Selamat datang!</p>
    </div>
  );
}
```

### B. Client Components

Client Components adalah komponen yang membutuhkan interaksi langsung dengan pengguna di browser.

**Analogi:**

Pelayan restoran berinteraksi langsung dengan pelanggan. Pelanggan bisa berbicara, memesan makanan, dan memberikan respons.

Contoh pekerjaan Client Components:
- Tombol yang bisa diklik.
- Form untuk memasukkan data.
- Dropdown.
- Modal.
- Mengubah tampilan ketika tombol ditekan.

Untuk membuat Client Component, tambahkan `"use client"` di bagian paling atas file.

Contoh:

```tsx
"use client";

import { useState } from "react";

export default function Counter() {
  const [jumlah, setJumlah] = useState(0);

  return (
    <div>
      <h2>Jumlah: {jumlah}</h2>

      <button onClick={() => setJumlah(jumlah + 1)}>
        Tambah
      </button>
    </div>
  );
}
```

**Kesimpulan:**

- Server Components = Pekerjaan yang dilakukan di server.
- Client Components = Pekerjaan yang membutuhkan interaksi di browser.

Tidak semua komponen harus menggunakan `"use client"`. Gunakan hanya ketika memang dibutuhkan.

---

## 10. Apakah Next.js Bisa Menjadi Backend?

Jawabannya: Bisa, untuk banyak kebutuhan backend aplikasi web.

Biasanya ketika membuat website, kita mengenal tiga bagian:

1. Frontend: Bagian yang dilihat pengguna.
2. Backend: Bagian yang mengolah data dan menjalankan aturan aplikasi.
3. Database: Tempat menyimpan data.

**Analogi:**

Bayangkan sebuah restoran:

| Bagian Aplikasi | Analogi Restoran |
|---|---|
| Frontend | Meja dan menu yang dilihat pelanggan |
| Backend | Dapur yang mengolah pesanan |
| Database | Gudang penyimpanan bahan |

Next.js bisa membantu mengerjakan bagian frontend dan sebagian pekerjaan backend.

Contoh fitur backend Next.js:
- Membuat API.
- Menyimpan data.
- Mengambil data.
- Memproses permintaan pengguna.
- Menjalankan Server Actions.

Namun, untuk aplikasi yang lebih kompleks, kita juga bisa menggunakan backend terpisah seperti:
- Node.js + Express.
- NestJS.
- Python + FastAPI.
- Django.

---

## 11. Contoh Penggunaan Next.js pada Project WEALTH

Sekarang kita hubungkan materi ini dengan project yang sedang kita bangun.

WEALTH adalah aplikasi untuk membantu seseorang mengelola keuangan pribadi.

Di dalamnya terdapat beberapa fitur:

| Fitur WEALTH | Fungsi Next.js |
|---|---|
| Login | Mengatur halaman login dan integrasi autentikasi |
| Dashboard | Menampilkan ringkasan keuangan |
| Tambah Transaksi | Membuat form interaktif |
| Riwayat Transaksi | Mengambil dan menampilkan data |
| Grafik Keuangan | Menampilkan visualisasi data |
| Profil | Mengatur halaman profil |
| API | Menghubungkan aplikasi dengan server |
| Database | Menghubungkan aplikasi dengan tempat penyimpanan data |

### Contoh: Pengguna Menambahkan Transaksi

Misalnya pengguna ingin mencatat pengeluaran sebesar Rp50.000.

Prosesnya:

1. Pengguna membuka halaman transaksi.
2. Pengguna mengisi form.
3. Pengguna menekan tombol Simpan.
4. Data dikirim ke server.
5. Server memeriksa apakah data sudah benar.
6. Data disimpan ke database.
7. Dashboard menampilkan informasi terbaru.

**Analogi:**

Seperti pelanggan yang memesan makanan di restoran. Pesanan diterima pelayan, diproses dapur, lalu hasilnya diberikan kepada pelanggan.

Itulah gambaran sederhana bagaimana Next.js membantu aplikasi bekerja.

---

## 12. Teknologi yang Biasanya Digunakan Bersama Next.js

Untuk membangun aplikasi yang lengkap, Next.js biasanya digunakan bersama teknologi lain.

| Teknologi | Fungsi Sederhana |
|---|---|
| React | Membuat tampilan aplikasi |
| TypeScript | Membantu memastikan jenis data tidak salah |
| Tailwind CSS | Mengatur warna, ukuran, jarak, dan tampilan |
| PostgreSQL | Menyimpan data aplikasi |
| Prisma / Drizzle | Mempermudah komunikasi dengan database |
| Auth.js | Membantu membuat sistem login |
| Zod | Memeriksa apakah data yang dimasukkan sudah benar |
| Recharts | Membuat grafik |
| Git | Menyimpan riwayat perubahan kode |
| GitHub | Menyimpan dan membagikan project |

Kita tidak harus mempelajari semuanya sekaligus. Pelajari satu per satu sesuai kebutuhan project.

---

## 13. Kesimpulan

Next.js adalah framework yang membantu kita membangun website dan aplikasi web menggunakan React.

Hal-hal yang perlu diingat:

1. React membantu membuat tampilan website.
2. Next.js membantu mengatur aplikasi secara lebih lengkap.
3. Routing digunakan untuk mengatur halaman.
4. Rendering adalah proses mengubah kode menjadi tampilan.
5. Server Components berjalan di server.
6. Client Components digunakan untuk interaksi di browser.
7. API membantu sistem saling berkomunikasi.
8. Database digunakan untuk menyimpan data.
9. Next.js bisa digunakan untuk membuat frontend dan sebagian backend.

### Urutan Belajar yang Disarankan

Jika kamu masih pemula, jangan langsung mempelajari semua fitur Next.js.

Belajar secara bertahap:

1. JavaScript dasar.
2. TypeScript dasar.
3. React dasar.
4. Next.js dan App Router.
5. Server Components dan Client Components.
6. Membuat form dan mengolah data.
7. Membuat API.
8. Menghubungkan database.
9. Membuat sistem login.
10. Melakukan deployment.

**Prinsip belajar:**

Jangan hanya menghafal pengertian. Cobalah membuat sesuatu dari setiap materi yang dipelajari.

Tujuan akhirnya bukan sekadar memahami Next.js, tetapi mampu menggunakannya untuk membangun aplikasi sungguhan seperti WEALTH.
