# Pemetaan Konversi Hutan → Kelapa Sawit (Pix2Pix + Self-Attention)

Proyek kelompok mata kuliah Vibe Coding Generative AI from Scratch. Model Pix2Pix (conditional GAN) dengan self-attention pada bottleneck U-Net mengubah citra satelit Sentinel-2 menjadi peta kelapa sawit, dengan data dari Google Earth Engine.

## Isi

| Notebook | Keterangan |
|---|---|
| `00_pipeline_lengkap.ipynb` | Pipeline lengkap: ekspor data, training, dan analisis konversi dalam satu runtime GPU |
| `01_ekspor_data.ipynb` | Ekspor data Sentinel-2 dan peta sawit dari 4 pulau |
| `Proyek_Sawit_Pix2Pix.ipynb` | Notebook proyek, versi 1 |
| `Proyek_Sawit_Pix2Pix_v2.ipynb` | Notebook proyek, versi 2 |

## Cara menjalankan

Buka notebook di Google Colab (File → Open notebook → GitHub), lalu Runtime → Run all. Notebook mungkin membutuhkan data atau akses yang tidak disertakan di repo.

## Penulis

Luthfi Adi Harianto (2311102172), S1 Informatika, Institut Teknologi Telkom Purwokerto
