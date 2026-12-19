<div align="center">
  <h1>⚖️ NestJS ORM Benchmark</h1>

  <p>
    <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
    <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" />
    <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
    <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white" />
    <img src="https://img.shields.io/badge/TypeORM-FE0803?style=for-the-badge&logo=typeorm&logoColor=white" />
    <img src="https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=for-the-badge&logo=drizzle&logoColor=black" />
    <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
    <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
    <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white" />
  </p>

  <p>
    <strong>Benchmark komparatif lapisan akses data pada REST API NestJS</strong><br />
    Prisma · TypeORM · Drizzle ORM · Raw SQL (<code>pg</code>) dengan beban k6
  </p>

  <p>
    <img src="https://img.shields.io/badge/Status-Research-blue?style=flat-square" />
    <img src="https://img.shields.io/badge/Dataset-480%20samples-informational?style=flat-square" />
  </p>
</div>

---

## 🌟 Overview

**nestjs-orm-benchmark** adalah satu aplikasi REST API berbasis **NestJS** yang dipakai untuk membandingkan empat pendekatan akses data ke **PostgreSQL**:

1. **Prisma** — ORM dengan Prisma Client
2. **TypeORM** — ORM berbasis entity/repository & QueryBuilder
3. **Drizzle ORM** — query builder typed SQL
4. **Raw SQL (`pg`)** — query SQL langsung melalui driver PostgreSQL

Semua pendekatan memakai codebase, skema database, dataset, kontrak repository, konfigurasi pool, dan endpoint yang sama. Hanya satu pendekatan yang dimuat dalam satu proses/container, dipilih lewat environment variable `DATA_ACCESS`, sehingga ORM lain tidak ikut terinisialisasi dan tidak menambah noise pengukuran.

Setiap pendekatan diuji pada empat operasi — **Read**, **Create**, **Join**, dan **Group By** — dengan tiga tingkat konkurensi k6 (**10, 50, 100 VU**). Hasil pengukuran disimpan sebagai JSON mentah dan direkap ke CSV untuk dianalisis lebih lanjut.

---

## ✨ Fitur Utama

- 🧩 **Satu kontrak untuk empat implementasi** — `BookRepository` mendefinisikan `findBooks`, `createBook`, `findLoanDetails`, dan `getBookStats`; setiap ORM wajib mengembalikan bentuk data yang identik
- 🔀 **Pemilihan ORM saat startup** — `DATA_ACCESS=prisma|typeorm|drizzle|raw`; modul yang tidak dipilih tidak pernah di-`require`
- 📊 **Empat operasi benchmark** — Read (`GET /books`), Create (`POST /books`), Join (`GET /loans/details`), Group By (`GET /books/stats`)
- ⚙️ **Pool setara** — `DB_POOL_MAX` (default `10`) diterapkan konsisten ke Prisma, TypeORM, Drizzle, dan `pg` Pool, termasuk timeout antrean (`0`) dan idle lifetime (`300s`)
- 🗄️ **Dataset konsisten** — `db/seed.sql` me-reset dan mengisi 20 kategori, 10.000 buku, 1.000 user, dan 20.000 loan sebelum setiap sampel
- 🚀 **Beban kerja k6** — executor `constant-vus`, warm-up 5 detik (dibuang) + pengukuran 30 detik, metrik `measurement_http_req_duration`, `measurement_http_reqs`, `measurement_error_rate`
- 🎲 **Jadwal acak terkontrol** — `scripts/make_schedule.py` menghasilkan 10 repetisi dengan urutan ORM dan kombinasi operasi/VU yang diacak (seed tetap)
- 🤖 **Runner otomatis & resumable** — `scripts/run-benchmark.sh` me-reset DB, mengganti container API per blok ORM, menjalankan warm-up, menyimpan JSON, memvalidasi `error_rate == 0`, dan membangun ulang CSV
- 📦 **Dockerized & dibatasi resource** — container API dan PostgreSQL masing-masing dibatasi 2 CPU / 2 GB RAM
- 📈 **Output siap analisis** — JSON mentah per sampel + `results.csv` dengan kolom `p95_ms`, `throughput_rps`, `error_rate`, `requests`, `attempts`, `valid`, `timestamp`

---

## 🛠️ Tech Stack

| Kategori          | Teknologi                                    |
| ----------------- | -------------------------------------------- |
| Framework         | NestJS 12 (TypeScript 6)                     |
| Runtime           | Node.js 22                                   |
| Database          | PostgreSQL 16                                |
| Akses Data        | Prisma 6, TypeORM 0.3, Drizzle ORM 0.45, `pg` |
| Load Testing      | k6 (`constant-vus`)                          |
| Containerization  | Docker, Docker Compose                       |
| Linter / Formatter| oxlint, Prettier                             |
| Orkestrasi        | Bash, Python 3, `jq`, `awk`                  |

---

## 📋 Daftar Isi

1. [Environment Configuration](#️-environment-configuration)
2. [Cara Menjalankan Aplikasi](#-cara-menjalankan-aplikasi)
   - [Mode A — Docker Compose (Direkomendasikan)](#mode-a--docker-compose-direkomendasikan)
   - [Mode B — Manual (Lokal, tanpa Docker)](#mode-b--manual-lokal-tanpa-docker)
3. [Menjalankan Benchmark](#-menjalankan-benchmark)
4. [Daftar Endpoint](#-daftar-endpoint)
5. [Project Structure](#-project-structure)
6. [Metrik & Output](#-metrik--output)
7. [Troubleshooting](#️-troubleshooting)

---

## ⚙️ Environment Configuration

Buat file `.env` di root project (file ini tidak di-commit ke git):

```bash
cat > .env <<'EOF'
DATABASE_URL=postgresql://benchmark:benchmark123@localhost:5432/library_benchmark
POSTGRES_USER=benchmark
POSTGRES_PASSWORD=benchmark123
POSTGRES_DB=library_benchmark
DATA_ACCESS=raw
EOF
```

| Variabel                                              | Deskripsi                                                                                                  |
| ----------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `DATA_ACCESS`                                         | Pendekatan aktif: `prisma`, `typeorm`, `drizzle`, atau `raw` (wajib; default Compose: `raw`)               |
| `DATABASE_URL`                                        | Connection string PostgreSQL yang dipakai aplikasi (saat lokal); di Compose, API memakai hostname `postgres` |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | Kredensial database untuk container PostgreSQL di Docker Compose                                           |
| `DB_POOL_MAX`                                         | Ukuran maksimum connection pool (default `10`)                                                             |
| `PORT`                                                | Port aplikasi (default `3000`)                                                                             |

> ⚠️ **Catatan `.env` vs Docker:** di Docker Compose, `DATABASE_URL` milik container API sudah di-set eksplisit ke `postgresql://benchmark:benchmark123@postgres:5432/library_benchmark`, sedangkan `DATA_ACCESS` diteruskan dari environment shell/`.env`. `POSTGRES_USER`, `POSTGRES_PASSWORD`, dan `POSTGRES_DB` tetap dipakai untuk inisialisasi container database.

---

## 🚀 Cara Menjalankan Aplikasi

> ⚠️ **PENTING — Jalankan hanya satu container API pada satu waktu.** Runner benchmark membuat ulang container API dengan `DATA_ACCESS` tertentu dan memakai port host `3000` dan `5432`.

### Mode A — Docker Compose (Direkomendasikan)

Menjalankan API + PostgreSQL di dalam container, dengan batas resource 2 CPU / 2 GB per container.

**Prerequisites:** Docker & Docker Compose.

```bash
git clone https://github.com/WahyuPratama222/nestjs-orm-benchmark.git
cd nestjs-orm-benchmark
# buat .env seperti pada bagian Environment Configuration

# Pilih salah satu pendekatan
DATA_ACCESS=raw docker compose up -d --build
```

Saat container PostgreSQL pertama kali dibuat, `db/schema.sql` dan `db/seed.sql` dijalankan otomatis melalui volume `/docker-entrypoint-initdb.d`.

Cek aplikasi sudah siap:

```bash
curl http://localhost:3000/books
```

Ganti pendekatan dengan recreate container API:

```bash
DATA_ACCESS=prisma docker compose up -d --no-build --force-recreate api
```

Mematikan:

```bash
docker compose down          # pertahankan data volume
docker compose down -v       # hapus volume, init DB akan dijalankan ulang
```

---

### Mode B — Manual (Lokal, tanpa Docker)

Cocok untuk menjalankan aplikasi langsung dengan Node.js dan PostgreSQL yang sudah tersedia di host.

**Prerequisites:** Node.js 22+, PostgreSQL 16 dengan database `library_benchmark`.

```bash
git clone https://github.com/WahyuPratama222/nestjs-orm-benchmark.git
cd nestjs-orm-benchmark

# 1. Install dependency
npm install

# 2. Generate Prisma Client (wajib agar modul Prisma bisa dimuat)
npx prisma generate

# 3. Inisialisasi skema & seed database
psql "$DATABASE_URL" -f db/schema.sql
psql "$DATABASE_URL" -f db/seed.sql

# 4. Jalankan aplikasi dengan pendekatan pilihan
DATA_ACCESS=raw npm run start:dev
```

Build & jalankan mode production lokal:

```bash
npm run build
DATA_ACCESS=prisma npm run start:prod
```

Aplikasi berjalan di `http://localhost:3000`.

---

## 🧪 Menjalankan Benchmark

**Prerequisites tambahan:** `k6`, `jq`, `awk`, `python3`, `curl`, `docker`, dan `docker compose`.

### 1. Generate jadwal pengujian

```bash
python3 scripts/make_schedule.py
```

Skrip ini membuat `schedule.csv` berisi **480 sampel** = 10 repetisi × 4 ORM × (4 operasi × 3 VU). Urutan ORM diacak per repetisi dan urutan kombinasi operasi/VU diacak dengan seed tetap.

### 2. Jalankan runner benchmark

```bash
systemd-inhibit --what=sleep:idle bash scripts/run-benchmark.sh schedule.csv
```

Atau dengan direktori hasil khusus:

```bash
RESULTS_DIR=results_main bash scripts/run-benchmark.sh schedule.csv
```

Yang dilakukan runner untuk setiap sampel:

1. Reset database dengan `db/seed.sql` lalu `ANALYZE`
2. Pada blok `repetisi + ORM` baru: recreate container API, verifikasi `DATA_ACCESS` aktif, dan jalankan warm-up (`read`, 10 VU) yang hasilnya dibuang
3. Jalankan k6 sesuai operasi & VU, simpan JSON ke `results/raw/`
4. Tandai sampel `valid` jika `k6` sukses dan `error_rate == 0`
5. Tambahkan metadata `_runner` (`attempts`, `valid`, `timestamp`) lalu bangun ulang `results/results.csv`

Runner bersifat **resumable** — sampel yang JSON finalnya sudah ada akan dilewati.

### 3. Konfigurasi k6

Semua skenario memakai `k6/bench/config.js`:

| Parameter         | Nilai                                      |
| ----------------- | ------------------------------------------ |
| Executor          | `constant-vus`                             |
| VU yang diizinkan | `10`, `50`, `100` (`VUS` env)              |
| Warm-up           | 5 detik (hasil dibuang)                    |
| Pengukuran        | 30 detik                                   |
| Total durasi      | 35 detik per sampel                        |
| Timeout request   | 10 detik                                   |
| BASE_URL          | `http://localhost:3000` (bisa di-override) |

Menjalankan satu skenario manual:

```bash
ORM=raw VUS=10 OUT=results/manual.json k6 run k6/bench/read.js
```

---

## 🔌 Daftar Endpoint

> Tidak ada prefix `/api` dan tidak ada autentikasi. Semua endpoint mengembalikan JSON.

| Method | Endpoint         | Operasi   | Kegunaan                                                                 |
| ------ | ---------------- | --------- | ------------------------------------------------------------------------ |
| GET    | `/books`         | Read      | Ambil maksimal 100 buku, diurutkan berdasarkan `id`                      |
| POST   | `/books`         | Create    | Tambah satu buku (`title`, `author`, `categoryId`, `stock`), status `201` |
| GET    | `/books/stats`   | Group By  | Statistik per kategori: `categoryId`, `totalBooks`, `totalStock`         |
| GET    | `/loans/details` | Join      | Detail 100 loan: `id`, `bookTitle`, `userName`, `loanedAt`               |

Contoh request Create:

```bash
curl -X POST http://localhost:3000/books \
  -H 'Content-Type: application/json' \
  -d '{"title":"Benchmark-1","author":"Benchmark Test","categoryId":1,"stock":5}'
```

Bentuk respons yang dikembalikan sama untuk semua pendekatan ORM:

```ts
// GET /books
{ id: number; title: string; author: string; categoryId: number; stock: number }[]

// GET /loans/details
{ id: number; bookTitle: string; userName: string; loanedAt: Date }[]

// GET /books/stats
{ categoryId: number; totalBooks: number; totalStock: number }[]
```

---

## 📁 Project Structure

```
nestjs-orm-benchmark/
├── db/
│   ├── schema.sql                 # Skema tunggal untuk semua pendekatan
│   └── seed.sql                   # Reset + seed dataset benchmark
├── prisma/
│   └── schema.prisma              # Model Prisma (dipetakan ke tabel yang sama)
├── k6/bench/
│   ├── config.js                  # Skenario, metrik, dan summary k6
│   ├── read.js
│   ├── create.js
│   ├── join.js
│   └── groupby.js
├── scripts/
│   ├── make_schedule.py           # Generator schedule.csv (480 sampel)
│   └── run-benchmark.sh           # Runner benchmark otomatis & resumable
├── src/
│   ├── api/
│   │   ├── api.module.ts
│   │   ├── books.controller.ts    # /books, /books/stats
│   │   └── loans.controller.ts    # /loans/details
│   ├── common/
│   │   ├── dto/create-book.dto.ts
│   │   └── pg-pool.ts             # Pengaturan pool bersama
│   ├── data-access/
│   │   ├── data-access.module.ts  # Memilih modul berdasarkan DATA_ACCESS
│   │   ├── repository.interface.ts
│   │   ├── prisma/
│   │   ├── typeorm/
│   │   ├── drizzle/
│   │   └── raw/
│   ├── app.module.ts
│   └── main.ts                    # Entry point NestJS
├── Dockerfile                      # Multi-stage build (Prisma + NestJS)
├── docker-compose.yml              # API + PostgreSQL 16 (2 CPU / 2 GB per container)
├── schedule.csv                    # Jadwal pengujian final
├── package.json
└── tsconfig.json
```

---

## 📊 Metrik & Output

### Metrik penelitian

| Metrik           | Deskripsi                                                                 |
| ---------------- | ------------------------------------------------------------------------- |
| `p95_ms`         | Persentil ke-95 waktu respons (ms) pada fase pengukuran                   |
| `throughput_rps` | `requests / 30` — jumlah request sukses per detik dalam fase pengukuran   |
| `error_rate`     | Proporsi request yang statusnya tidak sesuai ekspektasi (200/201)         |
| `requests`       | Jumlah request pada fase pengukuran (tidak termasuk warm-up)              |

### File hasil

| File                          | Isi                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------ |
| `results/raw/<key>.json`      | Hasil k6 per sampel (`orm`, `operation`, `vus`, `p95_ms`, dll.) + metadata `_runner` |
| `results/results.csv`         | Rekap semua sampel sesuai urutan `schedule.csv`                                      |
| `results/discard.json`        | Hasil warm-up yang dibuang                                                           |
| `results/k6.err`              | Stderr k6                                                                             |

Kolom `results.csv`:

```text
repetition, orm_order, combo_order, orm, operation, vus,
p95_ms, throughput_rps, error_rate, requests, attempts, valid, timestamp
```

> 💡 Direktori `results/` di-ignore oleh git. Jangan menghapus baris yang dianggap outlier tanpa alasan metodologis.

---

## 🛠️ Troubleshooting

### Problem: `DATA_ACCESS must be prisma | typeorm | drizzle | raw`

**Penyebab:** environment variable `DATA_ACCESS` belum di-set atau nilainya salah.

**Solusi:** set ke salah satu nilai valid, misalnya `DATA_ACCESS=raw docker compose up -d --force-recreate api` atau isi `DATA_ACCESS=raw` di `.env`.

### Problem: Data database tidak ikut ter-reset setelah mengubah `db/seed.sql`

**Penyebab:** skrip di `/docker-entrypoint-initdb.d` hanya dijalankan saat volume database masih kosong.

**Solusi:** hapus volume lalu jalankan ulang:

```bash
docker compose down -v
docker compose up -d --build
```

Atau reset manual tanpa menghapus volume:

```bash
docker compose exec -T postgres psql -U benchmark -d library_benchmark < db/seed.sql
```

### Problem: `Cannot find module '.prisma/client'` saat menjalankan aplikasi lokal

**Penyebab:** Prisma Client belum di-generate.

**Solusi:** jalankan `npx prisma generate` sebelum build/start.

### Problem: API container gagal start atau `curl http://localhost:3000/books` gagal

**Penyebab:** container masih membangun image, database belum sehat, atau port host `3000` sedang dipakai proses lain.

**Solusi:** cek log container lalu pastikan container PostgreSQL sehat:

```bash
docker compose logs --tail=100 api
docker compose logs --tail=100 postgres
docker compose ps
```

### Problem: `Perintah 'k6' tidak ditemukan` saat menjalankan `run-benchmark.sh`

**Penyebab:** runner membutuhkan `docker`, `curl`, `jq`, `awk`, `python3`, dan `k6` di host.

**Solusi:** install `k6` sesuai sistem operasi lalu jalankan ulang runner — sampel yang sudah selesai akan otomatis dilewati.

### Problem: `port is already allocated` saat menjalankan benchmark

**Penyebab:** container API/PostgreSQL dari sesi lain masih berjalan, atau proses lain memakai port `3000`/`5432`.

**Solusi:** hentikan container yang berjalan terlebih dahulu:

```bash
docker compose down
```

---

<div align="center">
  <sub>Dibuat dan dikembangkan oleh <strong>Wahyu Pratama</strong></sub>

<br /><br />

<a href="https://github.com/WahyuPratama222"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>
<a href="https://www.linkedin.com/in/wahyu-pratama-ptm"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="https://mail.google.com/mail/?view=cm&fs=1&to=wahyupratama110107@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>
