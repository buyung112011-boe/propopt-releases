# PropOpt: unduhan installer

**PropOpt** adalah aplikasi Windows untuk merancang propeler UAS/UAV kecil:

- desain bilah dengan metode rugi induksi minimum (MIL, setara QMIL),
- analisis kinerja dengan BEMT (formulasi vortex QPROP),
- estimasi noise (tonal Gutin + broadband BPM),
- optimasi otomatis jumlah bilah, RPM, dan distribusi CL (front Pareto daya–noise),
- ekspor geometri ke STEP, STL, CSV, dan DAT.

Antarmuka dan dokumentasi berbahasa Indonesia. Dasar ilmiah: Wisniewski dkk., *Designing Small Propellers for Optimum Efficiency and Low Noise Footprint*, AIAA 2015-2267.

Repo ini hanya berisi installer. Halaman lengkap: <https://aerodidaktika.buyung112011.workers.dev/software/propopt/>

## Unduh

Buka **[Releases](../../releases/latest)**, lalu unduh `PropOpt-Setup-<versi>.exe` di bagian *Assets*.

## Cara memasang

1. Klik dua kali installer. Bila Windows menampilkan "Windows protected your PC", klik **More info** → **Run anyway** (installer belum bertanda tangan digital).
2. Ikuti langkahnya (Next → Install). Tidak perlu hak admin, Python, atau Miniconda.
3. Buka **PropOpt** dari Start Menu atau ikon di Desktop.

Butuh sekitar 1,5 GB ruang disk, Windows 10/11 64-bit. Untuk menghapus: Settings → Apps → PropOpt → Uninstall.

## Status dan ketentuan

Versi beta, gratis, disediakan apa adanya tanpa jaminan. Hasil noise adalah estimasi relatif untuk membandingkan desain, bukan nilai dB mutlak.

## Masalah dan masukan

Bila aplikasi tidak mau terbuka, kirim berkas `%LOCALAPPDATA%\PropOpt\propopt.log` ke buyung112011@gmail.com, atau buka [Issue](../../issues) di repo ini.

Pengembang: Buyung Junaidin, Institut Teknologi Dirgantara Adisutjipto · [AeroDidaktika](https://aerodidaktika.buyung112011.workers.dev) · [YouTube @BOE_803](https://www.youtube.com/@BOE_803)
