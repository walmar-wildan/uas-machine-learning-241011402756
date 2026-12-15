# UAS Machine Learning: K-Means, PCA, & Q-Learning

| | |
|---|---|
| **Nama** | Walmar Wildan |
| **NIM** | 241011402756 |
| **Kelas** | Reg B |
| **random_state** | 56 (2 digit terakhir NIM) |

Seluruh model dan metrik (`StandardScaler`, `KMeans`, `PCA`, `silhouette_score`, `GridWorld`, `QLearning`, `draw_grid`) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai pada soal bonus untuk perbandingan. Notebook `tugas_UAS.ipynb` sudah dijalankan penuh (Run All) sehingga semua output dan grafik terlihat.

## Struktur repositori

```
uas-machine-learning-241011402756/
├── README.md
├── tugas_UAS.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Ringkasan hasil

### Bagian A: K-Means (Kopi_Data.csv, 120 pelanggan)
- Scaling: mean_ = [13,125; 63,925], std_ = [6,994; 35,101].
- Sensitivitas inisialisasi (K=4, random_state 56..65): inertia 23,6910 (8 percobaan), 45,7919, dan 105,2483, jadi hasil bergantung pada centroid awal (local minimum). `kmeans_best` (n_init=10) menghasilkan inertia 23,6910.
- Pemilihan K: elbow dan silhouette sama-sama menunjuk **K = 4** (silhouette = **0,6325**, inertia = 23,69).
- Segmen: pengunjung jarang (30), pelanggan reguler (31), pelanggan premium (24), pelanggan harian hemat (35).
- Prediksi pelanggan baru: P1 harian hemat, P2 pengunjung jarang, P3 premium, P4 reguler, P5 premium. P5 paling meragukan (jarak 0,833 ke cluster premium dan 1,002 ke cluster reguler).

### Bagian B: PCA + K-Means (Smartphone_Data.csv, 120 HP, 7 fitur)
- Explained variance: PC1 = 44,52%, PC2 = 34,43%. Dua komponen menyimpan **78,95%** informasi, dan 80% tercapai dengan **3 komponen** (85,81%).
- PC1 = kelas spesifikasi dan harga (Harga, RAM, Storage, Kamera). PC2 = ukuran bodi dan baterai (Berat, Baterai, Layar).
- K-Means pada hasil PCA: **K = 4**, silhouette = **0,7101**, inertia = 57,96.
- Dibanding K-Means pada 7 fitur: 118 dari 120 HP dikelompokkan sama (hanya 2 berbeda).
- Segmen: Entry-level (30), Mid-range ringkas (32), Performa & baterai besar (30), Flagship (28).
- Prediksi HP baru: H1 Entry-level, H2 Flagship, H3 Performa & baterai besar, H4 Mid-range ringkas. Tanpa scaling, semua HP baru salah diprediksi ke cluster yang sama.

### Bagian C: Q-Learning (Maze_Map.csv, 7 × 9)
- Jalur manual: lewat lumpur 8 langkah (total reward 4), jalur memutar 10 langkah (total reward 11).
- Random agent (1.000 episode): goal 61, hole 919, time out 20.
- Training (alpha 0,1, gamma 0,9, 500 episode): rata-rata reward 50 episode pertama = −44,36 dan 50 terakhir = **+10,22**. Agent hampir selalu mencapai goal mulai episode ke-145.
- Jalur yang dipelajari: **10 langkah, total reward 11, tidak melewati lumpur** (sama dengan jalur memutar hasil perhitungan manual).
- Eksperimen reward lumpur: −1 dan −2 lewat lumpur (8 langkah), −5 dan −10 memutar (10 langkah). Pada −3 total reward kedua jalur sama (11) dan jalur yang dipilih bergantung seed; dengan training lebih panjang semua seed memilih jalur lumpur.
- Hyperparameter: alpha = 0,01 gagal mencapai goal dalam 500 episode, sedangkan alpha 0,1 dan 0,5 berhasil. `epsilon_decay = 0,999` membuat reward training rendah (−22,58) walau jalur yang dipelajari benar.

### Bagian D dan Bonus
- Bagian D dijawab pada notebook (disertai verifikasi eksperimen kecil untuk D5, reward langkah +1).
- Bonus: hasil scaling, silhouette, explained variance, dan loading identik dengan scikit-learn. Perbedaan kecil pada K-Means berasal dari inisialisasi (k-means++ vs acak) dan `n_init`. Jika centroid awal disamakan, hasilnya identik.
