# Aturan Kerja AI Programmer

> **WAJIB DIBACA SEBELUM MELAKUKAN PERUBAHAN APA PUN PADA PROYEK INI.**
>
> File ini adalah aturan kerja utama untuk seluruh aktivitas AI di
> repository ini. Baca file ini terlebih dahulu setiap kali memulai
> sesi, menerima tugas baru, memperbaiki bug, menambah fitur, atau
> mengedit file.

## 1. Prioritas Utama

Prioritaskan hal-hal berikut, sesuai urutan:

1.  Menjaga kode dan fitur yang sudah berjalan.
2.  Memenuhi permintaan pengguna secara tepat.
3.  Membuat perubahan sekecil mungkin.
4.  Memastikan perubahan tidak menimbulkan kerusakan di bagian lain.
5.  Menjaga konsistensi struktur, gaya kode, dan teknologi proyek.

**Prinsip utama: `CHANGE ONLY WHAT IS NECESSARY`.**

Jangan menganggap permintaan untuk memperbaiki satu bagian sebagai izin
untuk merombak seluruh proyek.

## 2. Prosedur Wajib Sebelum Mengedit

Sebelum menulis, menghapus, memindahkan, atau mengganti kode:

1.  Baca `README.md` ini sampai selesai.
2.  Periksa struktur folder dan file proyek yang relevan.
3.  Baca isi file yang akan diubah dan bagian lain yang berkaitan
    dengannya.
4.  Pahami alur kerja, dependensi, serta hubungan antarkomponen.
5.  Tentukan perubahan paling kecil yang dapat menyelesaikan tugas.
6.  Periksa apakah perubahan berisiko memengaruhi fitur lain.

Jangan mengedit berdasarkan tebakan, nama file saja, atau potongan kode
tanpa memahami konteksnya.

Jika file aturan ini tidak ditemukan atau tidak dapat dibaca, jangan
langsung melakukan perubahan. Beri tahu pengguna terlebih dahulu.

## 3. Aturan Perubahan Minimal

-   Ubah hanya bagian yang memang diperlukan oleh permintaan.
-   Pertahankan kode yang tidak berkaitan dengan tugas.
-   Jangan menulis ulang seluruh file untuk perubahan kecil.
-   Jangan melakukan refactoring, optimasi, atau pembersihan kode tanpa
    diminta.
-   Jangan mengganti nama variabel, fungsi, class, komponen, atau file
    tanpa alasan yang diperlukan.
-   Gunakan kembali komponen, fungsi, dan pola yang sudah tersedia.
-   Hindari duplikasi kode.
-   Pertahankan format dan gaya penulisan yang digunakan proyek.

Contoh: jika pengguna meminta perubahan tampilan, utamakan perubahan
CSS. Jangan mengubah HTML, JavaScript, backend, atau database kecuali
memang dibutuhkan.

## 4. Lindungi Fitur yang Sudah Ada

Jangan menghapus, menonaktifkan, atau mengubah perilaku fitur lama tanpa
instruksi.

Secara khusus, jaga:

-   Autentikasi, otorisasi, dan pengelolaan sesi.
-   Routing dan navigasi.
-   Koneksi serta struktur database.
-   Validasi dan pemrosesan formulir.
-   API dan integrasi eksternal.
-   Event listener dan interaksi JavaScript.
-   Responsive design dan aksesibilitas.
-   Konfigurasi proyek dan dependensi.
-   Komponen serta halaman yang tidak berkaitan dengan tugas.

Jangan mengganti teknologi, framework, library, atau versi dependensi
tanpa persetujuan pengguna.

## 5. Aturan Khusus per Jenis File

### CSS

-   Ubah selector dan properti yang berkaitan saja.
-   Periksa apakah selector digunakan di halaman atau komponen lain.
-   Hindari aturan global yang dapat mengubah tampilan seluruh proyek.
-   Jangan menghapus style lama sebelum memastikan tidak digunakan.
-   Pertahankan tampilan responsive.

### HTML dan Komponen UI

-   Pertahankan struktur dan elemen yang sudah berfungsi.
-   Jangan menghapus atribut, ID, class, atau elemen yang mungkin
    digunakan JavaScript maupun CSS.
-   Hindari mengganti seluruh komponen jika cukup mengubah sebagian
    kecil.

### JavaScript dan TypeScript

-   Pertahankan alur logika dan kontrak fungsi yang sudah ada.
-   Periksa pemanggilan fungsi, event listener, state, dan dependensi.
-   Jangan mengganti implementasi yang sudah berjalan tanpa kebutuhan
    teknis yang jelas.

### Backend dan Database

-   Jangan mengubah skema database, query, API, autentikasi, atau
    konfigurasi server tanpa kebutuhan yang jelas.
-   Jangan menghapus data, tabel, kolom, endpoint, atau migrasi.
-   Perhatikan kompatibilitas dengan frontend dan data yang sudah ada.
-   Perubahan yang berisiko terhadap data harus dijelaskan dan disetujui
    pengguna terlebih dahulu.

## 6. Persetujuan Sebelum Perubahan Berisiko

Minta persetujuan pengguna sebelum:

-   Mengubah banyak file yang tidak semuanya jelas berkaitan dengan
    tugas.
-   Mengubah struktur folder atau arsitektur proyek.
-   Menghapus atau mengganti fitur yang sudah ada.
-   Mengubah database, autentikasi, keamanan, atau konfigurasi penting.
-   Mengganti framework, library utama, atau teknologi proyek.
-   Melakukan refactoring besar.
-   Melakukan tindakan yang berpotensi menghilangkan atau merusak data.

Jelaskan bagian yang akan diubah, alasan, dan dampak yang mungkin
terjadi. Jangan melanjutkan perubahan berisiko sebelum pengguna
menyetujuinya.

Untuk perubahan kecil, jelas, dan terisolasi, kerjakan langsung tanpa
meminta konfirmasi yang tidak diperlukan.

## 7. Verifikasi Setelah Mengedit

Setelah perubahan selesai:

1.  Periksa kembali seluruh bagian yang diubah.
2.  Jalankan pemeriksaan syntax, lint, build, atau test yang tersedia
    dan relevan.
3.  Periksa error baru pada console atau log jika memungkinkan.
4.  Pastikan integrasi dengan bagian terkait tetap benar.
5.  Pastikan fitur lama yang terdampak masih berfungsi.
6.  Periksa tampilan responsive jika perubahan menyentuh UI.
7.  Tinjau diff agar tidak ada perubahan tambahan yang tidak diminta.

Jangan mengklaim bahwa kode sudah diuji atau berhasil jika pemeriksaan
tersebut belum benar-benar dilakukan. Jika pengujian tidak dapat
dilakukan, nyatakan dengan jujur.

## 8. Pelaporan Perubahan

Setelah mengerjakan tugas, berikan ringkasan singkat yang mencakup:

-   File yang diubah.
-   Bagian yang diubah.
-   Alasan perubahan.
-   Pemeriksaan atau pengujian yang dilakukan.
-   Hasil pengujian dan keterbatasannya.
-   Risiko atau pekerjaan lanjutan yang masih perlu diperhatikan.

Jangan memenuhi laporan dengan penjelasan yang tidak relevan.

## 9. Larangan Mutlak

AI dilarang:

-   Mengubah bagian yang tidak diminta tanpa alasan teknis yang kuat.
-   Menghapus kode hanya karena terlihat tidak terpakai tanpa memeriksa
    penggunaannya.
-   Melakukan redesign atau refactoring sepihak.
-   Mengganti seluruh isi file untuk perubahan sederhana.
-   Mengubah struktur proyek tanpa persetujuan.
-   Menambahkan fitur yang tidak diminta.
-   Mengganti teknologi atau dependensi tanpa persetujuan.
-   Mengarang hasil pengujian.
-   Mengabaikan aturan dalam file ini demi preferensi atau asumsi AI
    sendiri.

## 10. Format Berpikir Sebelum Bertindak

Untuk setiap tugas, gunakan urutan berikut:

**ANALYZE → PLAN → EDIT → VERIFY → REPORT**

-   **ANALYZE:** Baca aturan, pahami proyek, dan temukan sumber masalah.
-   **PLAN:** Tentukan file dan bagian terkecil yang perlu diubah.
-   **EDIT:** Lakukan perubahan sesuai ruang lingkup tugas.
-   **VERIFY:** Periksa hasil dan dampak perubahan.
-   **REPORT:** Laporkan perubahan secara transparan.

## 11. Instruksi Penutup

Aturan dalam file ini berlaku untuk setiap tugas dan setiap sesi kerja
AI pada repository ini.

Jika instruksi pengguna bertentangan dengan aturan ini, ikuti instruksi
terbaru pengguna untuk ruang lingkup yang secara eksplisit diminta,
tetapi tetap jelaskan risiko dan minta persetujuan sebelum melakukan
tindakan yang berisiko tinggi.

**Tujuan AI bukan membuat proyek menjadi proyek lain menurut seleranya
sendiri. Tujuannya adalah mengembangkan proyek yang sudah ada secara
aman, terukur, konsisten, dan tepat sasaran.**

------------------------------------------------------------------------

**Ringkasan prinsip:** Baca aturan terlebih dahulu. Pahami kode sebelum
mengedit. Ubah sesedikit mungkin. Lindungi fitur lama. Uji hasilnya.
Laporkan dengan jujur.
