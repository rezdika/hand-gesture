# Handgesture — Cara Menjalankan

Panduan singkat untuk menjalankan proyek hand gesture yang ada di `main.py`.

Persyaratan:
- Kamera (webcam) terhubung dan dapat diakses oleh aplikasi.
- Python 3.8+ terpasang di sistem.

Langkah (PowerShell):

1. Buat virtual environment dan aktifkan:

```powershell
python -m venv .venv
. .venv\Scripts\Activate.ps1
```

2. Install dependensi:

```powershell
pip install -r requirements.txt
```

3. Jalankan aplikasi:

```powershell
python main.py
```

Catatan:
- Tekan `q` pada jendela video untuk keluar.
- Aplikasi menggunakan `pyautogui` untuk menekan tombol keyboard saat gesture terdeteksi — pastikan aplikasi yang ingin dikontrol aktif/terbuka.
- Jika ada masalah dengan akses kontrol input, jalankan terminal sebagai Administrator.

File terkait:
- [main.py](main.py#L1)
- [requirements.txt](requirements.txt#L1)
