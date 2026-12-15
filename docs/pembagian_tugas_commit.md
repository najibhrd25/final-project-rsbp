# Pembagian Tugas & Alur Commit — Kelompok 13 (RSBP 2026)

Dokumen ini mengatur pembagian pekerjaan lanjutan agar seluruh luaran Final Project tuntas sebelum demo TM-16 (**16 Desember 2026**) dengan **porsi kerja dan jumlah commit yang sama rata (3 commit per anggota, total 12 commit)** serta selaras dengan *Rencana Kontribusi* pada [ProposalFP_Kelompok13.pdf](../ProposalFP_Kelompok13.pdf).

> **Aturan Kerja Git Kelompok**
> 1. Setiap anggota **wajib** melakukan commit dari **akun GitHub / `git config` masing-masing** (pastikan `git config user.name` dan `git config user.email` sesuai identitas masing-masing).
> 2. Selalu jalankan `git pull --rebase origin main` sebelum mulai bekerja dan sebelum `git push` agar tidak terjadi konflik.
> 3. Setiap commit berisi kontribusi nyata sesuai tabel di bawah (hindari commit kosong atau perubahan tanggal).

---

## Ringkasan Porsi Commit (Sama Rata: 3 Commit / Orang)

| No | NRP | Nama | Target Commit | Fokus Luaran |
| :---: | :--- | :--- | :---: | :--- |
| 1 | 5025241230 | **Mohammad Najib Bahrudin** | **3 commit** *(2 selesai + 1 sisa)* | Inisialisasi repo, sinkronisasi model, finalisasi Laporan PDF (≤10 hal) & README |
| 2 | 5025241244 | **Sinurat, Federico** | **3 commit** | Eksekusi & verifikasi Neo4j Desktop 2, seluruh screenshot `neo4j/screenshots/`, dan `neo4j/results.md` |
| 3 | 5025241191 | **Antonius Andy Martono** | **3 commit** | Pengujian skenario *live modification* Prolog, bukti eksekusi SWI-Prolog/SWISH, & Slide Bagian 1–3 |
| 4 | 5025241238 | **Malvin Jonathan** | **3 commit** | Diagram skema, sinkronisasi Matriks CQ & Analisis Perbandingan dengan bukti aktual, & Slide Bagian 4–6 |

---

## Rincian Tugas & Panduan Commit per Anggota

### 1. Sinurat, Federico (`5025241244`) — 3 Commit
**Fokus**: Verifikasi langsung Neo4j Desktop 2, bukti idempotency, dan tangkapan layar CQ1–CQ8.

* **Persiapan**:
  1. Clone/pull repo: `git pull --rebase origin main`
  2. Buka **Neo4j Desktop 2** → jalankan database → buka **Neo4j Browser**.
  3. Jalankan `neo4j/svlk.cypher` (centang *Enable multi statement query editor* di Settings Neo4j Browser). Jalankan **2 kali** untuk membuktikan idempotency (`MERGE`).

* **Commit 1 — Verifikasi Skema & Idempotency Neo4j**:
  * Jalankan query verifikasi awal di `neo4j/queries.cypher` (pastikan hasil `jumlahClass = 27`, `jumlahIndividual = 59` setelah dijalankan 2×).
  * Simpan tangkapan layar di `neo4j/screenshots/00_idempotency.png` dan `neo4j/screenshots/00_skema_class.png`.
  * Buat file `neo4j/results.md` berisi ringkasan hasil verifikasi jumlah node/relasi & idempotency.
  ```bash
  git add neo4j/screenshots/00_*.png neo4j/results.md
  git commit -m "neo4j: verifikasi idempotency MERGE dan dokumentasi skema graf"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 2 — Pengujian & Screenshot Cypher CQ1–CQ4**:
  * Jalankan query **CQ1, CQ2, CQ3a, CQ3b, CQ3b-Visual (mode Graph), dan CQ4** dari `neo4j/queries.cypher`.
  * Simpan tangkapan layar di `neo4j/screenshots/cq1.png` s.d. `cq4.png` (plus `cq3b_graph.png`).
  * Tambahkan tabel hasil aktual CQ1–CQ4 ke `neo4j/results.md`.
  ```bash
  git add neo4j/screenshots/cq1*.png neo4j/screenshots/cq2*.png neo4j/screenshots/cq3*.png neo4j/screenshots/cq4*.png neo4j/results.md
  git commit -m "neo4j: tambah hasil uji dan screenshot query Cypher CQ1-CQ4"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 3 — Pengujian & Screenshot Cypher CQ5–CQ8**:
  * Jalankan query **CQ5, CQ6, CQ7, dan CQ8** dari `neo4j/queries.cypher`.
  * Simpan tangkapan layar di `neo4j/screenshots/cq5.png` s.d. `cq8.png`.
  * Lengkapi tabel hasil aktual CQ5–CQ8 di `neo4j/results.md` (pastikan hasilnya cocok 100% dengan `prolog/results.txt`).
  ```bash
  git add neo4j/screenshots/cq5*.png neo4j/screenshots/cq6*.png neo4j/screenshots/cq7*.png neo4j/screenshots/cq8*.png neo4j/results.md
  git commit -m "neo4j: tambah hasil uji dan screenshot query Cypher CQ5-CQ8"
  git pull --rebase origin main && git push origin main
  ```

---

### 2. Antonius Andy Martono (`5025241191`) — 3 Commit
**Fokus**: Verifikasi SWI-Prolog / SWISH, pengujian skenario *live modification*, dan draft Slide Bagian Awal.

* **Commit 1 — Skrip Uji Skenario Live Modification Prolog**:
  * Buat file `prolog/test_live_mod.pl` yang menguji secara otomatis Skenario A (tambah `sert_slk_007` untuk `pt_ekspor_baru`), Skenario B (`dipasok_oleh(kb_gaharu_01, kth_jati_makmur)`), dan Skenario C (lengkapi `kb_misteri_01`) menggunakan `assertz`/`retract` di SWI-Prolog agar tim siap menghadapi sesi modifikasi langsung 3 menit.
  ```bash
  git add prolog/test_live_mod.pl
  git commit -m "prolog: tambah skrip uji skenario modifikasi langsung (Skenario A-C)"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 2 — Verifikasi Ulang & Bukti Eksekusi SWI-Prolog / SWISH**:
  * Jalankan ulang `swipl -q -s prolog/queries.pl -g run_all_cqs -t halt` (atau uji di `https://swish.swi-prolog.org/`), perbarui `prolog/results.txt` dengan catatan verifikasi setiap CQ, dan simpan 1–2 tangkapan layar bukti eksekusi di `prolog/screenshots/prolog_cq_run.png`.
  ```bash
  git add prolog/results.txt prolog/screenshots/
  git commit -m "prolog: verifikasi ulang seluruh CQ1-CQ8 dan simpan bukti eksekusi"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 3 — Draft Slide Presentasi Bagian 1 (Domain, Skema & Arsitektur Model)**:
  * Buat file `docs/slide_presentasi.md` (atau salin struktur ke deck presentasi kelompok) berisi materi **Slide 1–3**: latar belakang SVLK & sumber regulasi, skema bersama 27 kelas/59 individu + daftar 8 CQ, serta arsitektur SWI-Prolog & Neo4j.
  ```bash
  git add docs/slide_presentasi.md
  git commit -m "docs: susun materi slide presentasi bagian domain, skema, dan model (Slide 1-3)"
  git pull --rebase origin main && git push origin main
  ```

---

### 3. Malvin Jonathan (`5025241238`) — 3 Commit
**Fokus**: Penyempurnaan diagram skema, sinkronisasi Matriks CQ & Analisis Perbandingan dengan hasil aktual, dan Slide Bagian Akhir.

* **Commit 1 — Diagram Hierarki Kelas & Rantai Kustodi pada Laporan**:
  * Tambahkan diagram visual (Mermaid / gambar) hierarki kelas 4 level dan alur rantai kustodi 6 simpul SVLK pada Bagian 2 di `docs/laporan_kelompok13.md` agar rancangan kedua model lebih mudah dibaca dosen.
  ```bash
  git add docs/laporan_kelompok13.md
  git commit -m "docs: tambah diagram hierarki kelas dan alur rantai kustodi pada laporan"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 2 — Sinkronisasi Matriks CQ, Analisis Perbandingan & Tabel Kontribusi**:
  * Setelah Federico menyelesaikan `neo4j/results.md` dan screenshot, perbarui Bagian 3 (*Matriks CQ* & *Pembahasan Perbedaan*) di `docs/laporan_kelompok13.md` dengan menyertakan rujukan bukti hasil aktual dari kedua model (termasuk menyisipkan 2–3 tangkapan layar kunci Neo4j seperti `cq3b_graph.png` dan `cq4.png`) serta memverifikasi Bagian 4 (*Tabel Kontribusi Aktual*).
  ```bash
  git add docs/laporan_kelompok13.md
  git commit -m "docs: sinkronkan matriks CQ dan analisis perbandingan dengan hasil aktual Neo4j & Prolog"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 3 — Lengkapi Slide Presentasi Bagian 2 (Analisis Perbandingan & Rekomendasi) + Final Check Demo**:
  * Lengkapi `docs/slide_presentasi.md` dengan **Slide 4–6**: Matriks CQ1–CQ8, temuan utama perbandingan Pasangan C (*rule rekursif vs variable-length path*, *maintainability & rule drift*, klarifikasi CWA), dan rekomendasi domain SVLK + kondisi sebaliknya.
  * Tinjau ulang checklist tanya jawab di `docs/panduan_demo.md`.
  ```bash
  git add docs/slide_presentasi.md docs/panduan_demo.md
  git commit -m "docs: lengkapi slide analisis perbandingan & rekomendasi (Slide 4-6)"
  git pull --rebase origin main && git push origin main
  ```

---

### 4. Mohammad Najib Bahrudin (`5025241230`) — 3 Commit
**Fokus**: Setup awal, perbaikan konsistensi model, dan finalisasi luaran PDF & dokumentasi repositori.

* **Commit 1 *(Selesai — `71342c8`)***: Initial commit seluruh struktur proyek, model Prolog, model Neo4j, laporan draf, dan panduan demo.
* **Commit 2 *(Selesai — commit revisi konsistensi)***: Perapian propagasi `berjenis_spesies` (hanya pada `KayuBulat`), jalur kustodi berbasis batch (`CQ3b`), penyeragaman logika Cypher CQ4/CQ5/CQ8, pembaruan laporan & panduan demo, serta dokumen pembagian tugas ini.
* **Commit 3 *(Dikerjakan terakhir setelah Commit 1–3 anggota lain masuk)***:
  * Ekspor `docs/laporan_kelompok13.md` menjadi **`docs/Laporan_FP_RSBP_Kelompok13.pdf`** dan pastikan panjangnya **≤10 halaman** dengan tata letak rapi.
  * Perbarui `README.md` untuk mencantumkan tautan ke PDF laporan final, `neo4j/results.md`, `prolog/test_live_mod.pl`, dan `docs/slide_presentasi.md`.
  ```bash
  git add docs/Laporan_FP_RSBP_Kelompok13.pdf README.md
  git commit -m "docs: ekspor laporan final PDF (<=10 halaman) dan perbarui README"
  git pull --rebase origin main && git push origin main
  ```

---

## Urutan Eksekusi yang Disarankan (Agar Minim Konflik)

1. **Paralel (sekarang)**:
   * **Federico** mengerjakan Commit 1 → 2 → 3 (folder `neo4j/`).
   * **Andy** mengerjakan Commit 1 → 2 → 3 (folder `prolog/` + buat `docs/slide_presentasi.md`).
   * **Malvin** mengerjakan Commit 1 (`docs/laporan_kelompok13.md` Bagian 2).
2. **Setelah Federico & Andy selesai**:
   * **Malvin** mengerjakan Commit 2 (referensi bukti Neo4j/Prolog di laporan) → Commit 3 (lengkapi `docs/slide_presentasi.md`).
3. **Terakhir (sebelum kumpul Classroom)**:
   * **Najib** mengerjakan Commit 3 (ekspor `Laporan_FP_RSBP_Kelompok13.pdf` ≤10 halaman & update `README.md`).
   * Cek bersama: total **12 commit (3 commit per anggota)**, kolom Domain di Excel pendaftaran terisi, tautan repo dikumpulkan di Classroom, dan semua anggota mengisi **Google Form Peer Review** pada hari demo.
