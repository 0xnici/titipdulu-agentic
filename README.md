# TitipDulu Agentic

Agen belanja lokal yang mengoordinasikan beberapa dapur rumahan dengan izin
pengguna, dan tetap berfungsi penuh tanpa API key.

Satu permintaan makan malam berubah menjadi keranjang lintas warung: agen
memuat agent network tiga situs peer di browser pengunjung sesudah consent,
membandingkan menu/harga/slot dari data peer, menyusun keranjang dalam budget,
lalu berhenti di konfirmasi sebelum site action order demo.

## Struktur

- `index.html` — situs utama + runtime browser + planner + keranjang + BYOK opsional
- `agent-manifest.json`, `titipdulu.network.json` — network publik TitipDulu
- `peers/dapur-sari/`, `peers/warung-bimo/`, `peers/rumah-laras/` — tiga situs
  peer, masing-masing halaman sendiri + `agent-manifest.json` + network JSON

## Jalan lokal

Sajikan folder ini dengan static server apa pun, buka `index.html`, klik
"Minta agen bandingkan", beri consent, peer dimuat, planner menyusun keranjang,
konfirmasi order demo.

## Conformance MVP 0.3

- [x] Manifest publik menamai network, front agent, lokasi definisi
- [x] Network definition JSON data-only, instruksi publik
- [x] Runtime browser memuat peer sesudah consent eksplisit
- [x] Peer berjalan di browser pemanggil, kunci BYOK tidak dikirim ke peer
- [x] Site action order hanya sesudah konfirmasi user
- [x] Mode demo penuh tanpa kunci; BYOK OpenAI-compatible opsional
- [ ] Hosting HTTPS publik + CORS header (tahap deploy, menunggu ACC)
- [ ] Video demo <2 menit penjelasan manusia (tahap submit, menunggu ACC)

Planner demo memakai aturan tetap yang transparan, bukan LLM; BYOK adalah jalur opsional untuk model pilihan pengunjung. Data menu adalah data demo milik proyek ini. Tidak ada transaksi nyata.
