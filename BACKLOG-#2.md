Saya akan menyusun ulang *backlog* berdasarkan hasil diskusi kita, dengan mempertimbangkan:
- Data hanya dari simulasi menggunakan `SpectrumSimulator`, tanpa data eksperimen.
- Variansi suhu plasma diterapkan pada simulasi spektrum murni berdasarkan distribusi Boltzmann.
- Augmentasi dilakukan dengan Physics-Guided GAN (PG-GAN).
- LSTM memprediksi unsur dan tingkat ionisasi per timestep pada spektrum campur.
- Resolusi efektif 70,000 titik untuk menyesuaikan presisi 6 desimal dari data NIST.
- Tujuan: Skripsi dengan prediksi real-time.

*Backlog* akan tetap terbagi dalam 6 kategori seperti sebelumnya, tetapi disesuaikan dengan analitik dan keputusan terbaru. Saya juga akan memastikan prioritas mencerminkan langkah kritis untuk skripsi dan real-time.

---

### **Backlog yang Diperbarui**

#### **1. Data Preparation**
| ID   | Task/Pengembangan              | Deskripsi                                                                 | Prioritas | Status | Acceptance Criteria                                                                                  |
|------|--------------------------------|---------------------------------------------------------------------------|-----------|--------|-----------------------------------------------------------------------------------------------------|
| DP1  | Fetch Data NIST                | Ambil data NIST untuk simulasi spektrum murni                            | High      | To Do  | Data NIST tersedia dalam list: `wl`, `gA`, `Ek`, `Ei`, `gi`, `gk`, `element`, `ion` (misalnya, "H I"). |
| DP2  | Simulasi Spektrum Murni dengan Variansi Suhu | Hasilkan spektrum murni per unsur+ionisasi dengan resolusi 70,000 titik dan variasi suhu via Boltzmann | High      | To Do  | Spektrum (70,000 poin) tersimpan dalam CSV, intensitas bervariasi sesuai suhu (MSE < 0.05 antar suhu). |
| DP3  | Augmentasi dengan PG-GAN       | Augmentasi spektrum simulasi dengan PG-GAN berbasis hukum fisika         | High      | To Do  | Dataset bertambah 2x, spektrum realistis (MSE < 0.1 terhadap simulasi), label unsur+ionisasi terjaga. |
| DP4  | Segmentasi Dataset             | Bagi data augmented menjadi training, validation, test (70-15-15)        | High      | To Do  | Data terdokumentasi dalam CSV terpisah, distribusi label seimbang.                                  |

**Catatan**:
- **DP2**: Resolusi 70,000 titik (\( \delta \lambda \approx 0.01 \, \text{nm} \)) untuk presisi 6 desimal dan profil garis Gaussian (\( \sigma = 0.1 \, \text{nm} \)).
- **DP3**: PG-GAN menggunakan \( L_{\text{physics}} \) berbasis simulasi Boltzmann.

#### **2. Model Development**
| ID   | Task/Pengembangan              | Deskripsi                                                                 | Prioritas | Status | Acceptance Criteria                                                                                  |
|------|--------------------------------|---------------------------------------------------------------------------|-----------|--------|-----------------------------------------------------------------------------------------------------|
| MD1  | Desain Arsitektur PG-GAN       | Definisikan generator dan discriminator untuk spektrum 70,000 titik      | High      | To Do  | Generator hasilkan spektrum 70,000 poin, discriminator bedakan real/fake, physics loss terdefinisi. |
| MD2  | Implementasi Physics Loss      | Tambahkan loss berbasis simulasi Boltzmann untuk PG-GAN                  | High      | To Do  | Loss kurangi perbedaan spektrum sintetis dan simulasi (MSE < 0.1).                                 |
| MD3  | Desain Arsitektur LSTM         | Definisikan LSTM untuk klasifikasi unsur+ionisasi per timestep (70,000)  | High      | To Do  | LSTM input 70,000 poin, output softmax per timestep untuk \( K \) kelas (unsur+ionisasi).          |
| MD4  | Konfigurasi Loss & Optimizer   | Pilih Cross-Entropy dan Adam untuk LSTM                                  | High      | To Do  | Model LSTM dikompilasi, loss Cross-Entropy untuk klasifikasi timestep.                             |
| MD5  | Implementasi Dropout di LSTM   | Tambahkan dropout untuk mengurangi overfitting                           | High      | To Do  | Dropout rate 0.3–0.5, val_loss stabil pada data validation.                                        |

**Catatan**:
- **MD1**: PG-GAN disesuaikan untuk resolusi tinggi (70,000 titik).
- **MD3**: LSTM dengan `return_sequences=True` untuk prediksi per timestep.

#### **3. Training & Optimization**
| ID   | Task/Pengembangan              | Deskripsi                                                                 | Prioritas | Status | Acceptance Criteria                                                                                  |
|------|--------------------------------|---------------------------------------------------------------------------|-----------|--------|-----------------------------------------------------------------------------------------------------|
| TO1  | Pelatihan PG-GAN               | Latih PG-GAN untuk menghasilkan spektrum augmented (70,000 titik)        | High      | To Do  | Loss discriminator dan generator stabil dalam 50 epoch, spektrum mirip simulasi (MSE < 0.1).       |
| TO2  | Pelatihan LSTM                 | Latih LSTM untuk prediksi unsur+ionisasi per timestep                   | High      | To Do  | Loss menurun dalam 20 epoch, akurasi validation > 0.9 per timestep.                                |
| TO3  | Early Stopping                 | Implementasi callback untuk hentikan pelatihan LSTM jika stagnan         | High      | To Do  | Pelatihan berhenti jika val_loss tidak membaik dalam 10 epoch.                                     |
| TO4  | Hiperparameter Tuning          | Optimasi unit LSTM, dropout rate, learning rate                         | Medium    | To Do  | Model LSTM dengan F1-score validation terbaik (> 0.9).                                             |
| TO5  | Simpan Model Terbaik           | Simpan PG-GAN dan LSTM dalam format .h5                                 | High      | To Do  | Model tersimpan dan dapat di-load untuk prediksi real-time.                                        |

**Catatan**:
- **TO1**: Pelatihan PG-GAN lebih berat karena resolusi tinggi, mungkin perlu GPU.
- **TO2**: LSTM dilatih dengan data augmented dari PG-GAN.

#### **4. Evaluasi & Validasi**
| ID   | Task/Pengembangan              | Deskripsi                                                                 | Prioritas | Status | Acceptance Criteria                                                                                  |
|------|--------------------------------|---------------------------------------------------------------------------|-----------|--------|-----------------------------------------------------------------------------------------------------|
| EV1  | Evaluasi Metrik Klasifikasi    | Hitung akurasi, F1-score per timestep untuk prediksi unsur+ionisasi       | High      | To Do  | F1-score > 0.9 rata-rata per timestep pada test set.                                               |
| EV2  | Visualisasi Prediksi vs Aktual | Plot spektrum campur dan prediksi unsur+ionisasi per timestep            | High      | To Do  | Grafik jelas menunjukkan unsur+ionisasi per timestep (70,000 poin), tersimpan sebagai PNG.          |
| EV3  | Uji Model pada Data Noisy      | Evaluasi LSTM dengan spektrum augmented noisy                           | High      | To Do  | F1-score > 0.85 pada data noisy per timestep.                                                      |
| EV4  | Validasi dengan CF-LIBS        | Bandingkan hasil LSTM dengan simulasi CF-LIBS pada resolusi 70,000 titik | High      | To Do  | Akurasi LSTM > CF-LIBS (F1-score LSTM > CF-LIBS).                                                  |

**Catatan**:
- **EV2**: Visualisasi untuk 70,000 titik mungkin perlu downsampling untuk kejelasan.
- **EV4**: CF-LIBS sebagai baseline fisika untuk validasi ilmiah.

#### **5. Integrasi dengan Sistem LIBS**
| ID   | Task/Pengembangan              | Deskripsi                                                                 | Prioritas | Status | Acceptance Criteria                                                                                  |
|------|--------------------------------|---------------------------------------------------------------------------|-----------|--------|-----------------------------------------------------------------------------------------------------|
| IN1  | Pipeline Prediksi Real-Time    | Integrasi LSTM untuk prediksi unsur+ionisasi real-time per timestep      | High      | To Do  | Prediksi <1 detik per spektrum (70,000 poin), akurasi > 0.9 per timestep.                          |
| IN2  | Kalibrasi dengan Data Eksperimen | (Opsional) Sesuaikan LSTM dengan data eksperimen jika tersedia          | Low       | To Do  | Akurasi > 0.9 pada data eksperimen (jika ada).                                                     |

**Catatan**:
- **IN1**: Real-time kritis untuk skripsi, mungkin perlu optimasi komputasi (misalnya, GPU atau downsampling sementara).

#### **6. Dokumentasi & Deployment**
| ID   | Task/Pengembangan              | Deskripsi                                                                 | Prioritas | Status | Acceptance Criteria                                                                                  |
|------|--------------------------------|---------------------------------------------------------------------------|-----------|--------|-----------------------------------------------------------------------------------------------------|
| DD1  | Dokumentasi Kode               | Tulis dokumentasi untuk simulasi, PG-GAN, LSTM, dan pipeline real-time   | High      | To Do  | README.md mencakup Boltzmann, PG-GAN loss, LSTM, cara menjalankan, dan metrik evaluasi.             |
| DD2  | Docker Container               | Package pipeline dalam container untuk deployment                       | Medium    | To Do  | Container berjalan di Ubuntu/Windows dengan dependensi terpenuhi.                                   |
| DD3  | API untuk Prediksi             | Bangun REST API untuk prediksi LSTM real-time per timestep              | High      | To Do  | API menerima spektrum JSON (70,000 poin), mengembalikan unsur+ionisasi per timestep dalam <1 detik.|

**Catatan**:
- **DD1**: Dokumentasi untuk skripsi harus mencakup derivasi Boltzmann dan optimasi \( L_{\text{physics}} \).
- **DD3**: API mendukung input resolusi tinggi.

---

### **Penjelasan Perubahan**
1. **Resolusi 70,000 Titik**:
   - Diterapkan di DP2, MD1, MD3, TO1, EV2, IN1 untuk presisi 6 desimal dan profil garis akurat (\( \delta \lambda \approx 0.01 \, \text{nm} \)).
2. **Variansi Suhu**:
   - Eksplisit di DP2, menggunakan distribusi Boltzmann untuk simulasi spektrum murni.
3. **PG-GAN**:
   - MD1 dan TO1 diperbarui untuk resolusi tinggi, dengan \( L_{\text{physics}} \) berbasis simulasi Boltzmann.
4. **LSTM**:
   - MD3 dan TO2 fokus pada prediksi per timestep (70,000 kelas softmax).
5. **Real-Time**:
   - IN1 dan DD3 diprioritaskan tinggi untuk mendukung tujuan skripsi.

---

### **Prioritas Eksekusi (High Priority)**
1. **DP1–DP2**: Ambil data NIST dan simulasikan spektrum murni dengan variansi suhu.
2. **MD1–MD2, TO1**: Bangun dan latih PG-GAN untuk augmentasi.
3. **DP3–DP4**: Augmentasi dan segmentasi data.
4. **MD3–MD5, TO2–TO3, TO5**: Bangun, latih, dan simpan LSTM.
5. **EV1–EV4**: Evaluasi metrik, visualisasi, dan validasi CF-LIBS.
6. **IN1, DD3**: Integrasi real-time dan API.
7. **DD1**: Dokumentasi untuk skripsi.

---

### **Catatan Implementasi**
- **Komputasi**: Resolusi 70,000 titik membutuhkan memori ~280 KB per spektrum. Untuk 1,000 sampel, total ~280 MB, masih layak dengan RAM modern, tetapi pelatihan mungkin perlu GPU.
- **Alternatif**: Jika terlalu berat, uji resolusi 15,000 titik (\( \delta \lambda \approx 0.047 \, \text{nm} \)) sebagai kompromi.

---

### **Langkah Berikutnya**
- **DP2**: Implementasi `SpectrumSimulator` dengan resolusi 70,000 dan variansi suhu (misalnya, 5000K, 10000K, 15000K).
- **MD1**: Desain PG-GAN untuk output 70,000 titik.
- Apa yang ingin Anda fokuskan? Misalnya, “Bantu kode DP2” atau “Optimasi IN1 untuk real-time”?