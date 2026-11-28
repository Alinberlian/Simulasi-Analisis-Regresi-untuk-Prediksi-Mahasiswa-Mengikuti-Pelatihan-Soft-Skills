# Regresi Logistik: Prediksi Partisipasi Mahasiswa dalam Pelatihan Soft Skills

Simulasi analisis regresi logistik biner dengan R untuk memprediksi apakah seorang mahasiswa mengikuti pelatihan soft skills, berdasarkan karakteristik akademik, kebiasaan pengembangan diri, dan tujuan karir.

## Tujuan

- Membangun dataset simulasi (n = 50 mahasiswa) dengan variabel numerik dan kategorikal.
- Memodelkan variabel respons biner (1 = ikut pelatihan, 0 = tidak) dengan regresi logistik.
- Menginterpretasikan koefisien melalui *odds ratio* dan interval kepercayaannya.
- Mengevaluasi model dengan confusion matrix, akurasi, dan kurva ROC/AUC.

## Variabel

| Variabel | Tipe | Keterangan |
|---|---|---|
| `mengikuti_pelatihan` | Biner (respons) | 1 = ikut, 0 = tidak |
| `ipk` | Numerik | Rentang 2,0 - 4,0 |
| `jam_pengembangan_diri` | Numerik | Jam per minggu (0 - 20) |
| `jumlah_pelatihan_sebelumnya` | Cacah | Distribusi Poisson (λ = 2) |
| `jenis_tujuan_karir` | Kategorikal | manajerial, teknis, sosial, kreatif |
| `keinginan_luar_negeri` | Kategorikal | ya / tidak |

## Struktur Repositori

```
.
├── regresi-logistik.Rmd    # Sumber analisis (R Markdown)
├── regresi-logistik.html   # Hasil render
└── README.md
```

## Cara Menjalankan

1. Pasang R dan RStudio.
2. Pasang paket yang dibutuhkan:
   ```r
   install.packages(c("rmarkdown", "pROC", "ggplot2"))
   ```
3. Buka `regresi-logistik.Rmd` di RStudio, lalu klik **Knit**, atau jalankan:
   ```r
   rmarkdown::render("regresi-logistik.Rmd")
   ```

Seed diset `set.seed(123)` sehingga hasil dapat direproduksi.

## Ringkasan Hasil

- Sekitar 38% sampel (19 dari 50) mengikuti pelatihan.
- Prediktor signifikan pada α = 0,05:
  - **IPK**: OR ≈ 12,0 (p = 0,005)
  - **Jumlah pelatihan sebelumnya**: OR ≈ 2,66 (p = 0,011)
- Jam pengembangan diri, keinginan bekerja di luar negeri, dan jenis tujuan karir tidak signifikan (tujuan karir teknis mendekati signifikan, p ≈ 0,07).
- Akurasi 86% dan AUC 0,915 (dihitung pada data yang sama dengan data pelatihan).

## Keterbatasan

- **Ukuran sampel kecil**: hanya 19 kejadian untuk 7 parameter, sehingga interval kepercayaan sangat lebar dan estimasi tidak stabil.
- **Evaluasi in-sample**: akurasi dan AUC belum divalidasi dengan data uji atau cross-validation, sehingga cenderung optimis.
- **Pembangkitan data**: probabilitas dibentuk secara linear lalu dipotong ke [0, 1], bukan melalui fungsi logit. Ini tidak selaras dengan model logistik yang diestimasi.
- **Kategori rujukan**: pada model, rujukan `jenis_tujuan_karir` adalah `kreatif` (urutan alfabet).

## Rencana Pengembangan

- [ ] Membangun data dengan `plogis()` agar konsisten dengan model logistik.
- [ ] Menambah ukuran sampel.
- [ ] Menambah validasi (train/test split atau k-fold cross-validation).
- [ ] Menambah uji kelayakan model (LR test, Hosmer-Lemeshow) dan pengecekan multikolinearitas (VIF).

## Lisensi

Tentukan lisensi sesuai kebutuhan (misalnya MIT).

## Penulis

[Isi nama kamu]
