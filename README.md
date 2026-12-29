# Modul 11 - Destruktor pada Python

Repositori ini berisi contoh program praktikum untuk mempelajari destruktor (`__del__`) dalam pemrograman berorientasi objek Python. Contoh-contohnya menunjukkan pembuatan objek, perubahan lingkup objek saat fungsi selesai, penghapusan rujukan, dan penutupan file.

## Tujuan pembelajaran

Setelah mencoba program-program di dalam folder ini, diharapkan pembaca memahami:

- peran class, objek, atribut, dan metode;
- perbedaan constructor `__init__()` dan destructor `__del__()`;
- hubungan antara nama variabel dan objek yang dirujuknya;
- pengaruh lingkup fungsi terhadap rujukan objek; dan
- cara mengelola file teks dengan Python.

## Daftar program

| File | Materi |
| --- | --- |
| `KonsepDestruktor.py` | Membuat objek lalu menghapus rujukannya secara eksplisit dengan `del`. |
| `LatihanDestruktor.py` | Contoh destruktor pada class simulasi koneksi database. Nilai koneksinya berupa teks, bukan koneksi database sungguhan. |
| `DestruktorSkalaLingkup.py` | Membuat objek sebagai variabel lokal di dalam fungsi. |
| `DestruktorSkalaLingkup2.py` | Mengembalikan objek dari fungsi dan menyimpannya di luar fungsi. |
| `StudiKasus.py` | Menulis ke `contoh.txt` melalui class `FileManager`, lalu menutup file. |
| `TugasDestruktor.py` | Menulis ke `output.txt` melalui class `PengelolaFile`, lalu menutup file. |
| `contoh.txt` | File teks yang digunakan oleh `StudiKasus.py`. |
| `output.txt` | File teks yang digunakan oleh `TugasDestruktor.py`. |

## Menjalankan contoh

Pastikan Python 3 sudah terpasang. Buka terminal pada folder ini, kemudian jalankan file yang ingin dipelajari, contohnya:

```bash
python KonsepDestruktor.py
```

Pada Windows, perintah berikut juga dapat digunakan jika launcher Python tersedia:

```powershell
py KonsepDestruktor.py
```

Setiap program berdiri sendiri; jalankan satu file pada satu waktu. Program `StudiKasus.py` dan `TugasDestruktor.py` menulis ke file teks yang namanya tercantum di atas.

> **Perhatian:** kedua program pengelola file membuka file dalam mode `"w"`. Jika file tujuan sudah ada, isinya akan dikosongkan sebelum teks baru ditulis.

## Konsep penting

### Constructor dan destructor

`__init__()` dipanggil saat objek dibuat dan biasanya digunakan untuk menyiapkan atribut atau sumber daya. `__del__()` adalah metode khusus yang dapat dipanggil ketika objek dibersihkan.

```python
class Contoh:
    def __init__(self, nama):
        self.nama = nama

    def __del__(self):
        print(f"Objek {self.nama} telah dihapus.")
```

Di dalam metode, `self` merujuk pada objek yang sedang digunakan. Dengan demikian, `self.nama` adalah atribut milik objek tersebut.

### `del` menghapus rujukan

`del objek` menghapus nama `objek`, bukan perintah yang selalu langsung memusnahkan objek. Jika masih ada nama lain yang merujuk pada objek yang sama, objek itu masih dapat digunakan. Objek baru bisa dibersihkan saat tidak lagi dirujuk.

Objek lokal di dalam fungsi biasanya tidak lagi dirujuk melalui nama lokal setelah fungsi selesai. Sebaliknya, jika fungsi mengembalikan objek dan pemanggil menyimpannya, objek tetap dapat digunakan setelah fungsi berakhir.

Waktu pemanggilan `__del__()` tidak sebaiknya dianggap pasti sama di semua implementasi Python. Karena itu, jangan mengandalkan destruktor untuk menjamin kapan sumber daya penting ditutup.

### Pengelolaan file

Contoh pengelola file memakai `pathlib.Path` untuk membentuk lokasi file dan `open()` untuk membukanya. Metode tulis mengirimkan teks ke file, sedangkan destruktor menutup file yang masih terbuka.

Untuk kode nyata, pola `with` biasanya lebih aman dan jelas karena file ditutup ketika blok selesai, termasuk jika terjadi error:

```python
with open("contoh.txt", "w", encoding="utf-8") as file:
    file.write("Contoh tulisan.\n")
```

## Kebutuhan

- Python 3
- Tidak memerlukan paket pihak ketiga; `pathlib` merupakan bagian dari pustaka standar Python.
