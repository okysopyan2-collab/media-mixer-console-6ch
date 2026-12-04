# 6-Channel Media Mixer Console (Web / PWA)

Aplikasi konsol pemutar media multi-channel (6 channel) berbasis **HTML5 Web Audio API** yang dapat dijalankan langsung di browser HP Android melalui GitHub Pages atau di-install sebagai PWA.

## Fitur Utama
- **6 Channel Independen (`CH 1` – `CH 6`)**: Load file audio/video lokal dari HP, kontrol `PLAY/PAUSE`, `PLAY ALL`, `STOP`, `MUTE`, dan `SOLO`.
- **VU Meter Real-Time & Skala dB**: Meter dengan indikator puncak (*peak hold*) per channel dan Master Out, skala fader `-12.0 dB` hingga `+12.0 dB` (`0.0 dB` unity).
- **Tombol Reset**: Reset fader ke `0dB`, reset EQ ke `FLAT`, dan `RESET ALL`.
- **EQ 3-Band (`L` / `M` / `H`)**: Pengaturan *Low Shelf* (`180 Hz`), *Mid Peaking* (`1 kHz`), dan *High Shelf* (`4.5 kHz`) pada rentang `-12.0 dB` s/d `+12.0 dB`.
- **Preset Tersimpan**: Simpan dan muat ulang konfigurasi fader, mute/solo, dan EQ menggunakan `localStorage`.
