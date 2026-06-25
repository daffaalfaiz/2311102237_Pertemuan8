# Penjelasan Singkat Tiap Widget - Kamera & Notifikasi

Aplikasi Flutter ini dirancang untuk memenuhi modul praktikum dengan mengintegrasikan fitur pengambilan media (kamera dan galeri) serta sistem notifikasi lokal. Berikut penjelasan singkat mengenai widget-widget utama yang digunakan dalam aplikasi ini:

---

## 1. Widget Layout & Struktur Dasar
- **`MaterialApp`**: Berfungsi sebagai root widget dari aplikasi Flutter. Widget ini mengonfigurasi tema global aplikasi (warna primer, font, dll.) dan menetapkan halaman utama (`HomeScreen`) yang akan dimuat pertama kali.
- **`Scaffold`**: Menyediakan kerangka tata letak visual standar untuk halaman. Widget ini menampung `AppBar` di bagian atas dan area konten utama (`body`) di bagian tengah.
- **`AppBar`**: Menampilkan bar judul di bagian atas halaman dengan aksen warna ungu indigo premium (`0xFF6C63FF`) untuk memberikan visual yang menarik.
- **`SafeArea`**: Membungkus area tampilan pada layar untuk memastikan bahwa konten aplikasi tidak tertutup oleh status bar, notch (poni), atau navigation bar bawaan sistem perangkat.
- **`SingleChildScrollView`**: Membuat konten dalam halaman dapat digulirkan secara vertikal jika tinggi total konten melebihi tinggi layar (sangat penting untuk mencegah overflow pada layar perangkat yang kecil).

---

## 2. Widget Pengaturan Baris dan Kolom (Layout)
- **`Column`**: Menyusun widget anak secara vertikal dari atas ke bawah. Digunakan untuk menata kartu header, kotak pratinjau foto, teks instruksi, dan tombol aksi secara urut.
- **`Row`**: Menyusun widget anak secara horizontal dari kiri ke kanan. Digunakan pada kartu header untuk menjejajarkan ikon media dan judul tugas, serta pada `CameraScreen` untuk memosisikan tombol flash dan tombol kembali.
- **`Stack`**: Memungkinkan penumpukan widget anak satu di atas yang lain. Digunakan pada:
  1. Halaman utama: Menempatkan tombol "Hapus Foto" (tanda silang) tepat di atas pojok kanan gambar pratinjau.
  2. Halaman kamera: Menempatkan tombol kontrol (kembali, flash, jepret) di atas live feed kamera.
- **`Positioned`**: Digunakan khusus di dalam `Stack` untuk mengatur posisi koordinat anak secara absolut (misalnya pojok kanan atas, atau bagian bawah tengah).

---

## 3. Widget Konten, Dekorasi & Styling
- **`Container`**: Widget serbaguna untuk membungkus, memberi margin, padding, warna latar belakang, border, radius sudut melengkung, serta bayangan (`BoxShadow`) pada kartu pratinjau dan header.
- **`ClipRRect`**: Digunakan untuk memotong (clip) widget anak dengan sudut yang membulat (`BorderRadius`). Sangat berguna agar foto yang ditampilkan dari file/network memiliki sudut membulat rapi mengikuti desain kartu.
- **`Divider`**: Menampilkan garis pembatas tipis horizontal untuk memisahkan bagian konten utama dengan metadata foto.
- **`SelectableText`**: Menampilkan teks metadata path gambar yang dapat disalin (copied) oleh pengguna.
- **`CircleAvatar`**: Menampilkan ikon atau gambar dengan bentuk lingkaran. Digunakan untuk latar belakang tombol kembali dan flash di halaman kamera.

---

## 4. Widget Tombol & Interaksi
- **`ElevatedButton.icon`**: Tombol utama berlatar belakang warna penuh dengan bayangan (elevation) yang dilengkapi dengan ikon kamera. Digunakan untuk memicu aksi pembukaan kamera langsung (Camera API).
- **`OutlinedButton.icon`**: Tombol dengan batas garis luar tipis dan ikon galeri untuk aksi memilih foto dari galeri perangkat.
- **`GestureDetector`**: Mendeteksi gestur interaksi pengguna (seperti `onTap`). Digunakan pada tombol lingkaran jepret di halaman kamera untuk memicu fungsi `_takePicture`.
- **`InkWell`**: Menyediakan area interaktif dengan efek riak air (ripple effect) ketika ditekan. Digunakan pada tombol hapus foto di atas pratinjau gambar.

---

## 5. Widget Khusus Hardware & Media
- **`CameraPreview`**: Widget khusus dari package `camera` yang merender aliran frame video (live feed) langsung dari lensa kamera perangkat secara real-time.
- **`FittedBox` & `OverflowBox`**: Digunakan untuk membungkus `CameraPreview` agar ukuran pratinjau kamera dapat menyesuaikan dimensi layar dengan mode `BoxFit.cover` tanpa terjadi distorsi atau peregangan aspek rasio gambar.
