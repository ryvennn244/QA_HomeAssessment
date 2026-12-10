# Log Diskusi AI — QA Assessment Workshop Mini (`WS-A`)
- Nama Artificial inteligent: Gemini
- **Lingkungan Pengujian**: Build `QA-rc1` | Desktop | Chromium `128.0` | Viewport `1366×768`
- **Status Paket Uji Baru**: `Belum dijalankan`

---

## Sesi 1 — Evaluasi Observasi (`O01–O03`) & Dua Bug Report Terpisah

- **Bagian yang Dibantu**: Bagian 3 (Evaluasi Observasi dan Dua Bug Report).
- **Ringkasan Tujuan**: Membandingkan rekaman observasi `O01–O03` dengan requirement (`RQ01–RQ08`) untuk memberi verdict (`sesuai`, `penyimpangan`, atau `belum cukup bukti`), lalu menyusun dua bug report terpisah dari penyimpangan yang ditemukan berdasarkan rekaman packet (bukan pengujian sendiri).

### Prompt Relevan (Sesi 1)
> Bandingkan O01–O03 dengan requirement, beri verdict tiap observasi (sesuai, penyimpangan, atau belum cukup bukti) dengan alasan singkat, lalu tulis dua bug report terpisah dari penyimpangan yang ditemukan (judul, build/lingkungan, prasyarat/fixture, input persis termasuk spasi, langkah reproduksi, expected vs actual, requirement/bukti, dampak, dan batas reproduksi) berdasarkan rekaman packet tanpa memecah satu rangkaian gejala menjadi banyak bug.

### Respons Relevan (Sesi 1)
- **Verdict Observasi**:
  - `O01`: **Penyimpangan** — jumlah `5` kursi pada `WS-A` ditolak dengan pesan *"Jumlah hanya boleh 1 sampai 4"*, melanggar batas atas `1–5` (`RQ02`) dan perilaku reservasi valid (`RQ05`).
  - `O02`: **Penyimpangan** — kode `' p001 '` (dengan spasi awal/akhir dan huruf kecil) lolos dari normalisasi dan anti-duplikasi sehingga tercatat berdampingan dengan `P001` serta mengurangi sisa kursi (`RQ01`, `RQ04`, `RQ06`).
  - `O03`: **Sesuai** — jumlah `3` kursi saat sisa kursi `2` ditolak dengan pesan *"Kursi tidak mencukupi, tersisa 2"* dan sisa kursi tetap `2`, sesuai `RQ03` dan `RQ06`.
- **Dua Bug Report Terpisah**:
  - **`BUG-01` (Penolakan Reservasi Jumlah 5 Kursi)**: Build `QA-rc1`, Desktop, Chromium `128.0`, viewport `1366×768`; fixture `FX-A` (`WS-A`, kapasitas `8`, sisa `8`, record `[]`); input kode `P002`, jumlah `5`, klik **Daftar** satu kali. *Expected*: diterima, ID unik + jumlah `5`, sisa kursi jadi `3`, 1 record aktif. *Actual*: ditolak dengan pesan *"Jumlah hanya boleh 1 sampai 4"*, konfirmasi berhasil `Tidak`, sisa kursi `8`, record `[]`. Bukti rekaman `O01` (`RQ02`, `RQ05`); dampak memblokir batas atas `5` kursi; batas reproduksi satu percobaan packet, tanpa retest atau akar sebab.
  - **`BUG-02` (Gagal Normalisasi & Anti-Duplikasi `' p001 '`)**: Build `QA-rc1`, Desktop, Chromium `128.0`, viewport `1366×768`; fixture `FX-B` (`WS-A`, kapasitas `8`, sisa `7`, ada `B001`/`P001`); input kode `' p001 '` (spasi awal/akhir + `p` kecil), jumlah `2`, klik **Daftar** satu kali. *Expected*: ditolak karena duplikasi kode ternormalisasi `P001` pada `WS-A`, sisa kursi tetap `7`, tanpa record baru. *Actual*: berhasil (*"Reservasi B002 berhasil, 2 kursi"*), konfirmasi berhasil `Ya`, sisa kursi jadi `5`, record `B002` (`p001`, jumlah `2`) tercatat bersama `B001`. Bukti rekaman `O02` (`RQ01`, `RQ04`, `RQ06`); dampak potensi duplikasi data peserta dan pengurangan sisa kursi; batas reproduksi satu percobaan packet, mekanisme/urutan validasi tidak tersedia.

### Pemeriksaan Satu Klaim Penting
- **Klaim yang Diperiksa**: `O03` (ditolaknya pemesanan `3` kursi saat sisa kursi `2`) dianggap penyimpangan/bug karena muncul pesan penolakan.
- **Bukti Packet**: Pada `O03` (`FX-C`, `QA-rc1`, sisa kursi `2`), input `P002` dan jumlah `3` ditolak dengan pesan *"Kursi tidak mencukupi, tersisa 2"*, konfirmasi berhasil `Tidak`, sisa kursi tetap `2`, dan record aktif tetap `B003` serta `B004`.
- **Keputusan**: **Menolak** klaim tersebut.
- **Alasan**: Permintaan melebihi sisa kursi wajib ditolak dan sisa kursi tidak boleh menjadi negatif atau berubah (`RQ03`, `RQ06`), sehingga hasil pada `O03` sudah sesuai requirement.

---

## Sesi 2 — Severity & Priority, Retest/Regression (`CH01`) dan Evaluasi 4 Klaim AI

- **Bagian yang Dibantu**: Bagian 4 (`README.md` — Severity dan Priority), Bagian 5 (`README.md` — Retest dan Regression), dan Bagian 6 (`README.md` — Evaluasi Saran AI).
- **Ringkasan Tujuan**: Menetapkan *severity* dan *priority* sementara secara terpisah beserta urutan penanganan dan informasi pengubah priority; menyusun 4 test case retest/regression berurutan berdasarkan risiko (tetap `Belum dijalankan`) beserta pembeda, satu risiko tersisa, dan syarat terima; serta mengevaluasi empat klaim AI (`AI-1` s.d. `AI-4`).

### Prompt Relevan (Sesi 2)
> Untuk dua bug report, usulkan severity dan priority sementara secara terpisah, dampak fungsi/data, urutan penanganan, dan satu informasi tambahan pengubah priority. Lalu berdasarkan CH01, pilih 4 dari 10 test case (2 retest, 2 regression) berurutan berdasarkan risiko (tetap belum dijalankan), jelaskan pembeda retest vs regression, satu risiko tersisa, dan syarat terima. Terakhir, evaluasi AI-1 s.d. AI-4 (keputusan setuju/tidak setuju/belum cukup bukti, alasan, kode requirement/observasi/aturan, dan koreksi yang lebih tepat).

### Respons Relevan (Sesi 2)
- **Triage Sementara**:
  - `BUG-02`: Severity `S2` (Mayor), Priority `P1` — urutan **1** karena berdampak pada integritas/keunikan data peserta dan konsistensi state reservasi pada `WS-A`; priority dapat berubah jika dipastikan kode terduplikasi diblokir sebelum penyimpanan/commit.
  - `BUG-01`: Severity `S2` (Mayor), Priority `P2` — urutan **2** karena memblokir skenario batas atas `5` kursi (`RQ02`) tanpa merusak data aktif yang ada; priority dapat berubah bila ada kebutuhan/kasus uji nyata pada `WS-A` yang mewajibkan reservasi `5` kursi.
- **Retest & Regression (`CH01` — Status: `Belum dijalankan`)**:
  - Urutan berdasarkan risiko: `TESTCASE-006` (retest `BUG-02`), `TESTCASE-002` (retest `BUG-01`), `TESTCASE-008` (regression penolakan saat jumlah melebihi sisa kursi di `FX-C`), dan `TESTCASE-007` (regression reservasi tepat sisa kursi hingga `0` di `FX-C`).
  - Retest menguji ulang langsung bug yang diperbaiki (`BUG-02`, `BUG-01`), sedangkan regression memeriksa area terkait (`shared validator` dan jalur penyimpanan/kapasitas pada `WS-A`) agar tidak terkena efek samping. Risiko tersisa: variasi format/normalisasi kode lain atau skenario setelah sisa kursi habis (`0`). Syarat terima: seluruh 4 case dijalankan pada build `CH01` dengan hasil sesuai ekspektasi dan tanpa bug baru sebelum rekomendasi penutupan bug/rilis ke owner.
- **Evaluasi `AI-1` s.d. `AI-4`**: Keempat klaim diberi keputusan **Tidak setuju** beserta dasar (`RQ02–RQ06`, `O01`, `CH01`, `R02–R04`) dan koreksi bahwa batas valid saja tidak menggantikan tes negatif/kapasitas/duplikasi, pesan error tidak otomatis `S1`/`P0` maupun menentukan priority, patch `CH01` wajib diverifikasi retest/regression, dan status tanpa eksekusi harus tetap `Belum dijalankan`.
