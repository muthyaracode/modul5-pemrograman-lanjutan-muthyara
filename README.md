# Modul 5 - Pemrograman Dasar Lanjutan

Proyek ini berisi contoh dan latihan Python tentang tipe data serta konversi tipe data (*type casting*). File-file di dalamnya dapat dijalankan satu per satu untuk memahami cara kerja setiap konsep.

## Materi

- `TipeData.py` memperkenalkan tipe data dasar: integer, float, string, dan boolean.
- `CastingImplisit.py` menunjukkan konversi tipe yang dilakukan Python secara otomatis.
- `CastingEksplisit.py`, `CastingInt().py`, `CastingPloat().py`, `CastingStr().py`, dan `CastingBool().py` menunjukkan konversi nilai menggunakan fungsi `int()`, `float()`, `str()`, dan `bool()`.
- `CastingInput.py` menunjukkan cara menerima input angka dari pengguna.
- `KonversiList().py`, `KonversiTuple().py`, `KonversiSet().py`, dan `KonversiDict().py` menunjukkan konversi ke list, tuple, set, dan dictionary.
- `ErrorHandeling.py` menunjukkan cara menangani kesalahan saat mengubah teks yang bukan angka menjadi integer.

## Latihan

- `LatihanCasting.py` meminta panjang dan lebar, lalu menghitung luas persegi panjang.
- `LatihanCasting2.py` meminta nama, usia, dan berat badan, lalu menampilkan data tersebut.

## Persiapan

1. Pasang Python 3 di komputer.
2. Buka terminal atau PowerShell pada folder proyek.
3. Pastikan Python dapat digunakan dengan menjalankan:

   ```powershell
   python --version
   ```

   Jika perintah `python` tidak tersedia, coba `py --version`.

## Cara menjalankan

Pilih file yang ingin dicoba, lalu jalankan dengan `python` (atau `py` jika itu perintah yang tersedia di komputer):

```powershell
python "TipeData.py"
python "LatihanCasting.py"
```

Untuk menjalankan file lain, ganti nama file pada perintah tersebut. Beberapa program akan meminta input melalui terminal. Masukkan nilai sesuai permintaan; untuk latihan luas, masukkan angka yang dapat dibaca sebagai desimal, misalnya `3.5`.

## Catatan

- Jalankan setiap file secara terpisah.
- `int()` digunakan untuk bilangan bulat, sedangkan `float()` digunakan untuk bilangan desimal.
- Jika input tidak sesuai dengan tipe yang diminta, Python dapat menampilkan kesalahan. Contoh penanganan kesalahan sederhana tersedia di `ErrorHandeling.py`.
