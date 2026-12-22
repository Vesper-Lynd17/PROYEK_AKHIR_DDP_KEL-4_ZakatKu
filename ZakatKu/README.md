# ZakatKu

Kalkulator zakat dan pencatat infaq untuk pengurus masjid dan jamaah. Proyek Akhir Dasar-Dasar Pemrograman, STT Terpadu Nurul Fikri.

**Aplikasi:** https://proyekakhirddpkel-4zakatku-s59h5pf2ehsukteog6xsbw.streamlit.app/


## Fitur

- **Zakat penghasilan:** nisab Rp7.640.144 per bulan (SK BAZNAS No. 15 Tahun 2026), kadar 2,5%.
- **Zakat mal:** nisab 85 gram emas × harga emas per gram, kadar 2,5%.
- **Catat infaq:** nama wajib diisi dan jumlah harus lebih dari 0.
- **Rekap infaq:** tabel infaq beserta totalnya.

## Struktur File

| File | Kegunaan |
|---|---|
| `app.py` | Tampilan web (Streamlit) |
| `konsol.py` | Versi terminal (zakat penghasilan, catat infaq, rekap infaq) |
| `logika.py` | Class zakat dan fungsi infaq |
| `requirements.txt` | Daftar library |

## Cara Menjalankan
```bash
git clone https://github.com/Vesper-Lynd17/PROYEK_AKHIR_DDP_KEL-4_ZakatKu.git
cd PROYEK_AKHIR_DDP_KEL-4_ZakatKu
pip install -r requirements.txt
```

Versi web:

```bash
streamlit run app.py
```

Versi terminal:

```bash
python konsol.py
```

## Keterbatasan

- Data infaq belum disimpan permanen, sehingga hilang saat halaman dimuat ulang atau program ditutup.
- Zakat mal hanya tersedia di versi web.
- Zakat fitrah, pencatatan setoran zakat, dan rekap per pekan belum tersedia.

## Pengembangan Berikutnya

- Menambahkan database agar data tersimpan permanen.
- Menambahkan tanggal infaq, rekap per pekan, serta fitur ubah dan hapus data.

## Penggunaan AI (Artificial Intelligence)
Kami menggunakan AI sebagai assisten untuk memperbaiki bug dan error pada logika.py dan membantu dalam pengembangan app.py

## Anggota Kelompok 4 (TI02 Pagi)

| Nama | NIM |
|---|---|
| Alrasya Devendra | 0110226003 |
| Adli Fadlurahman | 0110226053 |
| Alnov Bayhaqi | 0110226164 |
| Muhammad Yasir Fauzan | 0110226140 |

**Dosen Pengampu:** Pudy Prima S.T., M.Kom
