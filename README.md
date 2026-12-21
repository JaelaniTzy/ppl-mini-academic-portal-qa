# PPL Mini Academic Portal — QA & Issue Tracking (V1 vs V2)

Repositori ini digunakan untuk dokumentasi **Jobdesk 6 (GitHub Issues & Matriks Perbandingan V1 vs V2)** pada tugas besar Pengujian Perangkat Lunak (PPL) dengan objek uji **Mini Academic Portal**.

## Ringkasan Eksekusi Pengujian (Versi 1)

| Jenis Pengujian | Penanggung Jawab | Ringkasan Cakupan | Hasil | Status / Error Rate |
| :--- | :--- | :--- | :--- | :---: |
| Functional & UI Testing (Playwright + Manual) | Cecep Ridky | 12 Test Case | 11 PASS, 1 FAIL | 91,7% Lulus |
| API Testing (Postman Desktop) | Rifaldi | 14 Assertions (4 Endpoint) | 13 PASS, 1 FAIL | 92,9% Lulus |
| Performance Testing (Apache JMeter 5.6.3) | Revan Liviana | S01 (Wajib): `/api/health` & `/api/slow` (5 user, 2 loop) | 20/20 Sampel OK | **0,00% Error** |
| Performance Testing — Beban & Data | Revan Liviana | S02 (API Data, 30 sampel), S03 (20 user, 100 sampel), S04 (10 user, 20 sampel) | S03 & S04: 0% Error; S02: 10 gagal assertion (`PF-02`) | S02: 33,33% Error (Kontrak API) |

### Ringkasan Metrik Performa V1 (JMeter 5.6.3)
- **S01 (Wajib — 5 user, ramp-up 5s, 2 loop):** Throughput `3,01 transaksi/detik`.
  - `GET /api/health`: avg `12,60 ms`, median `5,50 ms`, P95 `51,00 ms`, error `0,00%`.
  - `GET /api/slow`: avg `1.510,60 ms`, median `1.506,00 ms`, P95 `1.539,00 ms`, error `0,00%`.
- **S03 (Beban `/api/health` — 20 user, 100 sampel):** avg `11,4 ms`, P95 `39,9 ms`, throughput `23,09 transaksi/detik`, error `0,00%`.
- **S04 (Beban `/api/slow` — 10 user, 20 sampel):** avg `1.520,6 ms`, P95 `1.548,8 ms`, throughput `2,70 transaksi/detik`, error `0,00%`.

## Daftar Bug yang Ditemukan (V1)

| Issue ID | GitHub Issue | Area | Severity | Priority | Ringkasan Temuan | Status |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| **BUG-01** | `#1` | UI / Functional | Medium | High | Pencarian nama mahasiswa di `/pencarian` bersifat *case-sensitive* (`'andi'` menghasilkan 0 data) | Open (Menunggu V2) |
| **BUG-API-01** / **PF-02** | `#2` | API / Performance Assertion | Medium | High | Endpoint `GET /api/mahasiswa/9999999` mengembalikan HTTP `200 OK` alih-alih `404 Not Found` | Open (Menunggu V2) |

> **Catatan Informasi Non-Defect (Performance Testing):** `PF-01` (`/api/slow` memakai `time.sleep(1.5)` secara sengaja), `PF-03` (APDEX `/api/slow` bernilai `0,000` karena ambang bawaan `F = 1.500 ms`), dan `PF-04` (aplikasi berjalan di Flask development server).

## Matriks Perbandingan V1 vs V2

> Kolom **Actual V2** dan **Status V2** akan diperbarui setelah aplikasi **Mini Academic Portal Versi 2** dirilis.

| ID | Fitur / Endpoint | Expected Result | Actual V1 | Status V1 | Actual V2 | Status V2 |
| :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **TC-10** (`#1`) | Pencarian Nama (`/pencarian`) | Pencarian `'andi'` (huruf kecil) menemukan data `'Andi Pratama'` | 0 data ditemukan (*case-sensitive*) | **FAIL** | *Menunggu rilis V2* | Pending |
| **TC-API-03 / PF-02** (`#2`) | `GET /api/mahasiswa/9999999` | Mengembalikan HTTP `404 Not Found` + pesan data tidak ditemukan | Mengembalikan HTTP `200 OK` dengan `data: null` | **FAIL** | *Menunggu rilis V2* | Pending |
| **TC-01 s/d TC-09, TC-11, TC-12** | Login, Akses Kontrol, Profil, Cari NIM/Kapital, Responsif Mobile, Logout | Seluruh alur berjalan sesuai spesifikasi | Seluruh skenario sesuai ekspektasi | **PASS** | *Menunggu regression test V2* | Pending |
| **API-01, API-02, API-04** | `GET /api/mahasiswa`, `/2026001`, `/api/health` | HTTP `200 OK`, JSON valid, waktu respons `< 1000 ms` | HTTP `200 OK`, seluruh assertion lulus | **PASS** | *Menunggu regression test V2* | Pending |
| **S01, S03, S04** | Performa `/api/health` & `/api/slow` (JMeter) | Error rate `0%`, `/api/health < 500 ms`, `/api/slow ±1.500 ms` | Error `0%`; health `11,4–12,6 ms`; slow `1.510,6–1.520,6 ms` | **PASS** | *Menunggu regression test V2* | Pending |
