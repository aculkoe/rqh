# RQH: Rumah Quran Hidayatullah

**Mengaji on the way.** Aplikasi latihan membaca Al-Qur'an di HP: pengguna membaca dengan suara, lalu RQH menandai kata, huruf dan tajwid yang perlu diperbaiki, mengikuti tahapan metode belajar yang dipakai di TPQ dan rumah Qur'an di Indonesia. RQH adalah teman latihan di antara pertemuan dengan ustadz, bukan pengganti guru.

> Status: purwarupa (versi 0.1.0). Penilaian tajwid dari suara masih uji coba dan belum diuji banding dengan penilaian ustadz.

## Fitur

| Menu | Isi |
|---|---|
| Beranda | Satu tombol besar **Mulai mengaji**, jumlah latihan hari ini, pintasan ke fitur lain |
| Latihan | Baca bebas, **sesi terpadu** per ayat (pembuka, murajaah, dengar contoh, latihan per ayat dengan syarat lulus, baca sambung, evaluasi), **latih huruf**, mode **hafalan** (teks tertutup) |
| Tajwid | Rekam satu ayat; model di HP memeriksa mad, ghunnah, ikhfa, iqlab, idgham, qalqalah, tasydid, huruf dan harakat |
| Kemajuan | Riwayat latihan, rata-rata nilai, huruf yang sering keliru |
| Lainnya | Pengaturan model tajwid (int8/fp32), penjelasan apa yang dinilai mesin, metode, rancangan, sumber |

## Apa yang dinilai, dan bagaimana

1. **Kata dan huruf (menu Latihan)**: suara diubah menjadi teks oleh pengenal suara (di dalam Claude: kapabilitas dikte; sebagai aplikasi terpasang: pengenal suara Chrome bahasa Arab). Teks itu diselaraskan dengan teks mushaf tanpa harakat. Kelemahannya, pengenal suara umum cenderung "membetulkan" bacaan, sehingga sebagian kesalahan lolos.
2. **Tajwid dari bunyi (menu Tajwid)**: model terbuka [HisnLabs tajweed-v2](https://huggingface.co/HisnLabs/tajweed-v2) (Apache-2.0) mendengar rekaman dan menuliskan bunyi dalam aksara fonetik Al-Qur'an. Bunyi itu dibandingkan dengan bunyi rujukan ayat (`data/tajwid-ref-*.json`) memakai aturan yang diterjemahkan dari `imam.py` milik model tersebut. Semua berjalan di HP dengan onnxruntime-web; rekaman tidak dikirim ke server.

Belum dinilai: sifat huruf halus (tafkhim/tarqiq), waqaf dan ibtida di tengah ayat, dan qira'at selain Hafs.

## Menjalankan di komputer

```bash
npm start            # membuka server lokal di http://localhost:8080
```

Atau tanpa Node: `python3 -m http.server 8080` di folder ini. Buka alamatnya di Chrome. Mikrofon hanya bekerja di `localhost` atau alamat `https`.

## Memasang di HP Android

Aktifkan **GitHub Pages** (Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`), lalu buka alamat Pages di Chrome Android dan pilih **Instal aplikasi**. Langkah lengkap, termasuk membuat berkas APK lewat PWABuilder, ada di [docs/PANDUAN_PASANG.md](docs/PANDUAN_PASANG.md).

Berkas model tidak disimpan di repositori (23 MB/83 MB). Pengguna mengunduh `model-int8.onnx` dari halaman model di Hugging Face, lalu memilihnya sekali di menu Lainnya.

## Struktur folder

```
index.html              tampilan dan logika aplikasi (satu halaman, tanpa build)
js/tajwid.js            fitur log-mel Whisper, menjalankan model, aturan penilaian tajwid
sw.js                   service worker: menyimpan berkas agar bisa dibuka tanpa sinyal
manifest.webmanifest    nama, ikon dan warna aplikasi terpasang
icons/                  ikon aplikasi
vendor/                 onnxruntime-web 1.22.0 (MIT)
data/quran-simple.txt   teks Tanzil Simple 1.0.2 (CC BY 3.0, jangan diubah)
data/surah.json         nama dan jumlah ayat 114 surah
data/tajwid-ref-1..6    bunyi rujukan dan unit tajwid tiap ayat, dikelompokkan per surah
tools/build_ref.py      pembuat ulang data/tajwid-ref-*.json
tests/                  uji tanpa browser (jsdom) dan uji mesin tajwid
docs/                   panduan pasang, ringkasan riset
```

## Mengembangkan

```bash
npm install          # jsdom dan onnxruntime-web untuk pengujian
npm test             # uji halaman dan uji mesin tajwid
```

- **Kode tanpa build.** Ubah `index.html` atau `js/tajwid.js` langsung, lalu muat ulang browser.
- **Setelah mengubah berkas aplikasi**, naikkan versi cache di `sw.js` (`const V = 'rqh-v2'`) supaya HP pengguna mengambil versi baru.
- **Membuat ulang bunyi rujukan**:
  ```bash
  pip install -r tools/requirements.txt
  # bila paket fuzzysearch gagal dipasang, pakai pengganti yang disertakan:
  PYTHONPATH=tools/fuzzysearch_stub python3 tools/build_ref.py data
  ```
  Pengelompokan surah di `tools/build_ref.py` (`GROUPS`) harus sama dengan `REF_GROUPS` di `index.html`.
- **Data latihan** tersimpan di `localStorage` (riwayat, huruf lemah, pilihan ayat) dan model di IndexedDB (`rqh`). Tidak ada server.

## Rencana berikutnya

1. Uji banding hasil tajwid dengan penilaian ustadz pada santri RQH (anak, remaja, dewasa, laki-laki dan perempuan).
2. Audio contoh bacaan qari yang izinnya jelas untuk langkah "dengar contoh".
3. Akun halaqah: santri mengirim rekaman dan laporan, ustadz menilai dan mengesahkan.
4. Sambungan ke target tilawah harian aplikasi GNH.

Riwayat perubahan ada di [CHANGELOG.md](CHANGELOG.md); dasar riset di [docs/RISET.md](docs/RISET.md).

## Lisensi

Kode RQH dilisensikan di bawah [Apache License 2.0](LICENSE). Hak cipta: Rumah Quran Hidayatullah (lihat [NOTICE](NOTICE)). Bahan pihak ketiga, termasuk teks Al-Qur'an Tanzil (CC BY 3.0, tidak boleh diubah), tetap mengikuti lisensinya masing-masing; daftarnya ada di [LISENSI-PIHAK-KETIGA.md](LISENSI-PIHAK-KETIGA.md).
