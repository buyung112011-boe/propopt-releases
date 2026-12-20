# PropOpt Desktop

**PropOpt** adalah aplikasi Windows untuk merancang propeler UAS/UAV kecil:

- desain bilah dengan metode rugi induksi minimum (MIL, setara QMIL),
- analisis kinerja dengan BEMT (formulasi vortex QPROP),
- estimasi noise (tonal Gutin + broadband BPM),
- optimasi otomatis jumlah bilah, RPM, dan distribusi CL (front Pareto daya–noise),
- ekspor geometri ke STEP, STL, CSV, dan DAT.

Antarmuka dan dokumentasi berbahasa Indonesia. Dasar ilmiah: Wisniewski dkk., *Designing Small Propellers for Optimum Efficiency and Low Noise Footprint*, AIAA 2015-2267.

Halaman lengkap: <https://aerodidaktika.com/software/propopt/>

## Cara mendapatkan

PropOpt Desktop adalah software berbayar: **Rp49.000 untuk lisensi 1 komputer**.

1. Unduh **PropOpt.exe** dari [rilis terbaru](../../releases/latest) dan pasang (langkahnya di bawah).
2. Buka PropOpt. Jendela **Aktivasi PropOpt** menampilkan **ID komputer** berbentuk `PO-XXXX-XXXX-XXXX`. Klik **Salin ID**.
3. Beli di [Lynk](https://lynk.id/aerodidaktika/p9xo8nnxgwj0) dan isi ID komputer tadi di form pembelian.
4. Kunci lisensi dikirim otomatis ke email Anda beberapa detik setelah pembayaran. Cek juga folder Spam.
5. Tempel isi email itu di jendela Aktivasi, lalu klik **Aktifkan**.

Satu kunci berlaku untuk satu komputer. Untuk lisensi kampus, lab, atau perusahaan, hubungi lewat [WhatsApp](https://wa.me/6282225086280) atau email buyung112011@gmail.com.

Ingin mencoba dulu? **[PropOpt Web](https://aerodidaktika.com/alat/propopt/)** gratis dan berjalan di browser: desain MIL dan analisis BEMT dengan mesin hitung yang sama.

## Cara memasang

1. Klik dua kali **PropOpt.exe**. Bila Windows menampilkan "Windows protected your PC", klik **More info** → **Run anyway** (installer belum bertanda tangan digital).
2. Ikuti langkahnya (Next → Install). Tidak perlu hak admin, Python, atau Miniconda.
3. Buka **PropOpt** dari Start Menu atau ikon di Desktop. Saat pertama dibuka, jendela Aktivasi muncul (lihat bagian di atas).

Butuh sekitar 1,5 GB ruang disk, Windows 10/11 64-bit. Untuk menghapus: Settings → Apps → PropOpt → Uninstall.

## Status dan ketentuan

Satu lisensi perorangan berlaku untuk satu komputer. Hasil noise adalah estimasi relatif untuk membandingkan desain, bukan nilai dB mutlak.

## Masalah dan masukan

Bila aplikasi tidak mau terbuka, kirim berkas `%LOCALAPPDATA%\PropOpt\propopt.log` ke buyung112011@gmail.com, atau buka [Issue](../../issues) di repo ini.

Pengembang: Buyung Junaidin, Institut Teknologi Dirgantara Adisutjipto · [AeroDidaktika](https://aerodidaktika.com) · [YouTube @BOE_803](https://www.youtube.com/@BOE_803)
