# MasJavas Video Lirik

Editor video lirik karaoke yang berjalan sepenuhnya di browser — satu file HTML, tanpa instalasi, tanpa watermark, bisa offline.

Masukkan lagu dan gambar latar, tempel liriknya, atur gaya visualnya, lalu export jadi video siap unggah. Karaoke berjalan **per kata** mengikuti vokal, bukan sekadar per baris.

![Preview 16:9](assets/preview-16x9.png)

## Cara pakai

1. Buka `index.html` di Chrome/Edge (dobel-klik saja, tidak perlu server), atau pakai versi online lewat GitHub Pages repo ini.
2. Unggah **audio** lagu dan **gambar latar** (opsional).
3. Isi judul lagu dan nama artis.
4. Tempel lirik, satu baris per baris karaoke.
5. Atur timing dengan salah satu cara:
   - **Ratakan otomatis** ke durasi lagu (paling cepat),
   - **Tap-sync**: putar lagu, tekan Spasi tiap baris mulai dinyanyikan,
   - **Impor file .lrc** — termasuk enhanced LRC dengan timing per kata untuk karaoke paling presisi (lihat [panduan timing presisi](docs/timing-presisi.md)).
6. Pilih palet warna, gaya spektrum, dan partikel. Seret judul/lirik/spektrum langsung di preview untuk memindah posisinya.
7. Pilih format **16:9, 9:16, atau 1:1**, lalu **Export** 720p/1080p.

Export berjalan real-time di browser (lagu 4 menit ≈ render 4 menit), jadi jangan minimize tab-nya selama export. Hasil export WebM bisa langsung diunggah ke YouTube; kalau pemutar di HP/PC tidak mengeluarkan suara dari WebM, putar di Chrome/VLC atau konversi ke MP4 — audionya ada di dalam file.

## Fitur

- Karaoke per kata: kata yang sedang dinyanyikan menyala, kata berikutnya menunggu
- Teks Arab kanan-ke-kiri (RTL) untuk video tilawah Al-Qur'an
- Mode **hanya kata yang sedang berjalan**: satu kata besar menyala mengikuti vokal/tilawah
- Enhanced LRC: impor/ekspor timing per kata (`<mm:ss.xx>kata`)
- 24 palet warna (Senja, Neon Tokyo, Emas Mewah, Pelangi, Merah Putih, dan lainnya)
- Spektrum audio mengikuti musik: bar tipis, bar cermin tengah, garis gelombang
- Partikel debu bintang dan bokeh cahaya
- Timeline dengan waveform audio dan blok lirik, klik untuk seek
- Semua elemen bisa diseret dan diatur posisi, ukuran, warna, transparansinya
- Simpan/muat proyek sebagai JSON
- Format 16:9, 9:16, 1:1 — export 720p/1080p
- Satu file HTML, offline, tanpa watermark, tanpa akun

## Timing karaoke yang presisi

Ketepatan running karaoke ditentukan kualitas timing-nya. Panduan lengkapnya — dari tap-sync, enhanced LRC, sampai pipeline pengukuran timing vokal otomatis (Whisper + lirik sinkron LRCLIB) — ada di [docs/timing-presisi.md](docs/timing-presisi.md). Contoh file LRC per kata ada di [examples/contoh-karaoke.lrc](examples/contoh-karaoke.lrc).

## Roadmap

- Tombol timing otomatis AI di dalam tool
- Preset genre (dangdut koplo, galau akustik, religi, anak)
- Export MP4 yang lebih ringan
- Mode batch untuk channel musik

## Lisensi

MIT — bebas dipakai dan dikembangkan, cantumkan nama MasJavas. Lihat [LICENSE](LICENSE).

Dibuat oleh **MasJavas** untuk para kreator channel musik Indonesia.
