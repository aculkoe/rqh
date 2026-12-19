# Bahan pihak ketiga

| Bahan | Lokasi | Lisensi |
|---|---|---|
| Tanzil Quran Text (Simple 1.0.2), © 2008-2010 Tanzil.net | `data/quran-simple.txt` | CC BY 3.0. Disalin utuh; dilarang mengubah teks. Blok hak cipta ada di akhir berkas. Sumber: http://tanzil.net |
| Tanzil Quran Text (Uthmani 1.1), © 2007-2024 Tanzil Project | kata-kata Utsmani di `data/tajwid-ref-*.json` | CC BY 3.0 |
| quran-transcript 0.11.0, © 2024 The Holy Quran Technologies team | dipakai `tools/build_ref.py` untuk menghitung bunyi rujukan | MIT |
| HisnLabs tajweed-v2 (`imam.py`, `inference.py`) | aturan dan cara menjalankan model, diterjemahkan ke `js/tajwid.js` | Apache License 2.0 (https://huggingface.co/HisnLabs/tajweed-v2). Berkas model tidak disertakan. |
| onnxruntime-web 1.22.0, © Microsoft | `vendor/` | MIT (`vendor/LICENSE-onnxruntime-web.txt`) |
| Scheherazade New (SIL), Plus Jakarta Sans | dimuat dari Google Fonts | SIL Open Font License |

Pemberitahuan untuk `js/tajwid.js`: berkas ini memuat terjemahan JavaScript dari kode HisnLabs tajweed-v2 yang dilisensikan di bawah Apache License, Version 2.0. Perubahan: diterjemahkan dari Python ke JavaScript, pesan diterjemahkan ke bahasa Indonesia, penilaian per ayat tanpa pencarian waqaf di tengah ayat, tanpa penilaian sifat.
