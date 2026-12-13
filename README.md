# UAS Keamanan dan Integritas Data — Kelompok 11

Sistem pengiriman dan verifikasi dokumen aman menggunakan **SHA-256**, **AES-GCM**, dan **Ed25519** (dengan alur paket *encrypt-then-sign*), serta pengujian skenario serangan dan pencatatan versi dokumen sederhana berbasis rantai blok.

## Isi Repositori
- `UAS_KID_Notebook_ID.ipynb` — *Notebook* utama implementasi Tugas A–E, skenario serangan 1–5, dan *challenge*.
- `KID_blockchain.py` — Skrip pendukung simulasi rantai blok versi dokumen (jika digunakan terpisah).
- `kunci_publik_Kelompok_11.pem` — Kunci publik Ed25519 kelompok untuk verifikasi tanda tangan dan paket.
- `.gitignore` — Aturan agar kunci privat dan berkas hasil uji lokal tidak ikut terunggah.

## Kebutuhan & Cara Menjalankan
- **Python 3.10+** dan pustaka `cryptography` (serta `hashlib`, `os`, `base64`, `json`, `pathlib` bawaan Python).
- Buka `UAS_KID_Notebook_ID.ipynb` di **Visual Studio Code** (atau Jupyter), lalu jalankan sel secara berurutan dari awal hingga akhir.

## Ringkasan Pengujian
- **Tugas A–C:** *Hash* SHA-256, enkripsi/dekripsi AES-GCM (`.enc`), pembangkitan kunci Ed25519, dan tanda tangan digital (`.sig`).
- **Tugas D:** Verifikasi tanda tangan sah (`valid = True`) dan pengujian skenario serangan 1–5 (membaca *ciphertext*, mengubah 1 *byte* *ciphertext*/dokumen bertanda tangan, pemalsuan identitas, serta ubah dokumen + hitung ulang *hash*).
- **Tugas E:** Pengemasan (`kirim_paket`) dan pembukaan (`buka_paket`) berbasis *encrypt-then-sign*, menguji paket utuh vs paket yang diubah 1 *byte*.
