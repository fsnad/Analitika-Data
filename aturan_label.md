# Aturan Label (Target)

**Target:** `HighSatisfaction` (biner). **Kelas positif = 1** (pelanggan puas tinggi), 201 dari 1.500 kunjungan (13,4%).

* Label berasal langsung dari sumber data (Kaggle). Aturan penurunan label oleh pembuat dataset tidak dipublikasikan; kelompok **tidak** menurunkan atau mengubah label.
* Label baru diketahui **setelah layanan** (bersamaan dengan rating). Karena itu fitur yang dipakai untuk memprediksi hanya yang sudah diketahui **saat pelanggan duduk/dilayani**: demografi, riwayat kunjungan, jenis makan/acara, reservasi, loyalitas, waktu tunggu.
* `ServiceRating`, `FoodRating`, `AmbianceRating` dan `AvgRating` **dikecualikan** dari fitur model (risiko kebocoran target); hanya dipakai pada model diagnostik untuk menunjukkan efeknya (AUC uji 0,830 vs 0,810 tanpa rating).
* Pembagian: `CustomerID mod 5 = 0` → data uji (300 baris), sisanya latih (1.200). Tiap baris adalah pelanggan unik sehingga pemisahan per kelompok tidak diperlukan; tidak ada kolom waktu sehingga split waktu tidak dapat dilakukan.
