# PENJELASAN KODE

## 1. Library dan Setup Awal
Sistem ini pakai tensorflow dan keras buat bikin model Jaringan Saraf Tiruan (JST) berbasis Convolutional Neural Network (CNN). numpy dan pandas diimport buat keperluan manipulasi data, tapi fokus utamanya adalah pada pengolahan gambar.
- **Variabel dataset_path**: Menyimpan path direktori yang berisi data gambar (dataset "rockpaperscissors") yang digunakan buat melatih model.

## 2. Preprocessing Data (ImageDataGenerator)
ImageDataGenerator digunakan buat memproses gambar dan membaginya ke dalam batch sebelum dimasukkan ke dalam model.
- **Variabel train_datagen**: Objek generator dengan pengaturan rescale=1./255 yang berfungsi mengubah rentang nilai piksel gambar dari 0-255 jadi 0-1 (normalisasi data). Parameter validation_split=0.2 mengalokasikan 20% porsi dataset buat diuji sebagai data validasi dan 80% sisanya buat data pelatihan.
- **Generator train_generator**: Load data train dari direktori dataset. Menargetkan ukuran gambar buat diubah jadi 150x150 piksel, mengatur ukuran batch_size=32, pakai class_mode='categorical' karena ini klasifikasi multikelas (Batu, Gunting, Kertas), dan menetapkannya sebagai subset='training'.
- **Generator validation_generator**: Berfungsi serupa sama generator latih di atas, tapi secara khusus digunakan buat mengambil data uji/validasi dengan parameter subset='validation'.

## 3. Arsitektur Model CNN (Sequential)
Model JST ini dirancang secara berurutan atau layer-by-layer pakai Sequential.
- **Layer Conv2D**: Layer konvolusi yang bertugas mengekstraksi fitur (seperti garis tepi, bentuk, tekstur) dari matriks gambar. Model ini pakai 3 layer konvolusi berturut-turut (jumlah filter 32, 64, dan 128) yang berukuran 3x3. Memakai fungsi aktivasi relu agar model dapat mempelajari data non-linear. Layer pertama menerima input_shape=(150,150,3) (sesuai dimensi gambar dengan 3 channel RGB warna).
- **Layer MaxPooling2D**: Layer pooling berukuran 2x2 yang ditempatkan setelah setiap konvolusi. Berfungsi buat mereduksi/memperkecil dimensi resolusi gambar (hasil konvolusi), sehingga peringanan beban komputasi terjadi tanpa menghilangkan informasi visual yang penting.
- **Layer Flatten**: Mengubah matriks data fitur/gambar 2D (hasil filter konvolusi) menjadi barisan vektor data 1D agar dapat dijadikan input ke layer jaringan saraf konvensional (Dense).
- **Layer Dense (Hidden Layer)**: Jaringan saraf tiruan fully connected. pakai satu lapisan tersembunyi dengan 512 saraf/neuron dan mengaplikasikan aktivasi relu.
- **Layer Dense (Output Layer)**: Layer akhir yang memiliki 3 neuron (mewakili 3 kelas gambar sasaran: batu, gunting, kertas). Memakai fungsi aktivasi softmax buat menghasilkan tingkat kemungkinan (probabilitas) prediksi dari masing-masing kelas target.
- **model.summary()**: Memanggil fungsi buat menampilkan detail rancangan struktur model beserta jumlah keseluruhan parameter bobot (weights) komputasinya ke layar.

## 4. Kompilasi Model (compile)
Sebelum mulai training, model harus diberikan konfigurasi metode komputasinya.
- **loss = 'categorical_crossentropy'**: pakai fungsi kerugian (error) buat membandingkan perbedaan prediksi model terhadap label sebenarnya.
- **optimizer = 'adam'**: Algoritma optimasi update weight JST secara otomatis buat meminimalkan loss sedemikian rupa agar perbaikan bobot berjalan dengan optimal dan stabil.
- **metrics = ['accuracy']**: Mengukur tingkat akurasi di layar buat dipantau prosesnya.

## 5. Proses Training (fit)
Melatih jaringan saraf tiruan (JST) mengenali pola gambar dataset.
- **model.fit()**: Memulai melatih model secara real-time yang menerima pasokan gambar latih melalui train_generator dan dievaluasi kemampuannya melalui validation_generator.
- **epochs = 10**: Menentukan seberapa lama perulangan iterasi pelatihan berjalan terhadap seluruh dataset, yakni sebanyak 10 putaran epoch. Proses latih ini dicatat ke dalam objek history.

## 6. Evaluasi dan Hasil Akhir (evaluate dan predict)
Fungsi langkah pengujian tingkat kecerdasan dan performa deteksi model pada kumpulan data validasi unseen data.
- **model.evaluate()**: Mengevaluasi kembali akurasi model pada data validation. Menyimpan hasil penilaian loss dan akurasinya di val_loss dan val_acc. Output di terminal (Validation loss: 0.1066, Validation accuracy: 0.9725) menunjukkan hasil yang membanggakan (akurasi 97.25%).
- **model.predict()**: Mensimulasikan kumpulan data di generator validasi, hasil output yang dicetak di terminal adalah besaran kemungkinan prediksi ke tiap kelas gambar dalam format kumpulan list metrik berangka desimal kecil probabilistik ([[9.999..., 3.87..., 9.82...], ...]).
