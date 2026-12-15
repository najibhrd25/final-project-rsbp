# Pembagian Tugas & Alur Commit — Kelompok 13 (RSBP 2026)

Dokumen ini menyelaraskan pembagian kerja lanjutan dan alur commit **persis mengikuti Tabel 7 (Rencana Kontribusi)** pada [ProposalFP_Kelompok13.pdf](../ProposalFP_Kelompok13.pdf), dengan **porsi commit sama rata: 4 commit per anggota (total 16 commit)**.

> **Aturan Kerja Git Kelompok**
> 1. Setiap anggota **wajib** melakukan commit dari **akun GitHub / `git config` masing-masing** (`user.name` dan `user.email` sesuai identitas masing-masing).
> 2. Selalu jalankan `git pull --rebase origin main` sebelum mulai bekerja dan sebelum `git push`.
> 3. Setiap commit berisi hasil kerja nyata sesuai peran di proposal (tidak ada commit kosong atau manipulasi tanggal).

---

## Ringkasan Kesesuaian dengan Proposal (Sama Rata: 4 Commit / Orang)

| No | NRP | Nama | Rencana Kontribusi di Proposal | Target Commit |
| :---: | :--- | :--- | :--- | :---: |
| 1 | 5025241238 | **Malvin Jonathan** | Skema konsep & relasi kedua model; rule rekursif & negation-as-failure di Prolog; matriks CQ & analisis perbandingan | **4 commit** |
| 2 | 5025241191 | **Antonius Andy Martono** | Fakta & rule dasar Prolog untuk CQ1–CQ4; menguji seluruh query Prolog dan mencatat hasilnya | **4 commit** |
| 3 | 5025241244 | **Sinurat, Federico** | Skrip Cypher dengan constraint keunikan & `MERGE` agar dapat dijalankan ulang; query Cypher untuk CQ1–CQ4 | **4 commit** |
| 4 | 5025241230 | **Mohammad Najib Bahrudin** | Akuisisi pengetahuan dari regulasi & daftar individu; query Cypher untuk CQ5–CQ8; laporan & dokumentasi repositori | **4 commit** *(3 selesai + 1 sisa)* |

---

## Rincian Tugas & Panduan Commit per Anggota

### 1. Malvin Jonathan (`5025241238`) — 4 Commit
*Peran Proposal: Skema konsep & relasi kedua model; rule rekursif & NAF di Prolog; matriks CQ & analisis perbandingan.*

* **Commit 1 — Dokumentasi Skema Konsep & Relasi Kedua Model**:
  * Buat `docs/skema_domain.md` berisi diagram hierarki 4 level (Mermaid), tabel 27 kelas, 10 relasi domain, dan tabel konsistensi penamaan Prolog ↔ Neo4j.
  * Sisipkan diagram skema ringkas ke Bagian 2 `docs/laporan_kelompok13.md`.
  ```bash
  git add docs/skema_domain.md docs/laporan_kelompok13.md
  git commit -m "docs: dokumentasi skema konsep 4 level dan konsistensi relasi Prolog-Neo4j"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 2 — Audit & Uji Edge-Case Rule Rekursif dan Negation-as-Failure (`\+`) di Prolog**:
  * Tambahkan dokumentasi komentar teknis pada rule rekursif (`asal_hutan_kayu/2`, `jalur_angkut/3`, `rantai_legal/1`, `memuat_spesies_cites/2`) dan rule NAF (`\+`) di `prolog/svlk.pl`.
  * Buat `prolog/test_rekursif_naf.pl` untuk menguji kasus tepi: anti-siklus `Visited` pada `jalur_angkut/3`, produk komposit 1 cabang legal + 1 cabang misteri (`produk_kursi_campuran_01`), dan NAF pada informasi tidak lengkap (CQ7–CQ8).
  ```bash
  git add prolog/svlk.pl prolog/test_rekursif_naf.pl
  git commit -m "prolog: audit dokumentasi dan uji edge-case rule rekursif & NAF"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 3 — Sinkronisasi Matriks CQ1–CQ8 & Analisis Perbandingan**:
  * Setelah hasil aktual Neo4j (`neo4j/results.md` + screenshot) dan Prolog masuk, perbarui Bagian 3 (*Matriks CQ* dan *Pembahasan Perbedaan*) di `docs/laporan_kelompok13.md` dengan merujuk langsung ke bukti hasil kedua model, serta memverifikasi Bagian 4 (*Tabel Kontribusi Aktual*).
  ```bash
  git add docs/laporan_kelompok13.md
  git commit -m "docs: sinkronkan matriks CQ1-CQ8 dan analisis perbandingan dengan bukti aktual"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 4 — Materi Slide Presentasi (Skema, Matriks CQ & Analisis Perbandingan)**:
  * Buat `docs/slide_presentasi.md` berisi kerangka 5–6 slide untuk presentasi 7 menit (domain, skema bersama, arsitektur 2 model, matriks CQ, temuan utama perbandingan Pasangan C, dan rekomendasi) serta final check `docs/panduan_demo.md`.
  ```bash
  git add docs/slide_presentasi.md docs/panduan_demo.md
  git commit -m "docs: susun materi slide presentasi dan final check panduan demo"
  git pull --rebase origin main && git push origin main
  ```

---

### 2. Antonius Andy Martono (`5025241191`) — 4 Commit
*Peran Proposal: Fakta & rule dasar Prolog untuk CQ1–CQ4; menguji seluruh query Prolog dan mencatat hasilnya.*

* **Commit 1 — Audit Fakta & Uji Unit Rule Dasar Prolog CQ1–CQ4**:
  * Periksa kelengkapan 59 fakta individu dan rule dasar CQ1–CQ4 di `prolog/svlk.pl` (lengkapi anotasi pemetaan CQ1–CQ4).
  * Buat `prolog/test_cq1_cq4.pl` untuk menguji kasus positif dan negatif CQ1–CQ4 secara terpisah.
  ```bash
  git add prolog/svlk.pl prolog/test_cq1_cq4.pl
  git commit -m "prolog: audit fakta individu dan tambah unit test rule dasar CQ1-CQ4"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 2 — Pengujian Seluruh Query Prolog (CQ1–CQ8) & Pembaruan `results.txt`**:
  * Jalankan `swipl -s prolog/svlk.pl -g "check, halt."` dan `swipl -q -s prolog/queries.pl -g run_all_cqs -t halt`.
  * Catat ringkasan verifikasi per CQ (jumlah hasil & kecocokan skenario) ke `prolog/results.txt`.
  ```bash
  git add prolog/results.txt
  git commit -m "prolog: uji ulang seluruh query CQ1-CQ8 dan lengkapi catatan results.txt"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 3 — Verifikasi Eksekusi di SWISH & Tangkapan Layar Bukti Prolog**:
  * Uji `prolog/svlk.pl` di browser lewat `https://swish.swi-prolog.org/` (sebagai persiapan backup demo), lalu simpan tangkapan layar eksekusi CQ di `prolog/screenshots/prolog_swish_cq.png` (dan/atau output terminal).
  ```bash
  git add prolog/screenshots/
  git commit -m "prolog: simpan bukti tangkapan layar eksekusi SWI-Prolog dan SWISH"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 4 — Skrip Uji Skenario Live Modification Prolog (Skenario A–C)**:
  * Buat `prolog/test_live_mod.pl` (menguji Skenario A, B, C secara dinamis dengan `assertz`/`retract` tanpa mengubah basis permanen) dan simpan log hasilnya di `prolog/live_mod_results.txt`.
  ```bash
  git add prolog/test_live_mod.pl prolog/live_mod_results.txt
  git commit -m "prolog: tambah skrip pengujian skenario live modification dan hasil uji"
  git pull --rebase origin main && git push origin main
  ```

---

### 3. Sinurat, Federico (`5025241244`) — 4 Commit
*Peran Proposal: Skrip Cypher dengan constraint keunikan & `MERGE` agar dapat dijalankan ulang; query Cypher untuk CQ1–CQ4.*

* **Persiapan**: Buka **Neo4j Desktop 2** → jalankan database → buka **Neo4j Browser** → aktifkan *Enable multi statement query editor* di Settings. (Jika sebelumnya pernah menjalankan versi lama `svlk.cypher`, jalankan `MATCH (n) DETACH DELETE n;` sekali dulu.)

* **Commit 1 — Verifikasi Constraint Keunikan & Idempotency `MERGE` (`svlk.cypher`)**:
  * Jalankan `neo4j/svlk.cypher` **2 kali berturut-turut**, lalu jalankan query verifikasi awal di `neo4j/queries.cypher` (pastikan jumlah tetap **27 `:Class`** dan **59 `:Individual`** tanpa duplikasi).
  * Simpan tangkapan layar di `neo4j/screenshots/00_idempotency.png` dan `neo4j/screenshots/00_skema_class.png`.
  * Buat `neo4j/results.md` berisi bagian **Verifikasi Constraint & Idempotency**.
  ```bash
  git add neo4j/screenshots/00_*.png neo4j/results.md
  git commit -m "neo4j: verifikasi constraint unik dan idempotency MERGE (2x eksekusi)"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 2 — Pengujian & Screenshot Query Cypher CQ1 dan CQ2**:
  * Jalankan query **CQ1** (dan variasi `pt_rimba_borneo`) serta **CQ2** dari `neo4j/queries.cypher`.
  * Simpan tangkapan layar di `neo4j/screenshots/cq1.png` dan `neo4j/screenshots/cq2.png`, lalu catat tabel hasilnya di `neo4j/results.md`.
  ```bash
  git add neo4j/screenshots/cq1.png neo4j/screenshots/cq2.png neo4j/results.md
  git commit -m "neo4j: uji dan dokumentasikan hasil query Cypher CQ1-CQ2"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 3 — Pengujian & Screenshot Query Cypher CQ3a, CQ3b & Visualisasi Graph 6 Simpul**:
  * Jalankan **CQ3a**, **CQ3b**, dan **CQ3b-Visual** (tampilan *Graph* 6 simpul `produk_panel_meranti_01`) dari `neo4j/queries.cypher`.
  * Simpan tangkapan layar di `neo4j/screenshots/cq3a.png`, `neo4j/screenshots/cq3b.png`, dan `neo4j/screenshots/cq3b_graph.png`, lalu lengkapi bagian CQ3 di `neo4j/results.md`.
  ```bash
  git add neo4j/screenshots/cq3*.png neo4j/results.md
  git commit -m "neo4j: uji dan dokumentasikan hasil transitivity & path finding CQ3"
  git pull --rebase origin main && git push origin main
  ```

* **Commit 4 — Pengujian & Screenshot Query Cypher CQ4 (Validasi Seluruh Rantai Pasok)**:
  * Jalankan **CQ4** dari `neo4j/queries.cypher`, pastikan hasilnya cocok 100% dengan Prolog (`produk_panel_meranti_01` & `produk_meja_jati_01` legal; 3 lainnya tidak legal beserta `simpulBermasalah`).
  * Simpan tangkapan layar di `neo4j/screenshots/cq4.png` dan lengkapi bagian CQ4 di `neo4j/results.md`.
  ```bash
  git add neo4j/screenshots/cq4.png neo4j/results.md
  git commit -m "neo4j: uji dan dokumentasikan hasil validasi rantai pasok CQ4"
  git pull --rebase origin main && git push origin main
  ```

---

### 4. Mohammad Najib Bahrudin (`5025241230`) — 4 Commit
*Peran Proposal: Akuisisi pengetahuan dari regulasi & daftar individu; query Cypher untuk CQ5–CQ8; laporan & dokumentasi repositori.*

* **Commit 1 *(Selesai — `71342c8`)***: Setup awal repositori, akuisisi regulasi & penyusunan 59 individu, draf awal laporan dan dokumentasi.
* **Commit 2 *(Selesai — `369dcac`)***: Penyempurnaan konsistensi individu (`berjenis_spesies`, `berada_di`), penyeragaman query Cypher CQ5–CQ8 dengan CQ4, dan pembaruan laporan & panduan demo.
* **Commit 3 *(Selesai — commit ini)***: Penyelarasan dokumen pembagian tugas & alur commit dengan Tabel 7 Proposal.
* **Commit 4 *(Dikerjakan terakhir — Cypher CQ5–CQ8 + Laporan PDF Final & README)***:
  * Jalankan query Cypher **CQ5, CQ6, CQ7, dan CQ8** di Neo4j Desktop 2, simpan tangkapan layar di `neo4j/screenshots/cq5.png` s.d. `cq8.png`, dan lengkapi bagian CQ5–CQ8 di `neo4j/results.md`.
  * Setelah Malvin menyelesaikan Commit 3 (sinkronisasi laporan), ekspor `docs/laporan_kelompok13.md` menjadi **`docs/Laporan_FP_RSBP_Kelompok13.pdf`** (pastikan **≤10 halaman**).
  * Perbarui `README.md` dengan daftar tautan seluruh luaran final.
  ```bash
  git add neo4j/screenshots/cq5.png neo4j/screenshots/cq6.png neo4j/screenshots/cq7.png neo4j/screenshots/cq8.png neo4j/results.md docs/Laporan_FP_RSBP_Kelompok13.pdf README.md
  git commit -m "docs+neo4j: dokumentasi hasil Cypher CQ5-CQ8, ekspor laporan PDF final, dan update README"
  git pull --rebase origin main && git push origin main
  ```

---

## Urutan Eksekusi (Minim Konflik Merge)

1. **Tahap 1 — Paralel (Sekarang)**:
   * **Federico**: Commit 1 → 2 → 3 → 4 (folder `neo4j/`, khusus `svlk.cypher` & **CQ1–CQ4**).
   * **Andy**: Commit 1 → 2 → 3 → 4 (folder `prolog/`, fakta/rule dasar **CQ1–CQ4**, uji seluruh **CQ1–CQ8**, SWISH, & live-mod).
   * **Malvin**: Commit 1 (`docs/skema_domain.md` + diagram laporan) → Commit 2 (`prolog/test_rekursif_naf.pl`). *(Koordinasi singkat dengan Andy saat sama-sama menyentuh komentar di `prolog/svlk.pl`.)*
2. **Tahap 2 — Setelah Federico Selesai**:
   * **Najib** menjalankan & menyiapkan screenshot **CQ5–CQ8** (bagian pertama Commit 4), atau kirimkan hasil CQ5–CQ8 agar **Malvin** menyelesaikan Commit 3 (sinkronisasi Matriks CQ & Analisis Perbandingan) → Commit 4 (`docs/slide_presentasi.md`).
3. **Tahap 3 — Finalisasi (Sebelum Kumpul Classroom)**:
   * **Najib**: push Commit 4 (screenshot **CQ5–CQ8** + `neo4j/results.md` + `docs/Laporan_FP_RSBP_Kelompok13.pdf` ≤10 halaman + update `README.md`).
   * **Checklist akhir**: Total **16 commit (4 commit per anggota)**, kolom Domain di Excel pendaftaran sudah terisi, tautan repo dikumpulkan di Classroom, dan semua 4 anggota mengisi **Google Form Peer Review** pada hari demo.
