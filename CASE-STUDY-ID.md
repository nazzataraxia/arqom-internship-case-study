# Studi Kasus Magang — Divisi IT, PT Arqom Technology Innovation

**Abid Nasrullah** · Elektronika dan Instrumentasi, Universitas Gadjah Mada
**Peran:** Magang Divisi IT, di bawah Manajer Project
**Fokus:** Troubleshooting jaringan kantor, pengembangan aplikasi mobile portal
karyawan, dan fitur Performance Review berbasis website

> Ini studi kasus yang sudah dibersihkan. Isinya masalah, peran saya, dan
> pelajaran yang saya dapat. Tidak ada kode sumber perusahaan, data karyawan,
> alamat server, kredensial, atau dokumen internal. Screenshot, kalau nanti
> ditambahkan, wajib memakai data dummy.

---

## Gambaran Umum

PT Arqom Technology Innovation adalah perusahaan produksi dan distribusi mesin
di Bantul, Yogyakarta. Pekerjaan IT-nya bersifat internal: menjaga sistem
kantor tetap jalan dan membangun alat bantu untuk karyawan.

Magang saya bergerak melalui tiga masalah yang saling terhubung, berurutan:

1. **Wi-Fi kantor** yang tidak kuat menampung tim yang membesar.
2. **Aplikasi mobile portal karyawan** pada tahap pengembangan awal.
3. **Fitur Performance Review** di website untuk pengelolaan kinerja karyawan.

Benang merahnya: alat internal hanya membantu kalau infrastruktur di bawahnya
beres, tampilannya mudah dipahami, dan penggunanya percaya pada sistemnya.

---

## 1. Troubleshooting Wi-Fi Kantor

### Masalah

Kantor membengkak menjadi sekitar 60 karyawan dan anak magang, kebanyakan
membawa lebih dari satu perangkat, biasanya laptop dan HP. Alat Wi-Fi yang
dipakai berasal dari paket gamer 500 Mbps kelas rumahan, bukan kelas bisnis.
Alat itu tidak kuat menampung klien sebanyak itu, sehingga jaringan jadi lemot
dan tidak andal untuk kerja harian.

### Peran saya

- Menganalisis gejala dan penyebab yang mungkin: jumlah klien per access
  point, kepadatan perangkat, dan batas alat kelas rumahan di lingkungan
  kantor.
- Mengajukan upgrade alat Wi-Fi ke perangkat yang ukurannya sesuai jumlah
  pengguna dan perangkat sebenarnya.
- Membantu mengonfigurasi alat hasil upgrade untuk pemakaian kantor.

### Pelajaran

Bandwidth tidak sama dengan kapasitas. Paket internet kencang tidak membantu
kalau access point-nya tidak sanggup melayani puluhan klien sekaligus.
Menentukan ukuran infrastruktur dimulai dari menghitung pengguna dan
perangkat nyata, bukan angka di brosur paket.

---

## 2. Pengembangan Aplikasi Mobile Portal Karyawan

### Masalah

Perusahaan mengembangkan versi mobile dari website portal karyawan, supaya
karyawan bisa mengakses layanan internal dari HP. Tahap awalnya dikerjakan
rekan tim; beberapa bagian masih belum sesuai harapan dan perlu dievaluasi
serta diselesaikan.

### Peran saya

- Bergabung setelah tahap awal dan membantu mengerjakan bagian-bagian yang
  dievaluasi masih belum sesuai, sampai tahap itu selesai.
- Menguji alur di perangkat nyata dan pratinjau berbasis browser, membandingkan
  layar dengan versi website, dan melaporkan bug lengkap dengan langkah
  reproduksinya.
- Bekerja di codebase tim bersama dengan code review dan perbaikan bertahap,
  bukan pengembangan solo yang terisolasi.

### Teknologi

Flutter untuk aplikasi mobile, REST API untuk komunikasi dengan backend portal,
Git dan GitHub untuk kolaborasi tim.

### Pelajaran

Porting ke mobile bukan menyalin website. Ukuran layar, sesi login, keadaan
loading, dan pesan error semuanya berperilaku beda, dan pengguna menilai
aplikasi dari detail-detail itu. QA yang rapi, menulis persis bagaimana bug
terjadi, sama berharganya dengan menulis perbaikannya.

---

## 3. Fitur Performance Review di Website

### Masalah

Website portal karyawan membutuhkan fitur Performance Review yang terstruktur,
mengacu platform HR yang sudah mapan, supaya target dan penilaian bisa dikelola
di satu tempat, bukan dokumen yang tersebar. Fitur ini harus ditambahkan tanpa
menghapus atau merusak modul kinerja lama yang sudah dipakai karyawan.

### Peran saya

- Membangun halaman dan menu Performance Review yang bersifat tambahan di
  website portal, modul lama tetap utuh.
- Mengerjakan fitur dalam potongan-potongan yang ditinjau: route, controller,
  view, dan entri menu, masing-masing dicek sebelum lanjut ke potongan
  berikutnya.
- Memverifikasi halaman secara visual dan memastikan menu baru hanya muncul
  untuk peran pengguna yang dituju.

### Teknologi

Halaman web server-rendered dengan framework PHP, HTML, CSS, dan JavaScript,
dikembangkan dalam kenaikan kecil yang ditinjau.

### Pelajaran

Perubahan aditif itu disiplin. Di sistem internal yang hidup, fitur paling aman
adalah yang bisa ditambah, dicek, dan kalau perlu dicabut tanpa mengganggu yang
sudah jalan. Potongan kecil dengan verifikasi mengalahkan penulisan ulang besar.

---

## Keahlian yang Ditunjukkan

- Troubleshooting jaringan dan penalaran kapasitas Wi-Fi kantor
- Pengembangan mobile Flutter dan QA berbasis perangkat
- Pengembangan fitur web di sistem internal yang hidup
- Kolaborasi tim berbasis Git, code review, dan pengiriman bertahap
- Penulisan laporan bug dan dokumentasi magang yang jelas
- Kejujuran cakupan: memisahkan pekerjaan dummy/demo dari sistem produksi

## Catatan Jujur

- Ini kerja tim. Saya kontributor magang, bukan penulis tunggal sistem portal,
  dan studi kasus ini tidak mengklaim sebaliknya.
- Pengembangan dibantu AI, sebagaimana umum di tim modern; tanggung jawab saya
  adalah memahami, menguji, dan memverifikasi yang dirilis.
- Project dummy terpisah, Arqom One Next Generation, dipakai untuk belajar dan
  demo, dan tidak pernah menjadi sistem produksi.

## Langkah Berikutnya

- Menambah screenshot data dummy dan video demo singkat project dummy.
- Menerbitkan rekreasi kecil dari nol untuk satu fitur generik, misalnya daftar
  target, dengan data karangan dan tanpa kode perusahaan.
- Menulis analisis kapasitas Wi-Fi sebagai catatan teknis tersendiri.
