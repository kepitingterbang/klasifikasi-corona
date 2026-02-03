step by step cara training dari awal

Training model
1. cari data set (https://www.kaggle.com/datasets/omkarmanohardalvi/lungs-disease-dataset-4-types)
2. buka teachable dan buat proyek klasifikasi gambar
3. masukan gambar sesuati class
4. saat training set epoch di 25 dan training batch 32
5. saat sudah selesai cek table metric loss (grafik harus turun dan akurasi usahakan naik)
6. upload my model
7. export as tensorflow.js dan copy codenya


set up enviroment
1. python 3.10 - 3.12 untuk bisa pake model ai
2. download keras
3. buat index.html
4. paste code dari teachablemachine
5. run di local


cara pake codenya
1. buka file di vscode
2. pilih model ( yang simple : https://teachablemachine.withgoogle.com/models/iEK8QhQ48/ , yang 5 jenis : https://teachablemachine.withgoogle.com/models/mQ7YrY1gf/ )
3. pastikan model ada const MODEL_URL="https://teachablemachine.withgoogle.com/models/mQ7YrY1gf/" ; // GANTI JIKA PERLU
4. copy path dari index.html
5. jalankan di cmd run
