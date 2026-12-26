# Cloudstream Extensions Repository

Katalog ekstensi Cloudstream yang mengumpulkan metadata dan tautan distribusi plugin dalam satu berkas `plugins.json`.

## Isi repository

| Berkas | Fungsi |
|---|---|
| `plugins.json` | Daftar metadata plugin dan URL unduhan berkas ekstensi `.cs3`. |
| `README.md` | Dokumentasi struktur, pemeliharaan, dan kebijakan audit repository. |
| `hapus.txt` | Arsip kumulatif metadata plugin yang URL unduhannya terkonfirmasi tidak aktif; plugin yang pulih akan dikembalikan ke katalog. |
| `sumber.txt` | Daftar repository sumber (`repo.json`) yang dipindai untuk menemukan plugin baru. |
| `.github/workflows/audit-plugin-urls.yml` | Otomatisasi audit, pemulihan, sinkronisasi sumber, dan pembaruan dokumentasi setiap hari pukul 03.00 WIB. |

## Struktur metadata plugin

Setiap objek plugin di `plugins.json` dapat memuat properti berikut:

- `name`: nama plugin yang ditampilkan.
- `internalName`: nama internal provider.
- `url`: URL unduhan berkas plugin `.cs3`.
- `repositoryUrl`: repository sumber plugin.
- `fileHash`: hash berkas untuk pemeriksaan integritas.
- `fileSize`: ukuran berkas dalam byte.
- `version`: versi plugin.
- `apiVersion`: versi API plugin.
- `status`: status metadata plugin.
- `language`: bahasa konten.
- `authors`: daftar pembuat plugin.
- `tvTypes`: kategori konten yang didukung.
- `description`: ringkasan fungsi plugin.
- `iconUrl`: URL ikon plugin.

Tidak semua properti harus diasumsikan selalu tersedia. Pertahankan format dan tipe data sesuai skema yang digunakan katalog.

## Kebijakan audit URL

Tujuan audit adalah memastikan bahwa `plugins.json` hanya memuat URL unduhan plugin yang masih dapat diakses dan layak digunakan.

1. Periksa setiap URL `url` secara langsung, ikuti redirect, dan catat URL tujuan akhirnya.
2. Gunakan permintaan GET untuk menguji unduhan. Jika memakai HEAD sebagai pemeriksaan awal, lakukan GET ketika HEAD ditolak atau tidak didukung.
3. Anggap HTTP 200 sebagai indikasi akses berhasil, lalu periksa bahwa respons benar-benar berisi berkas plugin yang masuk akal—bukan halaman HTML error atau halaman challenge.
4. HTTP 404 dan 410 merupakan indikasi kuat bahwa artefak sudah tidak tersedia. Verifikasi ulang sebelum menghapus entri.
5. HTTP 401, 403, 429, timeout, kegagalan DNS, dan gangguan sementara **bukan bukti URL mati**. Tandai sebagai belum dapat dipastikan dan lakukan pemeriksaan ulang.
6. Periksa juga apakah repository sumber masih ada, berganti nama, atau diarsipkan. Status repository sumber tidak otomatis membuktikan URL artefak `.cs3` mati.
7. Untuk setiap entri yang terbukti tidak aktif, catat URL, nama plugin, hasil pemeriksaan, dan tanggal pemeriksaan di `hapus.txt`; kemudian keluarkan entri tersebut dari `plugins.json`.
8. Validasi JSON setelah perubahan. Jangan menghapus entri hanya karena alat pemeriksa tidak dapat membaca format biner.

## Integritas dan pemeliharaan

- Jangan mengubah URL, hash, ukuran, atau metadata plugin berdasarkan perkiraan.
- Jika berkas `.cs3` berhasil diunduh, hitung ulang hash dan ukuran dari berkas aktual sebelum memperbarui metadata.
- Hindari duplikasi `internalName` yang tidak disengaja. Jika ada nama plugin yang sama dari sumber berbeda, verifikasi identitas dan tujuan masing-masing sebelum menggabungkan atau menghapus.
- Simpan perubahan dalam commit yang menjelaskan pekerjaan yang dilakukan.
- Lakukan pemeriksaan ulang berkala karena URL distribusi dan repository sumber dapat berubah.

## Catatan audit

Pemeriksaan inventaris pada 26 Desember 2026 menemukan 39 entri plugin di `plugins.json`. Sejumlah repository sumber terdeteksi berganti nama atau diarsipkan, tetapi kondisi tersebut tidak cukup untuk menyatakan URL unduhan artefak mati.

Pada saat catatan ini dibuat, status HTTP seluruh URL unduhan `.cs3` belum terverifikasi secara langsung. Karena itu, tidak ada entri yang dihapus hanya berdasarkan kegagalan alat membaca berkas biner. `plugins.json` tetap dipertahankan sampai hasil pemeriksaan unduhan memberikan bukti yang memadai.

---

Dokumentasi ini mengikuti kondisi repository yang telah diperiksa dan harus diperbarui setiap kali struktur atau kebijakan katalog berubah.


## Sinkronisasi katalog otomatis

GitHub Actions menjalankan discovery repository dan sinkronisasi setiap hari pukul **03.00 WIB** (20.00 UTC). Discovery berjalan sebagai langkah pertama setelah checkout dan sebelum audit katalog. Workflow juga dapat dijalankan manual melalui tab Actions.

Urutan kerja setiap eksekusi:

1. Memeriksa seluruh URL pada `plugins.json`. Hanya HTTP 404/410 yang terkonfirmasi setelah percobaan ulang yang dipindahkan sebagai objek metadata lengkap ke `hapus.txt`.
2. Memeriksa seluruh URL dalam `hapus.txt`. Paket yang kembali dapat diunduh dan ZIP-nya valid dipulihkan ke `plugins.json`, selama tidak menimbulkan duplikasi.
3. Sebelum audit, mencari repository publik GitHub yang terkait Cloudstream dan memiliki kata kunci `indo` atau `indonesia` pada nama/deskripsi. Hanya repository aktif dengan `repo.json` valid dan `pluginLists` HTTPS yang ditambahkan ke `sumber.txt`; repository yang sudah tercatat tidak ditambahkan ulang.\n4. Membaca setiap URL `repo.json` pada `sumber.txt`, mengikuti `pluginLists`, lalu menambahkan plugin baru yang berstatus aktif, lolos pemeriksaan ZIP, dan tidak tercatat di katalog maupun arsip.
5. Memvalidasi keunikan URL dan `internalName`, memperbarui laporan status otomatis di README, lalu membuat commit jika ada perubahan.

**Kebijakan aman:** HTTP 403, 429, timeout, kegagalan jaringan, respons tidak valid, dan hasil yang belum pasti tidak dianggap sebagai URL mati. Plugin yang belum dapat dipastikan dipertahankan atau tidak ditambahkan sampai lolos pemeriksaan. Duplikasi URL akan mencegah commit. Plugin baru yang `internalName`-nya sudah ada akan dilewati; konflik nama lama hanya dilaporkan agar tidak menghapus provider yang mungkin memang berbeda.

<!-- AUTO-SYNC-STATUS:START -->
## Sinkronisasi otomatis

- Terakhir dijalankan: **2026-12-26 09:17:19 WIB**
- Jadwal: setiap hari pukul **03.00 WIB**.
- Plugin aktif di katalog: **660**
- Repo sumber baru ditemukan: **0**
- Arsip plugin tidak aktif: **10**
- Dipindahkan ke hapus.txt: **0**
- Dipulihkan dari hapus.txt: **0**
- Plugin baru dari sumber: **0**
- Pemeriksaan tidak pasti (tidak dihapus/tidak ditambahkan): **4**
- Daftar sumber gagal dibaca: **12**

Aturan: hanya HTTP 404/410 setelah percobaan ulang yang dipindahkan ke arsip. Timeout, 403, 429, gangguan jaringan, dan respons ZIP tidak valid diperlakukan sebagai belum pasti. Paket baru harus lolos pemeriksaan unduhan dan ZIP. URL harus unik; plugin baru dengan internalName yang sudah ada dilewati. Konflik internalName lama dilaporkan, bukan dihapus otomatis.

Lihat [plugins.json](plugins.json), [hapus.txt](hapus.txt), [sumber.txt](sumber.txt), dan [workflow](.github/workflows/audit-plugin-urls.yml).
<!-- AUTO-SYNC-STATUS:END -->

<!-- AUTO-WORKFLOW-FINAL:START -->
## Status akhir workflow harian

- Pemeriksaan terakhir: **2026-12-26 09:17:26 WIB**
- Sinkronisasi katalog: **SUCCESS**
- Quality gate: **SUCCESS — ADA TEMUAN**
- Status keseluruhan: **PERLU PERHATIAN**
- [Detail GitHub Actions run #51882619681](https://github.com/ic-wan/cloudstream_repo/actions/runs/51882619681)
- [Indeks kategori setiap URL](kategori.json)

**Hasil pemeriksaan kualitas terakhir:**
- Paket diperiksa: **660**
- Lulus validasi statis: **657**
- Gagal validasi statis: **3**
- Peringatan metadata: **160**
- Perbaikan metadata: **0**
- Konflik provider: **5**
- Duplikat identik dibersihkan: **0**
- URL dikategorikan: **660**
- URL perlu tinjauan kategori: **46**
- Distribusi kategori: **Anime & Donghua=328; Film & Serial=432; TV & Live=52; Dokumenter=24; Musik=2; Lainnya=46**

Catatan: pemeriksaan kompatibilitas yang dijalankan otomatis bersifat statis. Plugin belum dinyatakan teruji runtime di aplikasi Android Cloudstream.
<!-- AUTO-WORKFLOW-FINAL:END -->
