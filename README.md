# Website Romantis 1 Bulan Pacaran 🌹

Website statis sederhana bertema **merah romantis penuh bunga mawar dan pernak-pernik emas** untuk merayakan **1 bulan pacaran (1st Mensiversary)**.

## Halaman di Dalam Website
1. **Amplop Pembuka** — Amplop merah beludru dengan segel lilin emas & bunga mawar yang bisa diklik untuk membuka website disertai hujan kelopak mawar & melodi music box.
2. **Beranda** — Ucapan utama, penghitung waktu bersama secara real-time (Hari, Jam, Menit, Detik), foto polaroid unggulan, dan kartu navigasi ke tiap halaman.
3. **Galeri Kita** — Dinding foto polaroid berhiaskan pita renda dengan filter kategori (*Momen Pertama*, *Kencan Manis*, *Senyummu*) serta tampilan zoom **Lightbox** saat foto diklik.
4. **Surat Cinta** — Kertas perkamen floral berisi surat cinta lengkap yang hangat dan romantis.
5. **Kata & Janji** — Carousel kata-kata romantis, 6 kartu flip *Alasan Aku Sayang Kamu*, timeline *Jejak 30 Hari Pertama*, *Janji Untuk Bulan Depan*, serta tombol kejutan dengan **kupon cinta & hujan mawar**.

## Cara Membuka
Cukup klik dua kali file `index.html` untuk membukanya langsung di browser (Chrome/Edge/Safari/HP). Tidak perlu instalasi apa pun!

## Cara Mengganti Nama, Tanggal, Foto & Kata-Kata
Semua konten dikumpulkan di satu file agar mudah diedit:
- Buka **`js/data.js`** untuk mengubah:
  - `myName`, `partnerName`, dan `coupleTitle`
  - `startDate` (tanggal & jam jadian kalian, format `YYYY-MM-DDTHH:MM:SS`)
  - Daftar foto & caption di `gallery`
  - Isi surat cinta di `letter`
  - Kartu alasan sayang (`reasons`), kata romantis (`quotes`), timeline (`timeline`), janji (`promises`), dan kupon cinta (`coupons`).
- Untuk mengganti foto, cukup simpan foto kalian di folder **`images/`** (misalnya menimpa `foto-1.jpg` sampai `foto-4.jpg`, atau sesuaikan nama filenya di `js/data.js`).
- **Musik Custom (Opsional)**: Secara default website memutar melodi *music box* romantis otomatis. Kalau ingin pakai lagu MP3 sendiri, letakkan file di `audio/lagu.mp3` lalu isi `customAudioFile: "audio/lagu.mp3"` di `js/data.js`.
