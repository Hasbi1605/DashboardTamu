# Dashboard Tamu — Rencana Implementasi

> Dokumen ini adalah rencana awal aplikasi Dashboard Tamu sebelum implementasi dimulai.
> Dibuat berdasarkan analisis kebutuhan dari issue #1.

---

## 1. Tujuan Aplikasi

Dashboard Tamu adalah aplikasi web untuk mencatat, mengelola, dan memantau kunjungan tamu secara digital. Tujuannya menggantikan buku tamu fisik dengan sistem yang lebih terstruktur, mudah dicari, dan dapat dimonitor secara real-time.

**Pengguna utama:** Resepsionis / staf front-office yang melayani tamu.

---

## 2. Identifikasi Stack / Framework

Project ini masih kosong (hanya README). Berikut rekomendasi stack yang dipilih:

| Layer          | Teknologi              | Alasan                                                      |
|----------------|------------------------|-------------------------------------------------------------|
| Framework      | **Next.js 14 (App Router)** | Full-stack, SSR, routing mudah, ekosistem besar         |
| Language       | **TypeScript**         | Type safety, mencegah bug runtime                           |
| Styling        | **Tailwind CSS**       | Utility-first, cepat untuk UI modern & responsive           |
| UI Components  | **shadcn/ui**          | Komponen siap pakai, bisa dikustomisasi, tidak bloat         |
| Database       | **SQLite** (dev) / **PostgreSQL** (prod) | Ringan untuk dev, scalable untuk prod  |
| ORM            | **Prisma**             | Schema deklaratif, type-safe query, migration mudah         |
| Validasi       | **Zod**                | Schema validation untuk form dan API                        |
| Form           | **React Hook Form**    | Performa form yang baik, integrasi Zod                      |
| Ikon           | **Lucide React**       | Konsisten dengan shadcn/ui                                  |

---

## 3. Struktur Folder

```
dashboard-tamu/
├── app/                          # Next.js App Router
│   ├── (dashboard)/              # Route group utama (authenticated)
│   │   ├── layout.tsx            # Layout dengan sidebar/navbar
│   │   ├── page.tsx              # Halaman dashboard/ringkasan
│   │   ├── tamu/
│   │   │   ├── page.tsx          # Daftar riwayat tamu
│   │   │   ├── [id]/
│   │   │   │   └── page.tsx      # Detail tamu
│   │   │   └── baru/
│   │   │       └── page.tsx      # Form check-in tamu baru
│   │   └── laporan/
│   │       └── page.tsx          # Halaman laporan (fase 2)
│   ├── api/
│   │   └── tamu/
│   │       ├── route.ts          # GET (list) + POST (create)
│   │       └── [id]/
│   │           └── route.ts      # GET, PATCH, DELETE by id
│   ├── layout.tsx                # Root layout
│   └── globals.css               # Global styles
│
├── components/
│   ├── ui/                       # Komponen dari shadcn/ui (auto-generated)
│   ├── tamu/
│   │   ├── TamuForm.tsx          # Form tambah/edit tamu
│   │   ├── TamuTable.tsx         # Tabel daftar tamu
│   │   ├── TamuCard.tsx          # Card info tamu (untuk detail)
│   │   └── StatusBadge.tsx       # Badge status kunjungan
│   ├── dashboard/
│   │   ├── StatCard.tsx          # Card statistik ringkasan
│   │   └── RecentVisitors.tsx    # Daftar tamu terkini
│   └── layout/
│       ├── Sidebar.tsx           # Navigasi sidebar
│       ├── Topbar.tsx            # Header atas
│       └── MobileNav.tsx         # Navigasi mobile
│
├── lib/
│   ├── prisma.ts                 # Prisma client singleton
│   ├── validations/
│   │   └── tamu.ts               # Zod schema untuk data tamu
│   └── utils.ts                  # Fungsi helper umum
│
├── prisma/
│   ├── schema.prisma             # Definisi schema database
│   └── migrations/               # File migrasi (auto-generated)
│
├── types/
│   └── tamu.ts                   # TypeScript types/interfaces
│
├── hooks/
│   └── useTamu.ts                # Custom hook untuk data tamu
│
├── docs/
│   └── DASHBOARD_TAMU_PLAN.md   # Dokumen rencana ini
│
├── public/                       # Asset statis
├── .env                          # Environment variables (tidak di-commit)
├── .env.example                  # Contoh env variables
├── package.json
├── tailwind.config.ts
├── tsconfig.json
└── next.config.ts
```

---

## 4. Schema Database

### Model `Tamu`

```prisma
model Tamu {
  id               String        @id @default(cuid())
  
  // Data identitas tamu
  namaTamu         String
  instansi         String?       // Opsional: perusahaan/organisasi
  nomorHP          String
  
  // Data kunjungan
  tujuanKunjungan  String
  orangYangDituju  String        // Nama orang yang ingin ditemui
  ruanganYangDituju String?      // Ruangan tujuan (opsional)
  
  // Waktu
  waktuDatang      DateTime      @default(now())
  waktuKeluar      DateTime?     // Null jika masih di dalam
  
  // Status
  status           StatusTamu    @default(DATANG)
  
  // Tambahan
  catatan          String?       // Catatan bebas
  foto             String?       // URL foto (fase 2)
  
  // Audit
  createdAt        DateTime      @default(now())
  updatedAt        DateTime      @updatedAt
}

enum StatusTamu {
  DATANG      // Tamu sudah datang, masih di dalam
  SELESAI     // Kunjungan selesai, tamu sudah keluar
  DIBATALKAN  // Kunjungan dibatalkan
}
```

### Catatan Schema
- `id` menggunakan `cuid()` untuk keamanan (tidak mudah ditebak seperti integer).
- `instansi` dan `ruanganYangDituju` bersifat opsional karena tidak semua tamu dari instansi resmi.
- `waktuKeluar` nullable; diisi saat tamu check-out atau status diubah ke SELESAI.
- `foto` disiapkan untuk fase berikutnya (upload foto tamu).

---

## 5. Halaman & Route

| Route                  | Komponen/Page        | Fungsi                                      |
|------------------------|----------------------|---------------------------------------------|
| `/`                    | `DashboardPage`      | Ringkasan: jumlah tamu hari ini, sedang berkunjung, statistik |
| `/tamu`                | `TamuListPage`       | Tabel riwayat tamu dengan filter & pencarian |
| `/tamu/baru`           | `TamuBaruPage`       | Form check-in tamu baru                     |
| `/tamu/[id]`           | `TamuDetailPage`     | Detail kunjungan + tombol check-out / batalkan |
| `/api/tamu`            | API Route            | GET: list tamu, POST: tambah tamu           |
| `/api/tamu/[id]`       | API Route            | GET: detail, PATCH: update status, DELETE: hapus |

---

## 6. Alur Check-in & Check-out Tamu

### Check-in (Tamu Datang)

```
Resepsionis buka halaman /tamu/baru
        ↓
Isi form:
  - Nama tamu (wajib)
  - Instansi (opsional)
  - Nomor HP (wajib)
  - Tujuan kunjungan (wajib)
  - Orang/ruangan yang dituju (wajib)
  - Catatan (opsional)
        ↓
Klik "Check-in Tamu"
        ↓
Validasi form (Zod)
        ↓
POST /api/tamu
  → Simpan ke DB dengan status = DATANG
  → waktuDatang = sekarang (otomatis)
        ↓
Redirect ke /tamu/[id] (halaman detail)
        ↓
Tamu muncul di dashboard sebagai "sedang berkunjung"
```

### Check-out (Kunjungan Selesai)

```
Resepsionis buka halaman /tamu/[id]
        ↓
Klik tombol "Selesaikan Kunjungan"
        ↓
Konfirmasi dialog
        ↓
PATCH /api/tamu/[id]
  → Update status = SELESAI
  → Update waktuKeluar = sekarang
        ↓
Halaman detail update otomatis
        ↓
Tamu tidak lagi muncul sebagai "sedang berkunjung" di dashboard
```

### Batalkan Kunjungan

```
Resepsionis buka halaman /tamu/[id]
        ↓
Klik tombol "Batalkan Kunjungan"
        ↓
Isi alasan pembatalan (di field catatan)
        ↓
PATCH /api/tamu/[id]
  → Update status = DIBATALKAN
  → Update catatan (opsional)
        ↓
Status tamu berubah menjadi DIBATALKAN
```

---

## 7. Fitur Dashboard (Halaman Utama)

Halaman `/` menampilkan ringkasan:

- **Stat Cards:**
  - Total tamu hari ini
  - Tamu sedang berkunjung (status = DATANG)
  - Tamu selesai hari ini (status = SELESAI)
  - Total tamu bulan ini

- **Tabel Tamu Terkini:** 5-10 tamu terakhir dengan status real-time.
- **Quick Action:** Tombol "Check-in Tamu Baru" menuju `/tamu/baru`.

---

## 8. Rencana Implementasi Bertahap

### Fase 0 — Setup Project (Issue #1 - dokumen ini)
- [x] Analisis kebutuhan
- [x] Pilih stack teknologi
- [x] Rancang struktur folder
- [x] Rancang schema database
- [x] Rancang halaman & route
- [x] Dokumentasikan alur bisnis

### Fase 1 — Inisialisasi Project
- [ ] `npx create-next-app@latest` dengan TypeScript + Tailwind
- [ ] Instalasi dependencies: Prisma, Zod, React Hook Form, shadcn/ui, Lucide
- [ ] Setup Prisma schema + migrasi database awal
- [ ] Setup layout dasar (Sidebar, Topbar)
- [ ] Konfigurasi Tailwind dan shadcn/ui

### Fase 2 — Halaman Check-in (Core Feature)
- [ ] Buat form check-in tamu (`TamuForm.tsx`)
- [ ] Buat API route `POST /api/tamu`
- [ ] Validasi dengan Zod
- [ ] Halaman `/tamu/baru` fungsional

### Fase 3 — Daftar & Detail Tamu
- [ ] Buat API route `GET /api/tamu` (dengan filter/search/pagination)
- [ ] Buat tabel daftar tamu (`TamuTable.tsx`)
- [ ] Halaman `/tamu` dengan filter status dan pencarian
- [ ] Halaman `/tamu/[id]` detail tamu
- [ ] Tombol check-out dan batalkan kunjungan

### Fase 4 — Dashboard Ringkasan
- [ ] Buat komponen `StatCard.tsx`
- [ ] Query statistik tamu (hari ini, sedang berkunjung, bulan ini)
- [ ] Halaman `/` dashboard dengan stat cards dan recent visitors

### Fase 5 — Polish & Responsive
- [ ] Pastikan semua halaman responsive (mobile-first)
- [ ] Tambah loading states dan error handling
- [ ] Empty states yang informatif
- [ ] Konfirmasi dialog untuk aksi destructive
- [ ] Notifikasi toast (berhasil/gagal)

### Fase 6 — Fitur Tambahan (Opsional)
- [ ] Export data tamu ke CSV/Excel
- [ ] Filter laporan berdasarkan rentang tanggal
- [ ] Upload foto tamu
- [ ] Autentikasi (login untuk resepsionis)
- [ ] Cetak badge tamu

---

## 9. Konvensi & Keputusan Teknis

| Topik                | Keputusan                                               |
|----------------------|---------------------------------------------------------|
| Bahasa UI            | Bahasa Indonesia (sesuai konteks penggunaan)            |
| Format tanggal       | `DD MMMM YYYY, HH:mm` (misal: 09 Mei 2026, 14:30)     |
| Timezone             | WIB (UTC+7) — dikonfigurasi di server                   |
| Pagination           | Server-side pagination, 20 item per halaman             |
| ID records           | CUID (bukan UUID, bukan auto-increment integer)         |
| Error handling       | API mengembalikan JSON `{ error: string, details?: ... }` |
| Commit style         | Conventional commits (`feat:`, `fix:`, `docs:`, dll.)   |

---

## 10. Pertimbangan Non-Fungsional

- **Keamanan:** Input di-sanitasi via Zod, tidak ada raw SQL query.
- **Performa:** Gunakan Next.js Server Components untuk halaman yang tidak butuh interaktivitas tinggi; Client Components hanya untuk form dan interaksi.
- **Skalabilitas:** Schema Prisma dirancang agar bisa migrasi dari SQLite ke PostgreSQL tanpa perubahan kode aplikasi.
- **Aksesibilitas:** Komponen shadcn/ui sudah accessible by default (ARIA attributes).

---

*Dokumen ini akan diperbarui seiring perkembangan implementasi.*
*Terakhir diperbarui: 09 Mei 2026*
