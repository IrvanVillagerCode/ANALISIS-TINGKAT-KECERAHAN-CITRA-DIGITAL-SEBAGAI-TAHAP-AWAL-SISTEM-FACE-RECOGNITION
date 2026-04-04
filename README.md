1. Perbedaan Scaling dan Zoom

Scaling

Mengubah ukuran citra (besar/kecil) dengan mengubah jumlah piksel
Contoh: dari 100×100 jadi 200×200
Data citra benar-benar berubah

Zoom

Biasanya hanya memperbesar tampilan (display)
Tidak selalu mengubah data asli
Bisa juga berupa cropping + pembesaran

✅ Kesimpulan:
Scaling dan zoom tidak sepenuhnya sama.

Scaling → ubah data citra
Zoom → fokus ke tampilan
2. Mengapa Rotasi Menyebabkan Kehilangan Informasi?

Rotasi menyebabkan kehilangan informasi karena:

Piksel hasil rotasi tidak selalu jatuh tepat di grid piksel baru
Sistem harus melakukan interpolasi (perkiraan nilai piksel)
Beberapa piksel:
Bisa hilang
Bisa berubah nilai warnanya

📌 Contoh:

Garis lurus bisa jadi “bergerigi” setelah rotasi
Detail kecil bisa blur atau hilang
3. Cara Memilih Metode Interpolasi

Pemilihan tergantung kebutuhan:

🔹 Nearest Neighbor
Cepat
Tidak halus (kasar)
Cocok: real-time / sistem cepat
🔹 Bilinear
Lebih halus
Performa masih cukup cepat
Cocok: aplikasi umum
🔹 Bicubic
Paling halus & detail bagus
Lebih berat
Cocok: editing gambar / kualitas tinggi

✅ Ringkas:

Butuh cepat → Nearest
Seimbang → Bilinear
Kualitas tinggi → Bicubic
