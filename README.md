# Rumah Lam — Versi Offline

Dua halaman **Peta Kata** dan **Indeks Referensi** yang bisa dipakai tanpa internet.

## Cara pakai

1. Download/clone repo ini ke laptop (`Download ZIP` lalu extract, atau `git clone`).
2. Buka `index.html` dengan double-click → **Peta Kata**.
3. Buka `referensi.html` dengan double-click → **Indeks Referensi**.

Tidak perlu internet, tidak perlu Python, tidak perlu server. Kedua file HTML sudah
memuat semua data, CSS, JavaScript, dan font Arab di dalamnya. Satu-satunya tautan
adalah `index.html ↔ referensi.html`, jadi simpan keduanya dalam satu folder.

## Tombol Bahasa

Di toolbar ada tombol **ID / EN / ع** yang bisa dinyalakan atau dimatikan satu per satu:

- **ID** — terjemahan Indonesia di kartu dan panel detail
- **EN** — terjemahan Inggris
- **ع** — teks Arab

Semuanya menyala saat pertama dibuka. Pilihan tersimpan di browser. Kalau browser
melarang penyimpanan untuk `file://`, pakai parameter URL, misalnya
`index.html?lang=ind,eng` (hanya Indonesia + Inggris) atau `?lang=none`.

## Isi

| Berkas | Keterangan |
| --- | --- |
| `index.html` | Peta Kata: 7 dataset, legenda warna/bentuk, pemeriksa JSON |
| `referensi.html` | Indeks referensi: kosakata, kalimat, dan 5 pola diskusi |
| `PETUNJUK.txt` | Ringkasan cara pakai |
| `LISENSI-FONT.txt` | Lisensi SIL Open Font License untuk Noto Naskh Arabic |

## Catatan

- Ini **salinan beku** dari dataset proyek. Bila dataset sumber berubah, jalankan
  `node viewer/build-offline.js` di proyek utama, lalu commit ulang dua file HTML itu.
- Font disematkan sebagai data URI supaya aman dibuka lewat `file://` di Chrome.
- Tatweel (`ـ`) di dalam pill hanya penghubung tampilan; data JSON sumber tidak diubah.
- Teks Arab mengikuti Tanzil Uthmani; pola yang masih diperdebatkan ditandai
  **untuk diskusi**, bukan diputuskan sepihak.
