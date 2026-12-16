# Duel Taktik (C++)
Project Akhir Matkul Dasar-Dasar Pemrograman  
Program Studi D3 Manajemen Informatika 

## Anggota Kelompok 1
- Hagun Rafijar Prambudi (2657054002)
- Anjani Putri Nurwanna (2657054005)
- Fani Zanita Sari (2607054002)

## Tentang Game
Duel Taktik adalah game pertarungan berbasis teks 1 lawan 1 melawan komputer. Pemain dan lawan masing-masing mulai dengan 100 HP dan 40 Energi, lalu saling memilih aksi setiap ronde sampai salah satu HP nya habis.

## Aturan Game
- **Serang (-20 Energi):** Memberi 25 damage ke lawan. Menang melawan Ambil HP, tapi tertahan jika lawan memakai Perisai.
- **Perisai (+25 Energi):** Menahan serangan lawan sekaligus mengisi energi, tapi lemah jika lawan memakai Ambil HP.
- **Ambil HP (0 Energi):** Tidak butuh energi. Menembus Perisai dan menyedot 20 HP lawan, tapi kalah jika lawan memilih Serang.
