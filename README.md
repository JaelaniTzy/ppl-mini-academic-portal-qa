# PPL Mini Academic Portal — QA & Issue Tracking (V1 vs V2)

Repositori ini digunakan untuk dokumentasi **Jobdesk 6 (GitHub Issues & Matriks Perbandingan V1 vs V2)** pada tugas besar Pengujian Perangkat Lunak (PPL) dengan objek uji **Mini Academic Portal**.

## Ringkasan Eksekusi Pengujian (Versi 1)

| Jenis Pengujian | Penanggung Jawab | Ringkasan Cakupan | Hasil | Status / Error Rate |
| :--- | :--- | :--- | :--- | :---: |
| Functional & UI Testing (Playwright + Manual) | Cecep Ridky | 12 Test Case | 11 PASS, 1 FAIL | 91,7% Lulus |
| API Testing (Postman Desktop) | Rifaldi | 14 Assertions (4 Endpoint) | 13 PASS, 1 FAIL | 92,9% Lulus |
| Performance Testing (Apache JMeter 5.6.3) | Revan Liviana | S01 (Wajib), S02 (API Data), S03 & S04 (Beban) | S01/S03/S04: 0% Error; S02: 10 gagal assertion (`PF-02`) | S02: 33,33% Error |
| Security Testing (OWASP ZAP 2.17.0) | Silvia Agustin | Passive Scan (`127.0.0.1:5001`) | 17 Alerts (0 High, 4 Medium, 9 Low, 4 Info) | Perlu Hardening Header & CSRF |

## Daftar Issue yang Ditemukan (V1)

| Issue ID | GitHub Issue | Area | Severity / Risk | Priority | Ringkasan Temuan | Status |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| **BUG-01** | `#1` | UI / Functional | Medium | High | Pencarian nama mahasiswa di `/pencarian` bersifat *case-sensitive* (`'andi'` menghasilkan 0 data) | Open (Menunggu V2) |
| **BUG-API-01** / **PF-02** | `#2` | API / Performance | Medium | High | Endpoint `GET /api/mahasiswa/9999999` mengembalikan HTTP `200 OK` alih-alih `404 Not Found` | Open (Menunggu V2) |
| **SEC-01** | `#3` | Security | Medium | Medium | Tidak ada token anti-CSRF pada form login, serta header `CSP` dan `X-Frame-Options` belum diset | Open (Menunggu V2) |

## Matriks Perbandingan V1 vs V2

> Kolom **Actual V2** dan **Status V2** akan diperbarui setelah **Mini Academic Portal Versi 2** dirilis minggu depan.

| ID | Fitur / Endpoint | Expected Result | Actual V1 | Status V1 | Actual V2 | Status V2 |
| :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **TC-10** (`#1`) | Pencarian Nama (`/pencarian`) | Pencarian `'andi'` (huruf kecil) menemukan `'Andi Pratama'` | 0 data ditemukan (*case-sensitive*) | **FAIL** | *Menunggu V2* | Pending |
| **TC-API-03 / PF-02** (`#2`) | `GET /api/mahasiswa/9999999` | HTTP `404 Not Found` + pesan data tidak ditemukan | HTTP `200 OK` dengan `data: null` | **FAIL** | *Menunggu V2* | Pending |
| **SEC-01** (`#3`) | Security Headers & Anti-CSRF | Form `POST` punya CSRF token; header `CSP` & `X-Frame-Options` aktif | Tidak ada CSRF token, `CSP`, & `X-Frame-Options` | **FAIL** | *Menunggu V2* | Pending |
| **TC-01 s/d TC-09, TC-11, TC-12** | Login, Akses Kontrol, Profil, Cari NIM/Kapital, Mobile, Logout | Seluruh alur berjalan sesuai spesifikasi | Seluruh skenario sesuai ekspektasi | **PASS** | *Menunggu V2* | Pending |
| **API-01, API-02, API-04** | `GET /api/mahasiswa`, `/2026001`, `/api/health` | HTTP `200 OK`, JSON valid, `< 1000 ms` | HTTP `200 OK`, seluruh assertion lulus | **PASS** | *Menunggu V2* | Pending |
| **S01, S03, S04** | Performa `/api/health` & `/api/slow` | Error `0%`, health `< 500 ms`, slow `±1.500 ms` | Error `0%`; health `11,4–12,6 ms`; slow `1.510,6–1.520,6 ms` | **PASS** | *Menunggu V2* | Pending |
