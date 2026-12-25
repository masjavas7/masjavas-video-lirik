# Panduan Timing Karaoke Presisi

Running karaoke terasa tepat atau meleset ditentukan oleh timing-nya, bukan oleh tampilannya. Ada tiga tingkat ketepatan, dari yang paling cepat sampai yang paling presisi.

## Tingkat 1 — Ratakan otomatis

Tool membagi lirik merata ke seluruh durasi lagu. Cepat, cocok untuk draf, tapi karaoke akan meleset dari vokal karena lagu punya intro, jeda, dan nada panjang.

## Tingkat 2 — Tap-sync per baris

Putar lagu di dalam tool, tekan **Spasi** (atau tombol tap) tepat saat tiap baris mulai dinyanyikan. Awal baris jadi tepat, tetapi kata di dalam baris masih dibagi rata oleh tool — pada baris dengan jeda di tengah, kata berikutnya bisa menyala sebelum dinyanyikan.

## Tingkat 3 — Enhanced LRC per kata (paling presisi)

Enhanced LRC menyimpan waktu mulai **tiap kata**:

```
[00:22.31]<00:22.31>Cerita <00:22.74>kita <00:24.45>sulit <00:25.62>dicerna
```

Tool ini membaca format tersebut saat impor `.lrc`, dan menuliskannya kembali saat ekspor LRC. Dengan timing per kata, kata menyala persis saat vokal mengucapkannya, termasuk menunggu melewati nada panjang.

### Cara membuat enhanced LRC yang akurat

1. **Ambil teks lirik kanonis** dari sumber lirik sinkron seperti LRCLIB (banyak lagu Indonesia tersedia dengan word-sync). Teks dari transkripsi otomatis sering salah dengar; teks kanonis menjaga ejaan tetap benar.
2. **Ukur timing vokal dari audionya** dengan model speech-to-text yang mengeluarkan timestamp per kata, misalnya faster-whisper (`word_timestamps=True`, bahasa `id`, dan beri `initial_prompt` berisi liriknya agar kata yang dikenali sesuai teks kanonis).
3. **Gabungkan dua sumber timing bila ada.** Timestamp caption video dan timestamp Whisper masing-masing punya bias: caption cenderung terlambat pada kata sesudah nada panjang, Whisper bisa terlalu dini di awal potongan. Rata-rata keduanya (konsensus), dengan menolak nilai yang menyimpang jauh, menghasilkan timing yang lebih dekat ke vokal sebenarnya.
4. **Petakan kata kanonis ke kata terukur secara berurutan** (sequence alignment), isi kata yang tidak terpetakan dengan interpolasi tetangganya, lalu paksa waktu selalu naik.
5. **Periksa baris berulang secara manual.** Chorus yang dinyanyikan dua kali dan bagian vokal tanpa kata (ho-oh, ah-ah) adalah titik paling rawan tertukar saat pemetaan otomatis.
6. Tulis hasilnya sebagai enhanced LRC, lalu impor ke tool.

### Catatan render

Export real-time dari browser bisa mengalami jitter: total durasi melar dan timing di dalam video bergeser tidak merata, sehingga karaoke terasa meleset walau LRC-nya sudah tepat. Untuk hasil paling presisi, render frame demi frame pada waktu yang persis (misalnya 30 fps) lalu rakit dengan audio asli memakai ffmpeg — dengan cara ini tidak ada drift sama sekali.

## Ringkasan

| Metode | Awal baris | Per kata | Usaha |
|---|---|---|---|
| Ratakan otomatis | kira-kira | dibagi rata | nol |
| Tap-sync | tepat | dibagi rata | sekali dengar |
| Enhanced LRC | tepat | tepat | pipeline timing |
