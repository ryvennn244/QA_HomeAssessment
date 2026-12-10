# Log Percakapan AI Assessment (`AI-CHAT.md`)

## Informasi Umum & Metadata Assessment
* **Nama AI yang Digunakan:** Gemini
* **Lingkungan Pengujian (Label Simulasi R01):** Build `QA-rc1` | Perangkat Desktop | Browser Chromium `128.0` | Viewport `1366×768`
* **Status Pengujian:**
  * Observasi `O01–O03`: Rekaman sintetis dari *packet assessment* (bukan eksekusi mandiri).
  * Rancangan `TESTCASE-001` s.d. `TESTCASE-010` & Rencana Uji `CH01`: **Belum dijalankan** (tidak ada eksekusi mandiri, klaim reproduksi, maupun status `Pass/Fail` fiktif sesuai R02).

## Pembagian Pengerjaan (Manusia vs. AI)
* **Dikerjakan Secara Mandiri (Peserta / QA):**
  * **Bagian 1:** Merangkum *requirement* (`RQ01–RQ08`), klarifikasi, dan asumsi cakupan pengujian.
  * **Bagian 2:** Merancang 10 *test case* terisolasi (`TESTCASE-001` s.d. `TESTCASE-010`) dan status `Belum dijalankan`.
  * **Verifikasi Akhir:** Meninjau ulang seluruh keluaran AI agar sesuai dengan batasan aturan `R01–R06` dan fakta *packet* sebelum disusun ke dalam `README.md`.
* **Dikerjakan dengan Bantuan AI (Gemini) melalui Prompt Terstruktur:**
  * **Bagian 3:** Membandingkan observasi `O01–O03` dengan *requirement* dan menyusun dua *bug report* terpisah (`BUG-01` dan `BUG-02`).
  * **Bagian 4:** Melakukan *triage* *severity* dan *priority* sementara secara terpisah beserta urutan penanganan dan informasi pengubah *priority*.
  * **Bagian 5:** Memilih dan mengurutkan 4 dari 10 *test case* yang sudah ada untuk rencana *retest* & *regression* berdasarkan catatan perubahan `CH01`.
  * **Bagian 6:** Mengevaluasi 4 klaim/saran AI (`AI-1` s.d. `AI-4`).

---

## Riwayat Percakapan AI
### Bagian 3: Evaluasi Observasi (`O01–O03`) dan Pembuatan Dua Bug Report
#### Prompt (User)
> Bandingkan `O01–O03` dengan requirement, beri verdict tiap observasi (`sesuai`, `penyimpangan`, atau `belum cukup bukti`) dengan alasan singkat, lalu tulis dua bug report terpisah dari penyimpangan yang ditemukan berdasarkan rekaman packet (bukan pengujian sendiri), lengkap dengan judul, build/lingkungan, prasyarat/fixture, input persis termasuk spasi, langkah reproduksi, expected vs actual, requirement/bukti, dampak, dan batas reproduksi. Jangan memecah satu rangkaian gejala menjadi banyak bug.

#### Respons (AI)
**1. Perbandingan Observasi (`O01–O03`) dengan Requirement**
| Observasi | Input & Kondisi Awal | Perilaku yang Diharapkan (Requirement) | Hasil Aktual dalam Rekaman | Verdict | Alasan Singkat |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **O01** | Fixture: `FX-A` (WS-A, sisa 8, record `[]`)<br>Kode: `P002`<br>Jumlah: `5` | **RQ02 & RQ05:** Nilai bulat `5` termasuk batas atas valid (1–5) dan $\le$ sisa kursi (8). Reservasi wajib diterima, menghasilkan 1 record aktif baru dengan ID unik, dan mengurangi sisa kursi menjadi `3`. | Ditolak dengan pesan *"Jumlah hanya boleh 1 sampai 4."*; konfirmasi berhasil: *Tidak*; sisa kursi tetap `8`; record aktif `[]`. | **Penyimpangan** | Sistem menolak nilai batas atas valid (`5`) yang diizinkan oleh RQ02 dan gagal memproses pemesanan sesuai RQ05. |
| **O02** | Fixture: `FX-B` (WS-A, sisa 7, ada `B001 \| P001 \| 1`)<br>Kode: `' p001 '` (1 spasi awal & akhir, huruf kecil)<br>Jumlah: `2` | **RQ01, RQ04 & RQ06:** Input `' p001 '` dinormalisasi menjadi `P001` (trim spasi awal/akhir + kapital), lalu terdeteksi duplikat dengan `B001` pada `WS-A`. Permintaan wajib ditolak tanpa menambah record atau mengurangi sisa kursi (`7`). | Diterima dengan pesan *"Reservasi B002 berhasil, 2 kursi."*; konfirmasi berhasil: *Ya*; sisa kursi berkurang menjadi `5`; record baru tercatat dengan kode mentah `' p001 '`. | **Penyimpangan** | Sistem gagal menormalisasi kode peserta (RQ01) dan meloloskan reservasi ganda untuk kode ternormalisasi yang sama pada satu workshop (RQ04). |
| **O03** | Fixture: `FX-C` (WS-A, sisa 2, ada `B003` & `B004` total 6 kursi)<br>Kode: `P002`<br>Jumlah: `3` | **RQ03 & RQ06:** Jumlah `3` melebihi sisa kursi (`2`). Permintaan wajib ditolak dengan pesan alasan relevan; konfirmasi berhasil tidak tampil; sisa kursi tetap `2` (tidak negatif); record tidak bertambah. | Ditolak dengan pesan *"Kursi tidak mencukupi, tersisa 2."*; konfirmasi berhasil: *Tidak*; sisa kursi tetap `2`; record aktif tetap 2 record (`B003`, `B004`). | **Sesuai** | Penolakan jumlah yang melebihi sisa kursi (`3 > 2`) beserta penjagaan state (sisa kursi dan daftar record tidak berubah) sepenuhnya memenuhi RQ03 dan RQ06. |

**2. Laporan Bug (Bug Reports)**
* **BUG-01: Validasi jumlah kursi menolak input batas atas valid `5` pada workshop `WS-A`**
  * **Build / Lingkungan:** Build `QA-rc1` | Perangkat Desktop | Browser Chromium `128.0` | Viewport `1366×768` (lingkungan simulasi sintetis R01)
  * **Prasyarat / Fixture:** Reset state ke `FX-A` — Workshop `WS-A`, kapasitas `8` kursi, sisa kursi `8`, daftar record aktif kosong (`[]`).
  * **Input Persis:** Kode peserta: `P002` (tanpa spasi awal/akhir); Jumlah: `5`
  * **Langkah Reproduksi (berdasarkan rekaman packet):**
    1. Reset sistem ke fixture `FX-A` lalu buka formulir reservasi workshop `WS-A`.
    2. Isi field **Kode peserta** dengan `P002`.
    3. Isi field **Jumlah** dengan `5`.
    4. Klik tombol **Daftar** satu kali.
    5. Amati pesan hasil, status konfirmasi, indikator sisa kursi, dan daftar record aktif.
  * **Expected Result vs Actual Result:**
    * *Expected:* Reservasi berhasil diproses; tampil konfirmasi berhasil yang mencantumkan ID reservasi unik baru dan jumlah `5`; sisa kursi berkurang dari `8` menjadi `3`; dan tercatat tepat `1` record aktif baru (`P002`, jumlah `5`).
    * *Actual:* Reservasi ditolak dengan pesan *"Jumlah hanya boleh 1 sampai 4."*; konfirmasi berhasil tidak tampil (`Tidak`); indikator sisa kursi tetap `8`; daftar record aktif tetap kosong (`[]`).
  * **Requirement & Bukti Terkait:** **RQ02**, **RQ05** | Sumber bukti: Rekaman observasi sintetis **O01** pada packet QA.
  * **Dampak:** Peserta tidak dapat memesan kuota maksimum yang diizinkan aturan bisnis (`5` kursi dalam satu transaksi), dan tidak dapat memecahnya menjadi dua transaksi karena RQ04 membatasi satu kode aktif per workshop.
  * **Batas Reproduksi & Bukti:** Disusun berdasarkan **satu percobaan sintetis** dalam packet (`O01`) setelah reset fixture `FX-A`. Belum dilakukan reproduksi mandiri maupun *retest*; frekuensi kemunculan serta akar sebab teknis (*stack trace*/kode validator) tidak tersedia di dalam packet (dugaan teknis: batas atas perbandingan pada validasi jumlah disetel ke `< 5` atau maksimal `4`).

* **BUG-02: Input kode peserta dengan spasi awal/akhir dan huruf kecil (`' p001 '`) tidak dinormalisasi sehingga lolos pengecekan duplikasi dan tersimpan dalam bentuk mentah**
  * **Build / Lingkungan:** Build `QA-rc1` | Perangkat Desktop | Browser Chromium `128.0` | Viewport `1366×768` (lingkungan simulasi sintetis R01)
  * **Prasyarat / Fixture:** Reset state ke `FX-B` — Workshop `WS-A`, kapasitas `8` kursi, sisa kursi `7`, terdapat `1` record aktif: `ID B001 | kode P001 | jumlah 1 | status aktif`.
  * **Input Persis:** Kode peserta: `' p001 '` (diawali tepat 1 spasi, diikuti huruf kecil `p` dan digit `001`, diakhiri tepat 1 spasi); Jumlah: `2`
  * **Langkah Reproduksi (berdasarkan rekaman packet):**
    1. Reset sistem ke fixture `FX-B` lalu buka formulir reservasi workshop `WS-A`.
    2. Isi field **Kode peserta** dengan string `' p001 '` (menyertakan satu spasi di awal dan satu spasi di akhir).
    3. Isi field **Jumlah** dengan `2`.
    4. Klik tombol **Daftar** satu kali.
    5. Amati pesan hasil, status konfirmasi, indikator sisa kursi, dan daftar record aktif.
  * **Expected Result vs Actual Result:**
    * *Expected:* Sistem memangkas spasi awal/akhir dan mengubah huruf menjadi kapital sehingga `' p001 '` dinormalisasi menjadi `P001`. Karena `P001` sudah aktif (`B001`) pada `WS-A`, permintaan wajib ditolak dengan pesan kegagalan duplikasi; konfirmasi berhasil tidak tampil; sisa kursi tetap `7`; dan tidak ada record baru.
    * *Actual:* Sistem menerima permintaan dengan pesan *"Reservasi B002 berhasil, 2 kursi."*; konfirmasi berhasil tampil (`Ya`); sisa kursi berkurang dari `7` menjadi `5`; dan daftar record aktif menampilkan dua record untuk peserta yang sama (`ID B001 | kode P001 | jumlah 1 | status aktif` dan `ID B002 | kode p001 | jumlah 2 | status aktif`).
  * **Requirement & Bukti Terkait:** **RQ01**, **RQ04**, **RQ06** | Sumber bukti: Rekaman observasi sintetis **O02** pada packet QA.
  * **Dampak:** Melanggar aturan integritas kapasitas dan pencegahan pendaftaran ganda (R05). Satu peserta yang sama dapat mendaftar berulang kali pada satu workshop dengan memvariasikan huruf kecil atau spasi awal/akhir sehingga mengurangi jatah kursi peserta lain, sekaligus menyebabkan inkonsistensi format data pada daftar record aktif.
  * **Batas Reproduksi & Bukti:** Disusun berdasarkan **satu percobaan sintetis** dalam packet (`O02`) setelah reset fixture `FX-B`. Belum dilakukan reproduksi mandiri maupun *retest*; rincian mekanisme implementasi dan urutan validasi internal tidak tersedia di dalam packet (dugaan teknis: fungsi normalisasi `trim` dan `uppercase` tidak dijalankan sebelum pemeriksaan duplikasi maupun penyimpanan record).

---

### Bagian 4: Menentukan Severity dan Priority Sementara
#### Prompt (User)
> Untuk dua bug report tersebut, usulkan severity dan priority sementara secara terpisah berdasarkan skala latihan, jelaskan dampak fungsi/data, urutan penanganan, dan satu informasi tambahan yang dapat mengubah priority.

#### Respons (AI)
Berdasarkan aturan **R03** (skala *severity* latihan), **R04** (pemisahan *severity* vs. *priority* serta wewenang keputusan rilis), dan **R05** (konteks rilis belum disetujui, tujuan menjaga kapasitas serta mencegah pendaftaran ganda tanpa statistik pengguna nyata/deadline/workaround terverifikasi):

| Bug ID | Severity (Latihan) | Priority (Sementara) | Urutan Penanganan | Dampak Fungsi / Data | Satu Informasi Tambahan Pengubah Priority |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-02**<br>*(Observasi O02)* | **S2 (Mayor)**<br>Aturan bisnis penting salah pada kondisi input dengan spasi awal/akhir dan huruf kecil (`' p001 '`), tanpa melumpuhkan seluruh formulir. | **P0 (Penanganan segera)** | **Urutan 1 (Pertama)** | Kegagalkan pencegahan pendaftaran ganda (RQ04) dan normalisasi penyimpanan (RQ01). Satu peserta dapat mendaftar lebih dari satu kali pada `WS-A`, memakan jatah kapasitas peserta lain, dan menyisipkan format data mentah (`' p001 '`) ke daftar record aktif. | **Ketersediaan mekanisme moderasi/pembersihan data manual atau pembatasan akses peserta:** Jika diketahui rilis awal hanya dibuka untuk peserta internal terbatas dengan verifikasi daftar hadir manual sebelum workshop dimulai, *priority* sementara dapat diturunkan dari **P0** menjadi **P1**. |
| **BUG-01**<br>*(Observasi O01)* | **S2 (Mayor)**<br>Aturan bisnis penting mengenai batas maksimum pemesanan (5 kursi pada RQ02) salah diterapkan pada nilai batas atas (`5`), meski pesanan 1–4 tetap berjalan. | **P1 (Selesaikan sebelum rilis)** | **Urutan 2 (Kedua)** | Memblokir skenario transaksi valid batas atas (`5` kursi) pada `WS-A`. Karena RQ04 melarang satu kode peserta memiliki lebih dari satu reservasi aktif per workshop, pengguna tidak dapat memecah pesanan 5 kursi menjadi dua transaksi. Tidak merusak integritas record aktif maupun sisa kursi yang sudah ada. | **Data proporsi kebutuhan pemesanan 5 kursi atau tenggat waktu rilis (*deadline*):** Jika statistik kebutuhan acara menunjukkan mayoritas pendaftaran merupakan pendaftaran kelompok berjumlah 5 kursi tanpa *workaround*, *priority* dapat dinaikkan menjadi **P0**; sebaliknya jika kuota peserta umumnya 1–2 kursi dan *deadline* mendesak, dapat dipertimbangkan sebagai **P2**. |

*(Catatan R04: Penetapan severity dan priority di atas merupakan rekomendasi QA berbasis risiko; keputusan akhir urutan perbaikan dan persetujuan rilis tetap berada pada tim product/engineering).*

### Bagian 5: Menyusun Rencana Retest & Regression (`CH01`)

#### Prompt (User)
> Berdasarkan `CH01`, pilih 4 dari 10 test case yang sudah ada (2 retest untuk dua bug dan 2 regression di area terkait), urutkan berdasarkan risiko, jelaskan pembeda retest vs regression, sebutkan satu risiko/gap tersisa dan syarat terima sebelum merekomendasikan penutupan bug/rilis ke owner, tanpa membuat case baru dan dengan status tetap `Belum dijalankan`.

#### Respons (AI)

* **Status Rencana:** **Belum dijalankan** (seluruh *test case* di bawah merupakan kasus yang sudah ada pada rancangan uji dan menunggu ketersediaan build baru yang memuat *patch* `CH01`).

| Urutan Eksekusi | Testcase ID | Jenis Uji | Alasan Pemilihan Berdasarkan Risiko & Target Verifikasi | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **TESTCASE-006** | **Retest** *(BUG-02)* | **Risiko Tertinggi (Integritas Kapasitas & Anti-Duplikasi):** Memverifikasi langsung perbaikan patch CH01 pada alur normalisasi kode `' p001 '` menjadi `P001` sebelum cek duplikasi pada fixture `FX-B`. Memastikan duplikasi ditolak, sisa kursi tetap `7`, dan tidak ada record ganda yang tersimpan. | Belum dijalankan |
| **2** | **TESTCASE-002** | **Retest** *(BUG-01)* | **Risiko Tinggi (Fungsionalitas Batas Atas):** Memverifikasi langsung perbaikan patch CH01 pada validasi batas jumlah saat memesan `5` kursi dengan kode `P002` pada fixture `FX-A`. Memastikan pesanan diterima, sisa kursi berkurang menjadi `3`, dan tercatat 1 record aktif baru. | Belum dijalankan |
| **3** | **TESTCASE-007** | **Regression** *(Jalur Penyimpanan & Kapasitas Penuh)* | **Risiko Menengah-Tinggi (Dampak Patch pada Jalur Penyimpanan):** Karena CH01 menyentuh jalur penyimpanan reservasi dan *shared validator*, kasus ini menguji kondisi batas kritis pemesanan tepat sama dengan sisa kursi (`2` kursi pada `FX-C` hingga sisa menjadi `0`) agar tidak terjadi *off-by-one error* baru yang menolak pesanan valid saat kursi hampir habis. | Belum dijalankan |
| **4** | **TESTCASE-008** | **Regression** *(Validasi Ketersediaan & State Guard)* | **Risiko Menengah (Dampak Patch pada Jalur Penolakan):** Memastikan perubahan pada *shared validator* dan jalur penyimpanan tidak merusak perlindungan batas kapasitas saat jumlah melebihi sisa kursi (`3` kursi pada `FX-C` yang tersisa `2`), menjaga sisa kursi tetap `2` (tidak negatif) dan tanpa penulisan record parsial. | Belum dijalankan |

* **Pembeda Retest vs. Regression:**
  * **Retest (`TESTCASE-006` & `TESTCASE-002`):** Pengujian ulang yang ditargetkan secara spesifik pada skenario dan input yang sebelumnya terbukti gagal (`O02` dan `O01`) untuk memastikan *defect* yang dilaporkan (`BUG-02` dan `BUG-01`) benar-benar telah diperbaiki oleh *patch* `CH01`.
  * **Regression (`TESTCASE-007` & `TESTCASE-008`):** Pengujian ulang pada skenario/area fungsional terkait yang berdekatan dengan komponen yang diubah (*shared validator* dan jalur penyimpanan reservasi pada `CH01`) guna memastikan perbaikan bug tidak menimbulkan efek samping atau cacat baru (*regression*) pada validasi sisa kursi maupun penyimpanan state.
* **Satu Risiko / Gap Tersisa:**
  * Karena paket uji terfokus ini hanya mencakup 4 skenario utama, risiko pada validasi batas negatif baru dan format penyimpanan normalisasi di *shared validator* belum terverifikasi—khususnya kemungkinan pergeseran batas atas jumlah menjadi terlalu longgar (menerima `6` kursi pada `TESTCASE-004`) atau penyimpanan kode peserta baru hasil normalisasi (`' p002 '` pada `TESTCASE-005`) masih tersimpan dalam format mentah.
* **Syarat Terima (*Exit Criteria*):**
  * Build baru yang memuat *patch* `CH01` telah tersedia dan keempat *test case* (`TESTCASE-006`, `TESTCASE-002`, `TESTCASE-007`, `TESTCASE-008`) dijalankan secara terisolasi setelah *reset fixture* masing-masing (RQ08) dengan **100% hasil aktual sesuai *expected result*** (RQ01–RQ06) tanpa memunculkan cacat baru maupun perubahan state parsial sebelum rekomendasi penutupan bug atau rilis diajukan ke *owner*.

---

### Bagian 6: Evaluasi Saran / Klaim AI (`AI-1` s.d. `AI-4`)
#### Prompt (User)
> Evaluasi empat klaim (`AI-1`, `AI-2`, `AI-3`, `AI-4`) dalam empat entri berisi keputusan (`setuju`/`tidak setuju`/`belum cukup bukti`), alasan, kode requirement/observasi/aturan, dan koreksi yang lebih tepat.

#### Respons (AI)

| Klaim AI | Keputusan | Alasan | Kode Requirement / Observasi / Aturan | Koreksi yang Lebih Tepat |
| :--- | :--- | :--- | :--- | :--- |
| **AI-1** | **Tidak setuju** | Pengujian batas valid jumlah (`1` dan `5`) hanya memverifikasi nilai positif pada satu aturan, sehingga tidak membuktikan apakah sistem menolak jumlah di luar rentang (`0`, negatif, pecahan, `> 5`), jumlah yang melebihi sisa kursi, format kode tidak valid, maupun duplikasi kode ternormalisasi. | RQ01, RQ02, RQ03, RQ04, RQ06 | Tes batas valid (`1` dan `5`) tetap wajib dilengkapi dengan tes negatif terisolasi untuk setiap kondisi gagal (jumlah `0`/`6`/pecahan, jumlah melebihi sisa kursi, format kode salah, serta duplikasi kode setelah normalisasi). |
| **AI-2** | **Tidak setuju** | Kemunculan pesan error pada `O01` terjadi karena sistem salah menolak input valid batas atas (`5`), bukan karena kelumpuhan alur utama secara luas atau kehilangan data serius (kriteria `S1`), sehingga lebih tepat dikategorikan `S2` (Mayor). Selain itu, *severity* dan *priority* adalah dua hal berbeda yang tidak otomatis bernomor sama dan *priority* harus mempertimbangkan konteks risiko rilis yang belum pasti. | O01, RQ02, R03, R04, R05 | Tetapkan *severity* berdasarkan dampak aturan bisnis (`S2` untuk `O01`), lalu tentukan rekomendasi *priority* sementara secara terpisah (misalnya `P1`) dengan mencantumkan faktor ketidakpastian yang dapat mengubahnya. |
| **AI-3** | **Tidak setuju** | Catatan `CH01` baru berupa usulan *patch* pada *shared validator* dan jalur penyimpanan—belum ada build baru maupun hasil verifikasi. Menutup bug sebelum diuji melanggar batas klaim eksekusi dan berisiko meloloskan perbaikan yang gagal atau regresi baru ke rilis. | CH01, O01, O02, R02, R05 | Biarkan kedua bug tetap terbuka (*Open / Ready for Retest*), jalankan *retest* pada `O01` dan `O02` serta *regression* pada area terdampak setelah build baru tersedia, lalu tutup bug hanya jika hasil uji terbukti lulus. |
| **AI-4** | **Tidak setuju** | Perkiraan atau prediksi AI bukan bukti eksekusi nyata. Menulis status *Pass* tanpa menjalankan *test case* melanggar batas klaim eksekusi dan merusak integritas laporan pengujian. | R02, RQ08 | Pertahankan status seluruh *test case* baru sebagai **Belum dijalankan** hingga eksekusi nyata dilakukan pada build terkait dan hasil aktualnya diamati. |
