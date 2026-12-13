# ADHD Buddy

Aplikasi web pendamping untuk skrining mandiri dan pengelolaan harian ADHD pada orang dewasa. Berbahasa Indonesia.

- Satu file: `index.html` (HTML + CSS + JavaScript murni).
- Tanpa server, tanpa instalasi, tanpa internet, tanpa analitik atau pelacakan.
- Data tersimpan di browser Anda (localStorage).

> **Penting:** ADHD Buddy adalah alat edukasi dan swabantu. Ini **bukan diagnosis** dan **bukan pengganti** terapi atau penanganan profesional. Jika Anda merasa sangat tertekan atau ingin menyakiti diri sendiri, segera hubungi tenaga kesehatan jiwa atau layanan darurat setempat.

## Cara menjalankan

1. Pastikan file `index.html` ada di komputer Anda.
2. Klik dua kali file tersebut, atau klik kanan lalu **Open with** Chrome, Edge, atau Firefox.
3. Selesai. Aplikasi langsung berjalan.

Tips: tambahkan halaman ke bookmark agar mudah dibuka lagi. Selalu buka dengan **browser dan profil yang sama**, karena data tersimpan per browser.

## Panduan menu

Navigasi ada di sidebar kiri. Di ponsel atau layar kecil, buka lewat tombol menu (☰) di kiri atas.

### 1. Dashboard
Sapaan, tanggal, pesan penyemangat, dan ringkasan hari ini (tugas, sesi fokus, mood, kebiasaan) beserta grafik 7 hari. Gunakan **Aksi cepat** untuk langsung ke asesmen, sesi fokus, latihan terapi, tambah tugas, atau catat emosi. Isi nama panggilan di kartu yang muncul agar sapaan terasa personal.

### 2. Asesmen ADHD
Skrining ASRS v1.1 dengan 18 pertanyaan, satu pertanyaan per layar.
- Pilih jawaban, lalu **Lanjut**. Anda bisa kembali dengan **Sebelumnya** dan mengubah jawaban kapan saja.
- Jawaban tersimpan otomatis. Jika keluar di tengah jalan, pilih **Lanjutkan** saat kembali.
- Hasil memakai aturan skor **Bagian A** ASRS: butir 1–3 dihitung bila jawaban "Kadang-kadang" atau lebih, butir 4–6 bila "Sering" atau lebih. Indikasi skrining meningkat bila **4 dari 6 butir atau lebih** terpenuhi.
- Ringkasan 18 butir hanyalah gambaran informal. Bagian B tidak punya ambang klinis resmi.
- Riwayat hasil bisa dilihat ulang atau dihapus.

Teks pertanyaan adalah parafrase bahasa Indonesia, bukan terjemahan resmi tervalidasi.

### 3. Profil ADHD Saya
Geser 8 penggeser (inatensi, hiperaktivitas, impulsivitas, fungsi eksekutif, regulasi emosi, buta waktu, memori kerja, memulai tugas). Radar, area yang lebih mudah, area yang menantang, dan strategi coping muncul otomatis. Ini observasi laporan diri, bukan pengukuran klinis.

### 4. Pusat Terapi
Lima latihan interaktif: Reframing Pikiran (CBT), Regulasi Emosi, Terapi Memulai Tugas (timer 2 menit), Welas Asih Diri, dan Manajemen Kecemasan (napas kotak, grounding, jurnal kekhawatiran).
- Pilih latihan, isi, lalu **Simpan latihan**.
- Isian tersimpan otomatis sebagai draf, jadi aman jika Anda berpindah halaman.
- Entri tersimpan muncul di **Jurnal terapi** dan bisa dihapus.

### 5. Produktivitas
Lima tab:
- **Brain Dump:** tulis apa saja lalu tekan Enter. Ubah jadi tugas dengan **Jadikan tugas**.
- **Tugas:** judul, prioritas, estimasi, kategori, tenggat, status. Pecah tugas besar jadi langkah kecil (subtugas).
- **Timer Fokus:** Pomodoro 25/5/15 menit atau kustom. Durasi bisa diubah. Timer tetap berjalan saat Anda pindah menu, dan sesi yang selesai tercatat otomatis.
- **Gangguan:** catat gangguan singkat lalu lihat pola yang berulang.
- **Rencana Harian:** maksimal 3 prioritas, tugas hari ini, yang selesai, yang belum selesai (bisa dipindah ke besok), dan refleksi.

### 6. Pelacak Mood
Check-in harian: mood, energi, kecemasan, fokus, kualitas tidur (skala 1–5), dan catatan. Setelah beberapa hari, grafik tren dan pola hubungan antar catatan muncul (minimal 5 hari). Pola ini bukan sebab-akibat dan bukan kesimpulan medis.

### 7. Pelacak Kebiasaan
Tambah kebiasaan sendiri atau pilih saran. Klik kotak pada hari yang sesuai untuk menandai selesai. Anda akan melihat progres pekan ini dan streak. Hari yang terlewat tidak menghapus kemajuan.

### 8. Progres & Wawasan
Laporan 7 hari: tugas selesai, sesi fokus, tren mood, kebiasaan, latihan terapi, dan gangguan tersering, plus wawasan sederhana berbasis aturan dari data Anda. Wawasan ini bukan analisis klinis.

### 9. Pengaturan
- Ubah nama panggilan.
- **Ekspor JSON:** mengunduh cadangan semua data.
- **Impor JSON:** memulihkan dari cadangan (menggantikan semua data saat ini, dengan konfirmasi).
- **Hapus semua data:** menghapus semuanya dari browser ini (dengan konfirmasi).

## Data dan privasi

- Semua data hanya ada di browser Anda. Tidak ada yang dikirim ke mana pun.
- localStorage **tidak terenkripsi** dan bukan penyimpanan rekam medis yang aman. Siapa pun yang memakai browser atau perangkat yang sama dapat membacanya.
- Menghapus data browser, memakai mode penyamaran (incognito), atau berganti browser dapat menghilangkan data. **Ekspor cadangan secara berkala.**
- Untuk memindahkan data ke perangkat lain: Ekspor JSON di perangkat lama, lalu Impor JSON di perangkat baru.

## Kustomisasi (untuk pengembang)

Semua ada di `index.html` dan berkomentar:
- **Warna dan font:** variabel CSS di `:root` bagian atas file.
- **Pesan penyemangat:** array `MOTIV`.
- **Pertanyaan ASRS dan aturan skor:** `ASRS`, `A_THRESH`, `A_CUT`.
- **Domain profil dan saran coping:** array `DOMAINS`.
- **Daftar emosi, kategori tugas, kategori gangguan, saran kebiasaan:** `EMOTIONS`, `CATS`, `DCATS`, `HABIT_SUGGEST`.
- **Aturan wawasan:** fungsi `insights()`.

## Pemecahan masalah

| Masalah | Penyebab dan solusi |
|---|---|
| Data hilang setelah menutup browser | Anda mungkin memakai mode penyamaran, atau browser diatur menghapus data saat keluar. Gunakan jendela biasa dan ekspor cadangan. |
| Muncul pesan "Penyimpanan penuh/tidak tersedia" | localStorage diblokir atau penuh. Izinkan penyimpanan situs, atau ekspor data lalu hapus data yang tidak perlu. |
| Impor gagal | Pastikan file adalah cadangan JSON dari ADHD Buddy dan ukurannya di bawah 5 MB. |
| Tidak ada bunyi saat timer selesai | Browser dapat memblokir audio sampai Anda berinteraksi dengan halaman. Notifikasi tetap muncul di layar. |
