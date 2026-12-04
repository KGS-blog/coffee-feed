# Kurasi Kalender Event (mevo_events.json)

Feed ini dipakai portal Kabar Kopi (`Update-Coffee-Data`) untuk halaman
`/kalender-event-kopi/`. Hanya bagian `events` yang ditampilkan;
`candidates` selalu menunggu review dan **tidak pernah** langsung tayang.

## Aturan mainkan kandidat → events

1. Kandidat hanya layak dipromosikan bila punya `date_candidates` yang
   jelas **tanggal pelaksanaan acara** — bukan tanggal terbit artikel.
   Kandidat tanpa `date_candidates` tetap di antrian.
2. Buka `source_url` dan verifikasi: nama acara, tanggal, lokasi,
   penyelenggara. Bila artikel hanya menyebut tanggal terbit →
   tandai `status: "NOT_AN_EVENT"` + alasan.
3. Event nyata yang tidak dipromosikan (skala terlalu kecil / sudah
   lewat) → `status: "REVIEWED_SKIPPED"` + alasan.
4. Bentrok data → `status: "DATE_CONFLICT"`.
5. Event yang dipromosikan **dihapus** dari `candidates` dan ditambahkan
   ke `events` dengan field lengkap:
   `id` (`event-` + 16 hex), `name`, `start_date`, `end_date`,
   `location`, `country`, `organizer`, `category`
   (`Coffee-related event` / `Coffee / Cafe / F&B Expo` / `Coffee Expo`),
   `date_status` (`SOURCE_EXTRACTED` / `SOURCE_CONFIRMED`),
   `sources` (`url`, `kind`: `official`/`news`/`growth_article`,
   opsional `document_id`), `date_basis` (teks tanggal asli),
   `note`, `last_verified_at` (ISO timestamp verifikasi).
6. Perbarui `updated_at` di root. Jangan mengubah event yang sudah ada
   kecuali ada sumber yang mengoreksi tanggalnya (cantumkan sumber
   koreksi di `sources`).
7. Portal menarik feed ini harian; `last_verified_at` per entri itulah
   yang ditampilkan ke pembaca sebagai "Diverifikasi …".

## Duplikat

Portal juga punya `data/mevo-event-overrides.json` (entri hasil review
lokal). Sebelum menambah event baru, cek overrides — jangan buat dua
entri untuk acara yang sama (kasus: KKSI XVIII).

## Cadensi yang disarankan

- Review kandidat **minimal sebulan sekali** atau setiap ada batch
  kandidat baru.
- Segarkan `last_verified_at` event yang masih akan datang setiap
  ~60 hari dengan membuka ulang sumbernya.
