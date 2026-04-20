# Sistem Pakar Diagnosa Penyakit THT

Program berbasis Python (console) yang menggunakan pendekatan **sistem pakar** untuk mendiagnosa kemungkinan penyakit THT (Telinga, Hidung, Tenggorokan) berdasarkan gejala yang diinputkan pengguna.

---

## Fitur

- Mendeteksi 23 jenis penyakit THT
- Berbasis mesin inferensi menggunakan struktur data Dictionary dan Set
- Menampilkan saran penanganan untuk setiap penyakit yang terdeteksi
- Memiliki validasi input agar pengguna hanya bisa menjawab `y` atau `t`

---

## Struktur Program

### 1. Knowledge Base — `database_penyakit`
```python
database_penyakit = {
    "Tonsilitis": {"G37", "G12", "G5", "G27", "G6", "G21"},
    "Sinusitis Maksilaris": {"G37", "G12", "G27", "G17", "G33", "G36", "G29"},
    ...
}
```

Menyimpan basis pengetahuan sistem pakar dalam bentuk dictionary. Setiap key adalah nama penyakit, dan value-nya adalah `set` berisi kode-kode gejala yang wajib semuanya ada agar penyakit tersebut dapat terdeteksi. Penggunaan `set` memungkinkan pengecekan subset yang efisien saat proses inferensi berlangsung.

---

### 2. Basis Saran — `saran_penyakit`
```python
saran_penyakit = {
    "Tonsilitis": "Konsultasikan ke dokter THT. Dokter biasanya meresepkan antibiotik...",
    "Abses Peritonsiler": "Segera ke UGD atau dokter THT — kondisi ini darurat medis...",
    ...
}
```

Menyimpan saran penanganan untuk setiap jenis penyakit. Key-nya selaras dengan `database_penyakit` sehingga saran bisa dipanggil langsung setelah penyakit berhasil diidentifikasi. Setiap saran dibuat untuk memberikan arahan pertama yang sesuai dengan penyakit.

---

### 3. Daftar Pertanyaan Gejala — `semua_gejala`
```python
semua_gejala = [
    ("G1", "Apakah Anda mengalami nafas yang abnormal (sesak/berbunyi)?"),
    ("G2", "Apakah suara Anda terdengar serak?"),
    ...
]
```

Berisi 37 pertanyaan gejala `(kode_gejala, teks_pertanyaan)`. Kode gejala menjadi penghubung antara jawaban pengguna dengan aturan penyakit yang ada pada database_penyakit. Dengan struktur ini, program dapat melakukan iterasi terhadap seluruh pertanyaan gejala.

---

### 4. Fungsi Input Gejala — `tanya_gejala()`
```python
def tanya_gejala(kode, pertanyaan):
    while(True):
        jawaban = input(f"{pertanyaan} (y/t): ").strip().lower()
        if jawaban == "y" or jawaban == "t":
            if jawaban == "y":
                gejala_pasien.append(kode)
                break
            break
        else:
            print("[!] Masukkan hanya 'y' untuk ya atau 't' untuk tidak.")
```

Menampilkan pertanyaan satu per satu kepada pengguna dan memvalidasi inputnya dalam sebuah loop. Jika pengguna memasukkan karakter selain `y` atau `t`, program akan menampilkan pesan kesalahan dan meminta input ulang. Jika jawaban adalah `y`, kode gejala tersebut ditambahkan ke list `gejala_pasien` yang nantinya menjadi input untuk proses diagnosa.

---

### 5. Mesin Inferensi — `diagnosa_penyakit()`
```python
def diagnosa_penyakit(gejala):
    hasil = []
    for penyakit, gejala_syarat in database_penyakit.items():
        if gejala_syarat.issubset(gejala):
            hasil.append(penyakit)
    return hasil
```

Ini adalah inti dari program. Fungsi diagnosa_penyakit() bekerja dengan membandingkan gejala yang dimasukkan oleh pengguna dengan setiap aturan penyakit yang terdapat di database_penyakit. Program akan memeriksa satu per satu penyakit beserta daftar gejala yang menjadi syaratnya. Metode .issubset() digunakan untuk mengecek apakah semua gejala suatu penyakit terdapat di dalam daftar gejala yang dialami pengguna. Jika semua syarat tersebut terpenuhi, maka penyakit tersebut dianggap cocok dan dimasukkan ke dalam daftar hasil diagnosa.
Karena program memeriksa semua penyakit yang ada di basis pengetahuan, sistem ini juga memungkinkan lebih dari satu penyakit terdeteksi apabila gejala yang dimasukkan pengguna memenuhi beberapa aturan sekaligus. Hasil akhir dari fungsi ini adalah list penyakit yang kemungkinan sesuai dengan gejala yang diberikan pengguna, yang kemudian akan ditampilkan pada bagian hasil diagnosa.

---

### 6. Fungsi Output — `tampilkan_hasil()`
```python
def tampilkan_hasil(gejala):
    hasil = diagnosa_penyakit(gejala)
    if not gejala:
        print("anda tidak memasukkan gejala apapun.")
        return
    if hasil:
        # tampilkan nama penyakit dan sarannya
    else:
        print("Tidak terdeteksi penyakit spesifik dari gejala Anda.")
```

Menampilkan hasil diagnosa ke layar. Fungsi ini memeriksa dahulu apakah pengguna benar-benar memasukkan gejala. Jika ada penyakit yang terdeteksi, program mencetak nama penyakit beserta sarannya. Jika tidak ada yang cocok, program menampilkan pesan bahwa tidak ada penyakit yang diidentifikasi.

---

### 7. Fungsi Utama — `main()`
```python
def main():
    print("\tSISTEM PAKAR DIAGNOSA PENYAKIT THT")
    print("\tJawab setiap pertanyaan dengan y (ya) atau t (tidak).\n")

    for kode, pertanyaan in semua_gejala:
        tanya_gejala(kode, pertanyaan)

    tampilkan_hasil(gejala_pasien)
```

Menampilkan judul, lalu mengiterasi seluruh daftar gejala dan memanggil fungsi `tanya_gejala()` untuk setiap itemnya. Setelah semua pertanyaan dijawab, fungsi `tampilkan_hasil()` dipanggil untuk memproses dan menampilkan hasil diagnosa.

---

## Cara Menjalankan
```bash
python sistem_pakar_tht.py
```

Jawab setiap pertanyaan dengan `y` (ya) atau `t` (tidak).

---

## Contoh Output

```
        SISTEM PAKAR DIAGNOSA PENYAKIT THT
        Jawab setiap pertanyaan dengan y (ya) atau t (tidak).

Apakah Anda mengalami nafas yang abnormal (sesak/berbunyi)? (y/t): t
Apakah suara Anda terdengar serak? (y/t): t
...
Apakah Anda mengalami demam? (y/t): y

HASIL DIAGNOSA

Penyakit terdeteksi: 1 kemungkinan penyakit

1. Laringitis
Saran: Istirahatkan suara sebanyak mungkin dan hindari berbisik.
       Minum air hangat, gunakan humidifier, dan hindari asap rokok.
```

---

## Penyakit yang Dapat Dideteksi

| No | Penyakit | Jumlah Gejala yang Diperlukan |
|----|----------|-------------------------------|
| 1 | Tonsilitis | 6 gejala |
| 2 | Sinusitis Maksilaris | 7 gejala |
| 3 | Sinusitis Frontalis | 8 gejala |
| 4 | Sinusitis Edmoidalis | 10 gejala |
| 5 | Sinusitis Sfenoidalis | 8 gejala |
| 6 | Abses Peritonsiler | 7 gejala |
| 7 | Faringitis | 5 gejala |
| 8 | Kanker Laring | 7 gejala |
| 9 | Deviasi Septum | 6 gejala |
| 10 | Laringitis | 5 gejala |
| 11 | Kanker Leher & Kepala | 6 gejala |
| 12 | Otitis Media Akut | 4 gejala |
| 13 | Contact Ulcers | 2 gejala |
| 14 | Abses Parafaringeal | 2 gejala |
| 15 | Barotitis Media | 2 gejala |
| 16 | Kanker Nasofaring | 2 gejala |
| 17 | Kanker Tonsil | 2 gejala |
| 18 | Neuronitis Vestibularis | 2 gejala |
| 19 | Meniere | 4 gejala |
| 20 | Tumor Syaraf Pendengaran | 3 gejala |
| 21 | Kanker Leher Metastatik | 1 gejala |
| 22 | Osteosklerosis | 2 gejala |
| 23 | Vertigo Postular | 1 gejala |

---

## Requirement
- Python 3.x
- Tidak memerlukan library tambahan (hanya menggunakan built-in Python)
