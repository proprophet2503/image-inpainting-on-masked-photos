# Hipotesis Eksperimen - Image Inpainting (Track I)

NRP: 5054241012  
Tanggal: 13 Desember 2026

## Penugasan NRP

Dari 3 digit terakhir NRP (`012`):
- D1 = 2 (genap) -> Track I: Image Inpainting (baseline wajib: `cv2.inpaint` Telea dan LaMa pretrained)
- D2 = 1 (`1 mod 3 = 1`) -> metode ketiga berupa model deep inpainting pilihan sendiri: **Stable Diffusion Inpainting** (Latent Diffusion Model)
- D3 = 0 (`0 mod 3 = 0`) -> variasi eksperimen menggunakan **mask persegi 10%, 25%, dan 40%** dari luas citra

## Hipotesis

### 1. Pengaruh ukuran mask (10%, 25%, 40%)

Pada **mask 10%**, selisih kualitas antar metode diperkirakan belum terlalu jauh, terutama kalau area yang ditutup latar polos. Meski begitu, **LaMa** kemungkinan tetap paling tinggi di PSNR dan SSIM karena bisa memanfaatkan konteks global gambar tanpa mengubah-ubah isi di luar dugaan. Telea masih bisa lumayan di area homogen, tapi di area bertekstur hasilnya sudah mulai kelihatan kabur.

Saat mask diperbesar ke **25% dan 40%**, performa **Telea** diperkirakan turun drastis. Karena Telea bekerja secara lokal dari tepi mask ke dalam (Fast Marching Method), makin jauh jarak ke pusat lubang, makin hilang informasi gradiennya. Hasil akhirnya kemungkinan besar blur dan warnanya merembes (*color bleeding*) ke tengah.

Di mask besar ini, **LaMa** diperkirakan tetap unggul di **PSNR dan SSIM** (terutama di wilayah mask) karena sifatnya deterministik dan *Fast Fourier Convolutions* (FFC) memberinya *receptive field* seluas gambar sejak layer awal. Sementara itu, **Stable Diffusion Inpainting** diperkirakan unggul di **LPIPS** dan lebih banyak dipilih responden pada evaluasi subyektif, karena model difusi mampu menghasilkan detail tajam di lubang besar-meski detailnya belum tentu sama persis dengan foto asli.

### 2. Wilayah bertekstur (rumput, bata, kain bermotif)

- **Telea** hampir pasti paling buruk karena rata-rata berbobot piksel tetangga akan menghapus detail frekuensi tinggi dan membuat tekstur jadi licin/blur.
- Pada tekstur berulang yang teratur (seperti susunan bata, ubin, atau motif kain), **LaMa** diperkirakan paling rapi dan konsisten karena FFC bekerja di domain frekuensi sehingga pola periodik lebih mudah diteruskan melintasi mask.
- Pada tekstur alami yang acak (seperti rumput atau dedaunan), **Stable Diffusion Inpainting** diperkirakan terlihat paling natural secara visual (LPIPS paling rendah), tapi PSNR-nya bisa lebih rendah dari LaMa karena posisi helai/detail mikro yang dihasilkan bersifat stokastik dan tidak sama dengan *ground truth*.

### 3. Area hilang besar yang memotong struktur (garis, tepi bangunan)

Saat mask 25% atau 40% memotong garis lurus atau tepi bangunan:
- **Telea** diperkirakan gagal menyambung garis lurus karena propagasi dari empat sisi mask persegi akan bertemu di tengah dan saling mengaburkan arah tepi.
- **LaMa** diperkirakan paling konsisten menyambung garis lurus dan struktur bangunan karena bisa melihat kedua ujung garis di luar mask sekaligus.
- **Stable Diffusion Inpainting** bisa menghasilkan tepi yang tajam, tetapi tanpa panduan struktur tambahan, garis bangunan berisiko sedikit bergeser, melengkung, atau muncul detail tambahan yang tidak ada di foto asli.

### 4. Perbedaan PSNR/SSIM vs LPIPS dan penilaian visual

Pada mask 25% dan 40%, peringkat metrik kemungkinan tidak selalu searah. Merujuk teori desain *loss* di materi inpainting (seperti perbandingan L2 vs adversarial loss pada Context Encoders), metode yang hasilnya lebih konservatif cenderung mendapat PSNR/SSIM lebih tinggi karena meminimalkan selisih piksel langsung. Sebaliknya, model generatif seperti Stable Diffusion menghasilkan gambar yang lebih tajam dan meyakinkan bagi mata manusia (LPIPS lebih rendah dan suara responden lebih banyak), tetapi sedikit pergeseran piksel saja sudah membuat nilai PSNR turun dibanding LaMa.

### 5. Waktu proses

Urutan dari yang paling cepat ke paling lambat:
1. **Telea** - jauh paling cepat (orde milidetik di CPU) karena hanya perhitungan lokal.
2. **LaMa** - jauh lebih cepat dari diffusion (sekitar puluhan–ratusan milidetik di GPU atau beberapa detik di CPU) karena cukup satu kali *forward pass*.
3. **Stable Diffusion Inpainting** - paling lambat (beberapa detik di GPU, bisa puluhan detik di CPU) karena proses *denoising* dilakukan berulang kali melalui UNet plus *encode/decode* VAE.

### 6. Perkiraan hasil ablation

- **Telea (`inpaintRadius` = 3, 7, 15, 31 piksel):**
  Radius terlalu kecil (`3`) hanya mengambil info sangat dekat dari tepi sehingga rawan meninggalkan artefak kasar. Radius terlalu besar (`31`) mengambil warna dari area terlalu jauh sehingga memperparah blur dan *color bleeding*, sekaligus memperlambat proses. Nilai optimal kemungkinan ada di tengah (`7` atau `15`).
- **Stable Diffusion Inpainting (`num_inference_steps` = 5, 15, 30, 50):**
  Di `5` step hasil masih kasar/belum konvergen. Kualitas diperkirakan naik cukup jelas di `15` sampai `30` step, lalu di `50` step peningkatannya tipis sementara waktu inferensi naik hampir linear.

### 7. Kasus gagal yang diperkirakan muncul

1. **Telea pada mask 25%–40%:** blur berat dan warna latar di sekitar mask merembes masuk ke area objek/struktur (*color bleeding*).
2. **Stable Diffusion Inpainting pada mask 40%:** halusinasi objek/detail yang tidak sesuai foto asli atau tepi bangunan sedikit bergeser, sehingga secara visual tajam tapi PSNR/SSIM jatuh.
3. **LaMa pada mask 40% di area non-periodik:** detail di bagian tengah mask mulai memudar atau muncul sedikit perbedaan warna/pencahayaan di batas mask persegi.
