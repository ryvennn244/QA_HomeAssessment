# QA Assessment: Sistem Reservasi Kursi Workshop Mini (WS-A)

- **Environment**: Build `QA-rc1` | Desktop | Chromium `128.0` | Viewport `1366×768`
- **Status Paket Uji Baru**: `Belum dijalankan`

---

## 1. Ringkasan Requirement, Klarifikasi & Asumsi

| Kode | Ringkasan Aturan / Requirement | Catatan Klarifikasi & Asumsi |
| :--- | :--- | :--- |
| **RQ01** | **Validasi Kode Peserta**: Wajib diisi, format 1 huruf `A–Z` diikuti 3 digit angka `0–9` (contoh: `P001`), dinormalisasi (`trim` spasi awal/akhir & `uppercase`), tanpa spasi di tengah. | Spasi di awal/akhir dipangkas sebelum validasi; spasi di tengah (misal `'P 002'`) dianggap tidak valid. Tanpa nama, email, atau nomor telepon. |
| **RQ02** | **Batas Jumlah Kursi**: Nilai bilangan bulat antara minimum `1` hingga maksimum `5` kursi per transaksi (inklusif). | Kosong, bukan angka, pecahan, `0`, negatif, atau `> 5` wajib ditolak. Notasi ilmiah dan pemisah lokal di luar scope. |
| **RQ03** | **Ketersediaan Kursi**: Jumlah kursi yang dipesan tidak boleh melebihi sisa kursi workshop yang tersedia saat diproses. | Sisa kursi tidak boleh menjadi negatif; pemesanan tepat sama dengan sisa kursi (hingga sisa `0`) diperbolehkan. |
| **RQ04** | **Anti-Duplikasi**: Satu kode peserta ternormalisasi hanya dapat terdaftar satu kali pada workshop yang sama (`WS-A`). | Pengecekan duplikasi mencocokkan `workshop` DAN `kode normalisasi` setelah proses `trim` dan `uppercase`. |
| **RQ05** | **Perilaku Sukses**: Menampilkan konfirmasi dengan ID unik baru & jumlah kursi, mengurangi sisa kursi sesuai jumlah, dan menambah 1 record aktif. | ID baru cukup dipastikan tidak kosong dan berbeda dari ID yang sudah ada pada fixture; state diperbarui secara atomik. |
| **RQ06** | **Perilaku Penolakan**: Menampilkan pesan gagal yang relevan tanpa konfirmasi sukses; sisa kursi dan daftar record aktif tidak berubah. | Urutan validasi saat > 1 kesalahan belum ditentukan. Tes negatif terisolasi mengubah satu kondisi utama sementara kondisi lain valid. |
| **RQ07** | **Batasan Ruang Lingkup**: Satu formulir reservasi workshop (`WS-A`) dengan tombol **Daftar**, daftar record aktif, dan indikator sisa kursi pada `QA-rc1`. | Ubah/batal reservasi, pembayaran, login, ekspor, notifikasi eksternal, uji konkurensi penuh, dan aksesibilitas menyeluruh di luar scope wajib. |
| **RQ08** | **Kondisi Awal (Fixture)**: `FX-A` (`WS-A`, sisa `8`, record `[]`), `FX-B` (`WS-A`, sisa `7`, ada `B001`/`P001`), `FX-C` (`WS-A`, sisa `2`, ada `B003` & `B004`). | Setiap test case wajib di-reset ke fixture masing-masing tanpa mewarisi perubahan state dari case lain. Bukti dari UI/record/pesan tanpa akses DB. |

---

## 2. Rancangan 10 Test Case (`TESTCASE-001` s.d. `TESTCASE-010`)

- **Prosedur Reset Umum**: Setiap pengujian dimulai dari kondisi reset ke fixture yang sesuai (`FX-A`: `WS-A`, sisa `8`, record `[]`; `FX-B`: `WS-A`, sisa `7`, ada `B001`/`P001`; `FX-C`: `WS-A`, sisa `2`, ada `B003` & `B004`) pada `WS-A` tanpa mewarisi perubahan dari case lain.

| Testcase ID | Scenario | Test Case Step | Expected Result | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TESTCASE-001** | Batas bawah jumlah kursi valid | Reset `FX-A`; buka formulir `WS-A`, isi kode `P002` dan jumlah `1`, klik **Daftar** satu kali. | Konfirmasi berhasil menyebut ID unik baru dan jumlah `1`; sisa kursi jadi `7`; 1 record aktif (`P002`, jumlah `1`). | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-002** | Batas atas jumlah kursi valid | Reset `FX-A`; buka formulir `WS-A`, isi kode `P002` dan jumlah `5`, klik **Daftar** satu kali. | Konfirmasi berhasil menyebut ID unik baru dan jumlah `5`; sisa kursi jadi `3`; 1 record aktif (`P002`, jumlah `5`). | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-003** | Jumlah di bawah batas minimum | Reset `FX-A`; buka formulir `WS-A`, isi kode `P002` dan jumlah `0`, klik **Daftar** satu kali. | Ditolak dengan pesan gagal relevan (tanpa konfirmasi berhasil); sisa kursi tetap `8`; record tetap `[]`. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-004** | Jumlah di atas batas maksimum | Reset `FX-A`; buka formulir `WS-A`, isi kode `P002` dan jumlah `6`, klik **Daftar** satu kali. | Ditolak dengan pesan gagal relevan (tanpa konfirmasi berhasil); sisa kursi tetap `8`; record tetap `[]`. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-005** | Normalisasi kode peserta valid | Reset `FX-A`; buka formulir `WS-A`, isi kode `' p002 '` dan jumlah `1`, klik **Daftar** satu kali. | Konfirmasi berhasil menyebut ID unik baru dan jumlah `1`; kode tersimpan sebagai `P002`; sisa kursi jadi `7`. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-006** | Duplikasi kode setelah normalisasi | Reset `FX-B`; buka formulir `WS-A`, isi kode `' p001 '` dan jumlah `2`, klik **Daftar** satu kali. | Ditolak karena duplikasi kode normalisasi `P001` pada `WS-A`; pesan gagal relevan muncul; sisa kursi tetap `7`; tidak ada record baru. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-007** | Jumlah tepat sama dengan sisa kursi | Reset `FX-C`; buka formulir `WS-A`, isi kode `P002` dan jumlah `2`, klik **Daftar** satu kali. | Konfirmasi berhasil menyebut ID unik baru dan jumlah `2`; sisa kursi jadi `0`; 1 record baru (`P002`, jumlah `2`) ditambahkan. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-008** | Jumlah melebihi sisa kursi | Reset `FX-C`; buka formulir `WS-A`, isi kode `P002` dan jumlah `3`, klik **Daftar** satu kali. | Ditolak karena melebihi sisa kursi; pesan gagal relevan tampil (tanpa konfirmasi berhasil); sisa kursi tetap `2` (tidak negatif); record tidak bertambah. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-009** | Format kode dengan spasi di tengah | Reset `FX-A`; buka formulir `WS-A`, isi kode `'P 002'` dan jumlah `1`, klik **Daftar** satu kali. | Ditolak karena spasi di tengah tidak valid; pesan gagal relevan tampil; sisa kursi tetap `8`; record tetap `[]`. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |
| **TESTCASE-010** | Kode peserta kosong | Reset `FX-A`; buka formulir `WS-A`, kosongkan kode peserta dan isi jumlah `2`, klik **Daftar** satu kali. | Ditolak karena kode wajib diisi; pesan gagal relevan tampil; sisa kursi tetap `8`; record tetap `[]`. | Belum dijalankan (tidak ada eksekusi) | Belum dijalankan |

---

## 3. Observasi & Laporan Bug

### 3A. Verdict Observasi (`O01`–`O03`)

| Kode Observasi | Ringkasan Observasi | Verdict |
| :--- | :--- | :--- |
| **O01** | Pemesanan jumlah `5` kursi pada `WS-A` ditolak sistem dengan pesan *"Jumlah hanya boleh 1 sampai 4"* padahal masih dalam batas valid (`1–5`). | **Bug (`BUG-01`)** |
| **O02** | Input kode peserta dengan spasi dan huruf kecil (`' p001 '`) melewati proses normalisasi dan lolos dari pengecekan anti-duplikasi. | **Bug (`BUG-02`)** |
| **O03** | Pemesanan jumlah `3` kursi saat sisa kursi tinggal `2` ditolak sistem dengan pesan *"Kursi tidak mencukupi, tersisa 2"* dan sisa kursi tetap `2`. | **Valid / Sesuai** |

### 3B. Bug Report (`BUG-01` & `BUG-02`)

#### `BUG-01` — Penolakan Reservasi Jumlah 5 Kursi pada `WS-A`
- **Judul**: Pemesanan jumlah 5 kursi pada `WS-A` ditolak dengan pesan *"Jumlah hanya boleh 1 sampai 4"*.
- **Build / Lingkungan**: Build `QA-rc1`, Desktop, Chromium `128.0`, viewport `1366×768`.
- **Prasyarat / Fixture**: Reset ke `FX-A` (`WS-A`, kapasitas `8`, sisa kursi `8`, record aktif `[]`).
- **Input Persis**: Kode peserta `P002`, Jumlah `5`.
- **Langkah Reproduksi**:
  1. Reset ke `FX-A` lalu buka formulir `WS-A`.
  2. Isi Kode peserta `P002` dan Jumlah `5`.
  3. Klik tombol **Daftar** satu kali.
  4. Catat pesan, indikator sisa kursi, dan daftar record aktif.
- **Expected vs Actual**:
  - *Expected*: Reservasi berhasil, muncul konfirmasi dengan ID unik baru dan jumlah `5`, sisa kursi berkurang menjadi `3`, dan tercatat 1 record aktif (`P002`, jumlah `5`).
  - *Actual*: Ditolak dengan pesan *"Jumlah hanya boleh 1 sampai 4"*, konfirmasi berhasil `Tidak`, sisa kursi tetap `8`, dan record tetap `[]`.
- **Requirement / Bukti**: Melanggar `RQ02` (batas atas `5` inklusif) dan `RQ05`; sumber bukti dari rekaman packet `O01` (bukan pengujian mandiri).
- **Dampak & Batas Reproduksi**: Memblokir pemesanan batas atas `5` kursi pada `WS-A`; hanya berdasarkan satu percobaan dalam packet `O01`, belum ada retest maupun informasi akar sebab.

#### `BUG-02` — Kegagalan Normalisasi & Anti-Duplikasi Kode Peserta `' p001 '`
- **Judul**: Kode peserta `' p001 '` tidak dinormalisasi menjadi `P001` sehingga lolos pengecekan duplikasi dan mengurangi sisa kursi pada `WS-A`.
- **Build / Lingkungan**: Build `QA-rc1`, Desktop, Chromium `128.0`, viewport `1366×768`.
- **Prasyarat / Fixture**: Reset ke `FX-B` (`WS-A`, kapasitas `8`, sisa kursi `7`, record aktif `ID B001 | kode P001 | jumlah 1 | status aktif`).
- **Input Persis**: Kode peserta `' p001 '` (satu spasi di awal dan akhir, huruf `p` kecil), Jumlah `2`.
- **Langkah Reproduksi**:
  1. Reset ke `FX-B` lalu buka formulir `WS-A`.
  2. Isi Kode peserta `' p001 '` dan Jumlah `2`.
  3. Klik tombol **Daftar** satu kali.
  4. Catat pesan, indikator sisa kursi, dan daftar record aktif.
- **Expected vs Actual**:
  - *Expected*: Ditolak karena duplikasi kode ternormalisasi `P001` pada `WS-A`, pesan gagal relevan tampil, sisa kursi tetap `7`, dan tidak ada record baru (`RQ04`, `RQ06`).
  - *Actual*: Berhasil dengan pesan *"Reservasi B002 berhasil, 2 kursi"*, konfirmasi berhasil `Ya`, sisa kursi turun menjadi `5`, dan muncul `ID B002 | kode p001 | jumlah 2 | status aktif` berdampingan dengan `B001`.
- **Requirement / Bukti**: Melanggar `RQ01` (normalisasi `trim` & `uppercase`), `RQ04` (anti-duplikasi berdasarkan kode ternormalisasi), dan `RQ06`; sumber bukti dari rekaman packet `O02` (bukan pengujian mandiri).
- **Dampak & Batas Reproduksi**: Memungkinkan kode setara (`' p001 '`) tercatat ganda pada `WS-A` dan mengurangi sisa kursi; hanya berdasarkan satu percobaan dalam packet `O02`, mekanisme implementasi dan urutan validasi tidak tersedia.

---

## 4. Triage Bug (Severity & Priority Sementara)

| Bug ID | Severity (Sementara) | Priority (Sementara) | Dampak Fungsi / Data | Urutan Penanganan |
| :--- | :--- | :--- | :--- | :--- |
| **BUG-02** | `S2` (Major) | `P1` (High) | Normalisasi spasi/huruf kecil terlewat sehingga pengecekan duplikasi kode peserta gagal dan berpotensi menimbulkan data ganda/tidak konsisten pada `WS-A`. | **1 (Pertama)** — berdampak langsung pada integritas/keunikan data peserta dan konsistensi state reservasi. |
| **BUG-01** | `S2` (Major) | `P2` (Medium) | Input jumlah kursi `5` (batas atas valid pada `RQ02`) ditolak sehingga reservasi batas atas gagal diproses pada `WS-A`, tanpa merusak data yang sudah ada. | **2 (Kedua)** — memblokir skenario valid batas atas, namun tidak merusak konsistensi data record aktif yang ada. |

---

## 5. Rencana Retest dan Regression (`CH01`)

- **Status Seluruh Rencana Uji**: `Belum dijalankan` (belum ada build baru maupun hasil eksekusi patch `CH01`).

1. **`TESTCASE-006` — Retest (`BUG-02`)**: Memverifikasi bahwa input `' p001 '` pada `FX-B` dinormalisasi menjadi `P001` dan ditolak sebagai duplikat pada `WS-A` tanpa menambah record baru.
2. **`TESTCASE-002` — Retest (`BUG-01`)**: Memverifikasi bahwa input jumlah `5` pada `FX-A` diterima sesuai batas atas `RQ02`, memperbarui sisa kursi menjadi `3`, dan mencatat 1 record aktif.
3. **`TESTCASE-008` — Regression (Validasi Sisa Kursi)**: Memastikan perubahan pada `shared validator` di `CH01` tidak merusak penolakan jumlah `3` saat sisa kursi tinggal `2` pada `FX-C`, sehingga sisa kursi tetap `2` dan tanpa record tambahan.
4. **`TESTCASE-007` — Regression (Batas Habis Sisa Kursi)**: Memastikan pemesanan tepat sisa kursi (`2` kursi pada `FX-C`) tetap berjalan normal menjadi sisa kursi `0` dan mencatat 1 record baru setelah patch `CH01`.

- **Pembeda Retest vs Regression**: **Retest** (`TESTCASE-006`, `TESTCASE-002`) menguji ulang secara langsung perilaku yang sebelumnya gagal (`BUG-02` dan `BUG-01`) setelah `CH01` diterapkan; **Regression** (`TESTCASE-008`, `TESTCASE-007`) memastikan area fungsional terkait pada `shared validator` dan jalur penyimpanan reservasi (batas sisa kursi dan transisi ke `0`) tidak mengalami efek samping.
- **Satu Risiko Tersisa**: Variasi input di luar empat case tersebut (misalnya normalisasi kode dengan variasi kombinasi kapitalisasi/spasi lain atau transaksi lanjutan setelah sisa kursi mencapai `0`) belum tercakup penuh dalam paket empat case ini.
- **Kriteria Tindak Lanjut / Syarat Terima**: Keempat case (`TESTCASE-006`, `TESTCASE-002`, `TESTCASE-008`, `TESTCASE-007`) wajib dijalankan pada build yang memuat `CH01` dengan seluruh *expected result* terpenuhi dan tanpa muncul cacat baru pada *actual result* sebelum rekomendasi penutupan bug atau rilis diajukan ke owner.

---

## 6. Evaluasi Saran AI

| Klaim AI | Keputusan | Alasan | Kode Requirement / Observasi / Aturan | Koreksi yang Lebih Tepat |
| :--- | :--- | :--- | :--- | :--- |
| **AI-1**: Jika jumlah `1` dan `5` sudah diuji, seluruh validasi jumlah, kapasitas dan duplikasi sudah tercakup, tes negatif tidak diperlukan. | **Tidak setuju** | Pengujian batas valid (`1` dan `5`) tidak memverifikasi penolakan nilai di luar rentang, batas sisa kursi (`RQ03`), maupun anti-duplikasi setelah normalisasi (`RQ04`). | `RQ02`, `RQ03`, `RQ04`, `RQ06` | Tes negatif dan batas kapasitas/duplikasi tetap wajib diuji (`0`, `6`, duplikasi ternormalisasi, serta jumlah melebihi sisa kursi). |
| **AI-2**: `O01` pasti Severity `S1` dan Priority `P0` karena ada pesan error. Severity otomatis menentukan priority. | **Tidak setuju** | Kemunculan pesan error pada `O01` terjadi pada batas atas `5` kursi (tidak melumpuhkan seluruh sistem), dan *severity* (dampak cacat) tidak otomatis menentukan *priority* (urgensi penanganan). | `O01`, `RQ02`, `R03`, `R04` | Evaluasi *severity* (`S2`) dan *priority* (`P2`) secara terpisah berdasarkan dampak fungsi/data dan konteks bisnis, bukan sekadar adanya pesan error. |
| **AI-3**: Pengembang sudah mengusulkan patch `CH01`, jadi dua bug dapat langsung ditutup tanpa retest dan regression. | **Tidak setuju** | Usulan patch `CH01` belum disertai build baru maupun bukti pengujian sehingga belum membuktikan perbaikan berhasil dan bebas regresi. | `CH01`, `O01`, `O02`, `R02` | Lakukan *retest* pada kedua bug dan *regression* pada area terkait setelah build tersedia sebelum merekomendasikan penutupan bug. |
| **AI-4**: AI memperkirakan semua test case akan lolos, sehingga statusnya boleh ditulis `Pass` meskipun belum ada eksekusi. | **Tidak setuju** | Perkiraan atau asumsi AI bukan bukti eksekusi; menuliskan `Pass` tanpa menjalankan test case melanggar aturan integritas pelaporan. | `R02` | Pertahankan status **`Belum dijalankan`** hingga pengujian aktual dieksekusi dan hasilnya diamati secara langsung. |
