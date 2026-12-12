# Deteksi Dini Risiko Kegagalan Akademik dengan HGNN

Proyek UAS Graf Sains Data, Program Studi S1 Sains Data, Universitas Negeri Surabaya.

Proyek ini memprediksi risiko `Fail` atau `Withdrawn` untuk setiap pendaftaran mahasiswa pada satu modul dan periode. Model Heterogeneous Graph Neural Network (HGNN) menggunakan graf yang menghubungkan mahasiswa, modul, materi Virtual Learning Environment (VLE), dan asesmen. Prediksi memakai informasi yang tersedia sampai 50% durasi modul agar hasilnya dapat digunakan untuk memprioritaskan pendampingan.

## Isi repositori

| Berkas | Isi |
| --- | --- |
| [Notebook revisi](OULAD_HGNN_Revisi.ipynb) | Notebook utama dengan pra-pemrosesan data, konstruksi graf, perbandingan HGNN dengan MLP, evaluasi, dan skor risiko. |
| [Notebook tahap proposal](OULAD_HGNN_Proposal_%282%29.ipynb) | Implementasi awal, eksperimen, dan visualisasi pada tahap proposal. |

Visualisasi dan tabel hasil pengerjaan tersimpan di output kedua notebook. Notebook revisi memuat eksplorasi data, kurva pelatihan, grafik evaluasi, dan analisis struktur graf di bagian lampiran.

## Dataset dan pembagian periode

Notebook menggunakan Open University Learning Analytics Dataset (OULAD) yang berisi data pendaftaran, asesmen, dan aktivitas VLE. Sel awal mengunduh dataset saat berkas CSV belum tersedia. [Sumber dataset dan sitasi resmi](https://doi.org/10.24432/C5KK69)

| Periode | Penggunaan |
| --- | --- |
| 2013B dan 2013J | Penyesuaian pra-pemrosesan dan pelatihan model. |
| 2014B | Pemilihan hiperparameter, kalibrasi, dan penentuan ambang risiko. |
| 2014J | Evaluasi akhir. |

## Cara menjalankan

1. Buka [notebook revisi di Google Colab](https://colab.research.google.com/github/nyxrtea/Graf-Sains-Data/blob/main/OULAD_HGNN_Revisi.ipynb).
2. Pilih runtime Python dengan GPU jika tersedia, lalu jalankan semua sel dari awal. Sel persiapan memasang `torch_geometric` dan mengunduh OULAD dari UCI.
3. Lihat metrik dan grafik pada bagian **Evaluasi test 2014J**. Dengan konfigurasi bawaan, notebook menulis hasil ekspor ke `hasil_oulad_revisi/tanpa_nilai/`.
