# 🌊 Inland Water Quality & Land Cover Mapping: Automated Turbidity (NDTI) and Vegetation Assessment in Saguling Reservoir (2023)

Ekosistem skrip **Google Earth Engine (GEE)** tingkat lanjut untuk mengklasifikasikan zonasi tutupan lahan di sekitar wilayah tangkapan air serta memetakan tingkat kekeruhan air (*water turbidity distribution*) secara spesifik di dalam badan air Waduk Saguling. Proyek ini mengintegrasikan citra multisektoral **Sentinel-2 MSI Level-2A (Surface Reflectance)** dengan metode pembatasan ambang batas (*spectral index thresholding*) berbasis indeks **NDVI** dan **NDTI**.

---

## 📌 1. Alur Arsitektur Sistem

Pipeline ini bekerja dengan menapis tutupan awan menggunakan bitmask band `QA60` untuk menciptakan citra komposit median tahun 2023 yang bersih dari atmosfer. Nilai indeks vegetasi digunakan sebagai jangkar pemisahan antara badan air dan daratan sebelum melakukan pemodelan parameter kualitas air limologis.

```metasql
🧭 PIPELINE KLASIFIKASI & KEKERUHAN AIR SAGULING
├── 🛰️ Data Acquisition & Cloud Clearing
│   ├── Pemanggilan Koleksi: `COPERNICUS/S2_SR_HARMONIZED` terklip batas poligon `saguling`
│   └── Penapisan Awan & Sirus: Ekstraksi bitmask biner skala 1:10000 dari saluran spektral `QA60`
├── 📐 Feature Engineering (Dual-Index Calculation)
│   ├── Kalkulasi Kerapatan Kanopi via Normalized Difference Vegetation Index (NDVI)
│   └── Kalkulasi Estimasi Sedimen Terpapar via Normalized Difference Turbidity Index (NDTI)
├── 📊 Multi-Class Threshold Segmentation
│   ├── Segmentasi Spasial: Penentuan 4 kelas utama lahan berdasarkan batas bertingkat NDVI
│   └── Water Body Isolation (`waterMask`): Mengisolasi kelas `1 (Air)` untuk mengunci analisis NDTI
└── 💾 Automated Multi-Layer Cloud Export Task
    └── Pemisahan Data: Distribusi pararel 5 layer (RGB, False Color, NDVI, Klasifikasi, NDTI) ke Drive
```

---

## 🛠️ 2. Tautan Akses Skrip GEE

Rangkaian skrip ini telah terintegrasi dengan modul pembuatan legenda dinamis pada antarmuka peta GEE guna mempermudah pemetaan visual langsung di konsol editor:

* 🔗 **Akses GEE Code Editor:** [Buka Skrip Analisis Air Waduk Saguling](https://code.earthengine.google.com/ed9055b4d4045679d95cc1adf92ae4af)

---

## 📐 3. Konstruksi Fitur & Formulasi Matematika Indeks

Isolasi vegetasi darat dan sedimentasi muatan padat tersuspensi di perairan pedalaman bersandar pada formulasi aljabar spektral berikut:

### A. Normalized Difference Vegetation Index (NDVI)
Digunakan untuk mengukur tingkat kehijauan vegetasi sekaligus mengidentifikasi objek air murni yang memiliki nilai absorpsi inframerah sangat kuat (nilai minus):
$$NDVI = \frac{\text{B8} - \text{B4}}{\text{B8} + \text{B4}}$$

### B. Normalized Difference Turbidity Index (NDTI)
Digunakan untuk mendeteksi konsentrasi sedimen tersuspensi dan kekeruhan badan air dengan memanfaatkan rasio pantulan spektrum merah terhadap spektrum hijau:
$$NDTI = \frac{\text{B4} - \text{B3}}{\text{B4} + \text{B3}}$$

### C. Aturan Segmentasi Ambang Batas Klasifikasi (`classified`)
Penentuan batas piksel (*thresholding*) untuk membagi area studi ke dalam 4 zona manajemen lingkungan:
* **Kelas 1 (Air):** $NDVI \le 0$
* **Kelas 2 (Lahan Terbuka):** $0 < NDVI \le 0.3$
* **Kelas 3 (Vegetasi Sedang):** $0.3 < NDVI \le 0.6$
* **Kelas 4 (Vegetasi Lebat):** $NDVI > 0.6$

$$\text{NDTI\_Water} = \text{NDTI} \times (\text{Classification} == 1)$$

---

## 📊 4. Skema Visualisasi & Legenda Dinamis Peta

Skrip ini menyajikan representasi visual komparatif yang tajam melalui kontras warna biner berikut:

### Matriks Warna Tutupan Lahan
* 🟦 **Air (Analisis NDTI):** `#0000FF`
* 🟫 **Lahan Terbuka:** `#DEB887`
* 🟩 **Vegetasi Sedang:** `#ADFF2F`
* 🌲 **Vegetasi Lebat:** `#006400`

### Matriks Gradien Kekeruhan NDTI (`ndtiParams`)
Gradien warna dari **Biru Tua** (Air Jernih / Sedimen Rendah) $\rightarrow$ **Sian** $\rightarrow$ **Kuning** $\rightarrow$ **Merah** (Air Sangat Keruh / Sedimen Tinggi).

---

## 🚀 5. Panduan Operasional Run Skrip

1. **Jangkar Area Geometri:** Pastikan poligon batas wilayah Waduk Saguling (`saguling`) telah diaktifkan atau diimpor di bagian atas kode Anda untuk membatasi pemrosesan *clip* citra.
2. **Eksekusi:** Klik tombol **Run** pada panel atas GEE Code Editor.
3. **Analisis Layer Interaktif:** Buka menu *Layers* di sisi kanan atas peta untuk membandingkan secara visual kenampakan `Citra Asli (RGB)` dengan `Citra False Color (B8-B4-B3)` yang peka terhadap batas kelembaban air-daratan.
4. **Ekspor Data Pararel:** Buka tab **Tasks** di panel kanan atas. Skrip telah mendaftarkan 5 tugas ekspor raster terpisah ke Google Drive dalam folder `Saguling_Project`. Klik **Run** pada masing-masing tugas untuk mengunduh format berkas `.tif` (skala resolusi 10 meter) yang siap dianalisis di aplikasi desktop GIS seperti QGIS/ArcGIS.

---

## 👥 6. Kolaborasi & Sitasi Peneliti

Data monitoring kualitas air terestrial pedalaman ini sangat penting digunakan sebagai basis data pendukung dalam pemantauan sedimentasi waduk, deteksi eutrofikasi akibat antropogenik, serta pengelolaan terpadu Daerah Aliran Sungai (DAS).
Berteman di Linkedin https://www.linkedin.com/in/rosyid-paundra/
