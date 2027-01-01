# Product Requirements Document (PRD)

> **Document Status:** Draft
>
> **Last Updated:** 30 Desember 2026
>
> **Product Manager:** _(tidak tercantum di dokumen sumber)_
>
> **Contributors:** _(tidak tercantum di dokumen sumber)_

---

## Catatan Penyesuaian Scope MVP

PRD ini disusun dari dua dokumen sumber (User Stories MVP dan Acceptance Criteria dan Kriteria Keberhasilan MVP, keduanya versi 23 Oktober 2026). Teks sumber dipertahankan apa adanya. Keputusan scope MVP tambahan diterapkan dengan cara **menandai** butir yang terdampak, bukan menghapusnya, supaya isi sumber tetap utuh dan bisa ditelusuri. Keputusan arsitektur implementasi terbaru dicatat terpisah di bawah dan pada bagian _Technical Specifications_.

| Keputusan scope MVP                                     | Cara penerapan di dokumen ini                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Preset subtitle otomatis (Phase 1)**                  | Ditambahkan 30 Desember 2026: opsi Job `subtitlePreset` (`none`, `bold`, `clean`, `classic`; default API/DB `none`, default form UI `bold`) di-burn-in ke video memakai word timestamp Whisper yang sama. Tanpa editor teks/timing/posisi/font, tanpa re-render/backfill. Phase 1 hanya bahasa `id`/`en`; bahasa lain melewati subtitle dengan peringatan log. SRT sidecar, default/locking subtitle campaign, dan preset tambahan ditunda ke Phase 2. Butir sumber yang diperbarui: US-06, AC-3.3, US-06.1, US-06.2, US-18.2, parameter `subtitles`. Lihat US-28. |
| **Tidak ada editor**                                    | Ditambahkan ke bagian Non-Goals. Tidak ada butir sumber yang diubah.                                                                                                                                                                                                                                                                                                                                                            |
| **Analisis AI lewat Cloudflare Workers AI**              | Analisis AI memakai Cloudflare Workers AI melalui HTTPS API. Transkrip video dikirim ke layanan Cloudflare untuk dianalisis. Butir fallback heuristik ditandai `[DI LUAR SCOPE MVP: tanpa fallback heuristik]`: bagian heuristik pada AC-2.8, US-10.1, dan bagian fallback pada US-10.4.                                                                                                                                       |
| **Tanpa input jumlah klip**                             | Jumlah klip mengikuti isi video dan ditentukan oleh ambang kualitas minimum pada skor klip. Tidak ada input jumlah klip dari pengguna; pembatas ada di sisi input (ukuran file MAX_UPLOAD_MB dan durasi video MAX_VIDEO_MINUTES), dengan batas pengaman teknis 100 klip per Job. Butir terdampak ditandai `[DI LUAR SCOPE MVP: tanpa input jumlah klip]`: AC-2.2, US-04.1 (bagian jumlah klip), US-04.2, dan parameter `clips`. Butir baru: AC-2.9 dan US-11.2. Butir diubah: US-07.1 dan US-07.3. |
| **Arsitektur backend MVP**                              | Frontend React dipisah dari backend. Backend menggunakan NestJS + Prisma + PostgreSQL untuk API dan metadata job/klip. Pipeline media/AI berjalan di Python Worker sebagai proses/service terpisah. File disimpan di local filesystem bersama (`data/jobs/<id>`). Komunikasi NestJS–worker melalui internal HTTP; antrean tetap in-memory dan diproses satu per satu. Redis/BullMQ dan object storage tidak digunakan pada MVP. |
| **Tanpa TTL dan tanpa penghapusan otomatis**            | Job dan file hasil tidak dihapus otomatis. Tidak ada `JOB_TTL_HOURS` dan tidak ada pemindaian saat server dinyalakan. `source.*` dihapus setelah render berhasil; Job gagal mempertahankan file sumber. Transcript, klip, dan thumbnail dipertahankan. Penghapusan manual tersedia lewat `DELETE /api/jobs/{id}` sejak 18 Desember 2026. |
| **Tanpa endpoint status sistem publik**                 | Tidak ada `/api/status`. Diagnostik dilakukan lewat log NestJS/Worker dan `GET /health` milik Python Worker, yang tidak memerlukan token dan tidak memanggil layanan LLM eksternal. |
| **Retry adalah Job baru**                               | Tombol “Coba lagi” mengirim `POST /api/jobs` baru dengan input dan opsi yang sama. Job lama yang gagal tidak diubah. |

| **Smart reframe otomatis (framing)**                     | Opsi framing `pad` (letterbox lama; default API/DB), `smart` (hybrid otomatis per shot; default form UI), dan `blur` (blur-fill seluruh klip tanpa zoom; ditambahkan 1 Januari 2027). Mode `smart` memakai basic face/subject tracking otomatis untuk framing; mode `blur` tidak memakai deteksi wajah/scene. Active speaker/diarization, crop/zoom manual, dan editor tetap di luar scope. Lihat AC-3.2 dan US-05.5–05.8. |
| **Template klip `title_card` + hook title AI**          | Opsi pembuatan Job baru, default `none`: banner putih full width di bagian atas video berisi hook hasil AI, posisi tetap atas, maksimal 3 baris, statis sepanjang klip. Bukan editor; hook hanya tampil di video dan tidak disimpan di DB/dikembalikan API; klip yang sudah selesai tidak dapat diubah templatenya. Lihat US-25 dan Non-Goals. |
| **Caption posting otomatis per klip**                   | Setiap klip Job baru (semua `clipTemplate`) mendapat `caption` dan `hashtags` berbahasa Indonesia dari panggilan LLM analisis yang sama. Read-only/copy-only di UI: tanpa field form/opsi Job baru, tanpa editor teks. Kredit `Sumber: <sourceUrl>` otomatis untuk Job URL; ZIP menyertakan `captions.txt`. Job lama tidak di-backfill. Lihat US-26. |
| **Campaign Kit reusable**                               | Campaign disimpan di tabel `campaigns` dan dikelola lewat halaman `/campaigns` (CRUD + aset logo/poster). Brief campaign masuk ke panggilan LLM analisis yang sama sebagai konteks editorial; durasi klip wajib ketat `min <= durasi <= max` tanpa toleransi; hashtag wajib digabung deterministik di depan hashtag AI (total ≤10); logo tampil pojok atas (kiri/kanan otomatis menghindari wajah, default kanan), poster full-frame 4 detik terakhir, CTA bottom-center 4 detik terakhir atau sepanjang klip; `hookMaxPercent` membatasi banner `title_card` ke persentase awal durasi; mode caption `template` mendukung `{hook}` dan mempertahankan baris baru/emoji; checklist posting hanya read-only + salin di Project Detail. Job menyimpan snapshot campaign dan menyalin aset ke direktori Job sehingga edit/hapus campaign tidak mengubah Job lama. Non-campaign/Job lama berperilaku seperti v1.3.0. Tanpa editor posisi/warna/font, tanpa auto-posting/auto-bio, tanpa jaminan 100% patuh do & don't, tanpa hook eksternal, tanpa multi-sumber, tanpa backfill/re-render. Lihat US-27. |

Catatan lain tentang dokumen sumber:

- US-10, US-11, dan US-18 punya acceptance criteria di dokumen Acceptance Criteria, tetapi teks cerita dan prioritasnya tidak ada di dokumen User Stories. Di PRD ini ketiganya ditampilkan dengan judul dan kriterianya saja.
- Penomoran AC pada F2 di dokumen sumber melompat dari AC-2.6 ke AC-2.8. Penomoran dipertahankan.

---

## Executive Summary

**Product Name:** Clipze

**Problem Statement:**

Kreator (podcaster, streamer, atau pemilik konten) punya video panjang dan ingin memotongnya jadi klip pendek untuk Shorts, Reels, atau TikTok. Mereka tidak diasumsikan paham teknis editing video, dan tidak ingin menonton ulang berjam-jam rekaman untuk menemukan momen yang layak dipotong.

**Proposed Solution:**

Satu alur sederhana yang berfungsi dari ujung ke ujung: video masuk, AI memilih momen berpotensi viral, lalu klip bisa diunduh, dengan hasil yang cukup layak untuk dipakai. Aplikasi dijalankan dan dirawat oleh pemilik (developer) di komputernya sendiri. Frontend menggunakan React; backend API dan pengelolaan job menggunakan NestJS; metadata disimpan di PostgreSQL melalui Prisma; pipeline media/AI dijalankan oleh Python Worker. Untuk scope MVP: analisis AI hanya lewat Cloudflare Workers AI, subtitle otomatis lewat preset (tanpa editor subtitle), tanpa editor, dan tanpa input jumlah klip (jumlah klip mengikuti isi video).

**Success Metrics:**

- Keandalan: minimal 9 dari 10 video uji selesai diproses tanpa error, dan setiap kegagalan punya pesan yang jelas.
- Kualitas potongan: minimal 90% klip dimulai dan berakhir di batas kalimat, dan 100% berada dalam rentang durasi.
- Kualitas pilihan: dari 5 klip berskor tertinggi per video, rata-rata minimal 2 klip dinilai “layak posting” oleh penilai manusia, tanpa diedit ulang.
- Metrik lengkap (8 aspek) ada di bagian _Success Metrics (Detailed)_.

**Launch Target:** _(tidak tercantum di dokumen sumber)_

---

## Background & Context

### Why Now?

_Tidak tercantum di dokumen sumber._

### User Research & Insights

- **Research Methods:** _Tidak tercantum di dokumen sumber._
- **Key Findings:**
  - _Tidak tercantum di dokumen sumber._
- **User Quotes:**

> _Tidak tercantum di dokumen sumber._

### Market Analysis

- **Market Size:** _Tidak tercantum di dokumen sumber._
- **Competitive Landscape:** _Tidak tercantum di dokumen sumber._
- **Differentiation:** _Tidak tercantum di dokumen sumber._

---

## Goals & Success Criteria

### Business Goals

1. **Tujuan MVP:** membuktikan bahwa satu alur sederhana berfungsi dari ujung ke ujung, yaitu video masuk, AI memilih momen berpotensi viral, lalu klip bisa diunduh, dengan hasil yang cukup layak untuk dipakai.
2. **Definition of Done MVP tercapai** (lihat subbagian _Definition of Done_ di bawah).
3. _Tujuan bisnis lain tidak tercantum di dokumen sumber._

### User Goals

1. **Kreator** bisa memproses rekaman dari komputernya (unggah file) atau dari link video tanpa mengunduh manual (US-01, US-02).
2. **Kreator** menemukan momen berpotensi viral tanpa menonton ulang berjam-jam rekaman, dengan klip yang sesuai platform tujuan dan tidak terpotong di tengah ucapan (US-04, US-05, US-07, US-08).
3. **Kreator** bisa memantau proses, memutar pratinjau, dan mengunduh hasil tanpa terjebak di layar yang menggantung (US-12, US-13, US-15, US-16).
4. **Pemilik** bisa menjalankan dan merawat aplikasi di komputernya sendiri dengan aman (US-19 sampai US-24).

### Success Metrics (Detailed)

Ukur dengan set uji minimal 10 video nyata (campuran podcast, wawancara, dan tutorial, dalam bahasa Indonesia dan Inggris, durasi 5 sampai 60 menit).

| Metric                  | Baseline       | Target                                                                                                                                                                                                                                                                       | Timeframe          | Measurement Method                                                              |
| ----------------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------------------------------------------------- |
| Keandalan               | _Belum diukur_ | Minimal 9 dari 10 video selesai diproses tanpa error. Setiap kegagalan punya pesan yang jelas.                                                                                                                                                                               | _Tidak dinyatakan_ | Set uji minimal 10 video nyata                                                  |
| Kualitas potongan       | _Belum diukur_ | Minimal 90% klip dimulai dan berakhir di batas kalimat, dan 100% berada dalam rentang durasi.                                                                                                                                                                                | _Tidak dinyatakan_ | Set uji minimal 10 video nyata; penilaian manusia untuk batas kalimat (US-08.2) |
| Kualitas pilihan        | _Belum diukur_ | Dari 5 klip berskor tertinggi per video, rata-rata minimal 2 klip dinilai “layak posting” oleh penilai manusia, tanpa diedit ulang.                                                                                                                                          | _Tidak dinyatakan_ | Penilai manusia pada set uji                                                    |
| Nilai tambah LLM        | _Belum diukur_ | Dengan Cloudflare Workers AI, klip teratas dinilai lebih baik daripada pembanding non-heuristik pada minimal 60% video. Kalau tidak tercapai, LLM belum layak jadi mesin utama. **[Ditunda: pembanding heuristik dikeluarkan karena analisis hanya lewat Cloudflare Workers AI; pembanding pengganti belum ditetapkan. Lihat Open Questions.]** | _Tidak dinyatakan_ | Penilaian pada set uji                                             |
| Akurasi subtitle        | _Belum diukur_ | Tidak ada kata kunci yang salah fatal pada minimal 80% klip. Model Whisper bisa dinaikkan (medium atau large-v3) bila belum tercapai. **[Diperbarui 30 Desember 2026: subtitle preset otomatis (US-28) tersedia untuk bahasa `id`/`en`; penilaian visual/akurasi pada set uji belum dilakukan.]**                                                                       | _Tidak dinyatakan_ | Penilaian pada set uji                                                          |
| Kecepatan (target awal) | _Belum diukur_ | Video 10 menit selesai dalam 10 menit atau kurang pada CPU biasa dengan Whisper small, dan jauh lebih cepat dengan GPU. Angka ini harus dikalibrasi setelah diukur di perangkat pengguna.                                                                                    | _Tidak dinyatakan_ | Pengukuran waktu proses pada perangkat pengguna                                 |
| Kemudahan pakai         | _Belum diukur_ | Pengguna baru bisa dari membuka halaman sampai mengunduh klip pertama tanpa bantuan, dengan paling banyak 4 klik utama setelah memilih video.                                                                                                                                | _Tidak dinyatakan_ | Uji pengguna baru                                                               |

**Catatan penting:** skor “potensi viral” adalah penilaian AI, bukan prediksi jumlah penonton. Di tahap MVP, keberhasilan diukur lewat penilaian manusia, bukan views. Validasi sebenarnya baru terjadi kalau klip diposting dan performanya dicatat. Itu bisa jadi metrik lanjutan, misalnya persentase klip yang melebihi rata-rata views akun.

### Definition of Done

MVP dianggap selesai kalau:

1. Semua AC di bagian _Product Requirements_ lulus.
2. Minimal 8 dari 10 video uji memenuhi tabel _Success Metrics (Detailed)_.
3. Satu orang yang belum pernah melihat proyek ini berhasil menjalankannya dari README di komputernya sendiri, termasuk di Windows atau macOS kalau itu target pengguna.
4. Tidak ada error yang membuat server berhenti saat job gagal.

### Non-Goals (Out of Scope)

Dari dokumen sumber:

- ~~Face tracking untuk crop~~ **[DIPINDAHKAN KE SCOPE MVP 25 Desember 2026: basic face/subject tracking otomatis tersedia sebagai opsi framing `smart` (AC-3.2, US-05.5–05.7); face tracking lanjutan/active speaker, audio diarization, crop/zoom manual, dan editor tetap di luar scope.]**
- Pemisahan pembicara
- Editor teks
- B-roll
- ~~Caption dan hashtag otomatis~~ **[DIPINDAHKAN KE SCOPE MVP 28 Desember 2026: caption posting dan hashtag otomatis per klip tersedia read-only/copy-only untuk Job baru (US-26). Subtitle di dalam video ditambahkan 30 Desember 2026 sebagai preset otomatis (US-28). Edit caption manual/editor teks, caption berbeda per platform, auto-upload ke media sosial, dan backfill Job lama tetap di luar scope.]**
- Akun dan tim
- Antrean/job execution yang persisten (job yang sedang queued/running tidak otomatis dilanjutkan setelah server restart; metadata job tersimpan di PostgreSQL)
- Publikasi langsung ke platform sosial

Ditambahkan sebagai keputusan scope MVP:

- Editor subtitle dan kontrol manual teks/timing/posisi/font/warna subtitle; SRT sidecar, default/locking subtitle per campaign, dan preset subtitle tambahan (Phase 2). Subtitle Phase 1 hanya lewat preset otomatis `none`/`bold`/`clean`/`classic` (US-28).
- Editor (tidak ada editor)
- Pemrosesan analisis selain lewat Cloudflare Workers AI (tidak ada fallback heuristik, tidak ada penyedia LLM lain)
- Input jumlah klip oleh pengguna (jumlah klip mengikuti isi video lewat ambang kualitas; pembatas utama adalah ukuran file dan durasi video, dengan batas pengaman teknis 100 klip)
- Pemilihan pembicara aktif (audio diarization), pemilihan titik fokus/crop/zoom manual, zoom tambahan di luar crop-penuh, dan face tracking lanjutan di luar framing otomatis mode `smart`
- Kustomisasi template di luar `title_card` (posisi selain atas, warna, font, ukuran, padding, atau alignment), edit teks/hook manual per klip, animasi banner, halaman manajemen/galeri template, serta ganti template atau re-render setelah Job selesai. "Tidak ada editor" tetap berlaku: pilihan `title_card` hanya menambahkan banner otomatis dengan hook AI, bukan editor teks atau video.
- Edit caption/hashtag manual per klip atau editor teks caption di UI (caption posting hanya read-only dan dapat disalin)
- Caption berbeda per platform (TikTok/Reels/Shorts), pilihan gaya/emoji/CTA, atau pengaturan jumlah hashtag oleh pengguna
- Auto-upload/publikasi ke media sosial dan penjadwalan posting
- Backfill caption untuk Job lama atau regenerate caption per klip
- Logika atau fitur khusus per campaign di kode: semua perbedaan antar-campaign harus lewat data Campaign Kit (US-27)
- Editor overlay campaign (posisi, ukuran, warna, font, animasi), template title card baru, atau penggantian title card per campaign; posisi logo/poster/CTA dan gaya CTA/banner ditetapkan otomatis
- Auto-posting ke TikTok/Instagram/YouTube, auto-tag akun, ganti bio/link bio otomatis, follow/subscribe channel otomatis, atau perubahan akun apa pun oleh sistem; checklist posting hanya pengingat read-only
- Jaminan 100% patuh terhadap larangan/do & don't brief campaign tanpa review manusia; brief hanya mengarahkan AI
- Hook eksternal/premium footage, beberapa video sumber dalam satu Job, mencampur klip dari beberapa video, aturan “wajah muncul dalam 10 detik pertama”, atau penanda hook khusus per campaign
- Placeholder caption campaign selain `{hook}` (mis. `{title}`, `{hashtags}`), variasi caption otomatis, emoji picker, caption per platform
- Re-render Job lama, mengubah opsi Job setelah dibuat, atau memigrasikan/backfill Job lama ke campaign
- Pembersihan otomatis `data/campaigns/` (TTL) atau perubahan kebijakan retensi Job

---

## User Personas & Use Cases

### Primary Persona: Kreator

- **Role:** Podcaster, streamer, atau pemilik konten yang punya video panjang dan ingin memotongnya jadi klip pendek untuk Shorts, Reels, atau TikTok.
- **Goals:** Memotong video panjang menjadi klip pendek yang sesuai platform tujuan tanpa menonton ulang berjam-jam rekaman.
- **Pain Points:** Tidak perlu menonton ulang berjam-jam rekaman; tidak perlu mengunduh video dari link secara manual (lihat US-02 dan US-07). Pain point lain tidak dirinci di dokumen sumber.
- **Technical Proficiency:** Tidak diasumsikan paham teknis editing video.
- **Context:** Memakai halaman web aplikasi; video bisa berasal dari komputer sendiri atau dari link (mis. YouTube); klip dipakai untuk Shorts, Reels, atau TikTok.

### Secondary Persona: Pemilik

- **Role:** Developer yang menjalankan dan merawat aplikasi ini di komputernya sendiri.
- **Goals:** Cepat tahu apa yang kurang saat ada masalah, menyesuaikan model dan batas sesuai kemampuan komputer tanpa mengubah kode, menjaga memori dan disk tidak penuh, dan menjaga data di komputer tetap aman.
- **Pain Points:** Komputer kehabisan memori saat banyak permintaan; disk penuh oleh video sumber dan hasil lama (lihat US-21 dan US-22).
- **Technical Proficiency:** Developer (tingkat teknis lebih spesifik tidak dinyatakan).
- **Context:** Komputernya sendiri; konfigurasi lewat environment variable; panduan menjalankan lewat README.

### Key Use Cases

Use case di bawah disusun dari alur yang tersirat pada acceptance criteria dokumen sumber.

#### Use Case 1: Kreator mengubah file video menjadi klip siap unduh

**Actor:** Kreator

**Preconditions:** Aplikasi berjalan di komputer pemilik; ffmpeg, model Whisper, dan kredensial Cloudflare Workers AI (`CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_MODEL`) tersedia. UI tidak menampilkan chip status sistem.

**Flow:**

1. Kreator memilih file lewat klik atau drag and drop; nama file dan ukurannya (MB) tampil di area upload (AC-1.1, US-01.4).
2. Kreator opsional memilih Campaign (default “Tanpa campaign”); bila campaign dipilih, preset durasi diganti ringkasan rentang durasi ketat campaign dan aturan lain mengikuti campaign. Tanpa campaign, kreator memilih preset durasi klip hasil: Pendek 15–30 detik, Sedang 30–60 detik (default), atau Panjang 60–90 detik. Kreator memilih bahasa ucapan (Deteksi otomatis sebagai default, Bahasa Indonesia, atau English); memilih rasio aspek output (16:9, 9:16, atau 1:1); lalu memilih framing (`Smart reframe (otomatis)` sebagai default, `Latar blur`, atau `Latar hitam`) dan template klip (`Tanpa template` default atau `Title card putih`). Durasi berlaku untuk setiap klip hasil, bukan segmen video sumber. Tidak ada kontrol editor, crop/zoom manual, atau jumlah klip. Kartu video sumber di halaman Pre-processing menampilkan thumbnail video sumber dan judulnya: untuk upload memakai pratinjau video serta nama file tanpa ekstensi; untuk URL meminta metadata best-effort (`POST /api/jobs/source-preview`) dan menampilkan judul asli serta thumbnail bila tersedia, dengan fallback judul turunan dan kotak gradient saat memuat/gagal.
3. System membuat job dengan id 12 karakter heksadesimal dan memprosesnya satu per satu bila ada job lain (US-01.1, AC-4.3).
4. System menampilkan persentase progres 0–100 yang naik monoton; tanpa stepper, nama tahap, atau centang tahap di UI. URL tetap memuat hash id job (AC-4.1, AC-4.4). Kartu Processing menampilkan thumbnail video sumber (bila sudah tersedia; fallback kotak gradient) dan judul video sumber (nama file tanpa ekstensi untuk upload; judul asli video untuk URL) yang menjadi judul proyek permanen.
5. System mentranskripsi video dengan timestamp per kata, Cloudflare Workers AI memilih momen berpotensi viral, klip di bawah ambang kualitas minimum tidak dipakai, lalu setiap klip dirender sebagai mp4 (AC-2.1, AC-2.9, AC-3.1).
6. Kreator melihat kartu tiap klip (judul, skor x/10, rentang waktu, durasi, alasan, serta caption posting dan hashtag read-only) dan memutar pratinjaunya. Untuk Job campaign, kartu ringkasan campaign (rentang durasi ketat, hashtag wajib, fitur aktif, checklist posting read-only) tampil setelah judul Job. (US-09.1, US-15.1, US-26.1, US-26.6, US-27.11)
7. Kreator menyalin caption per klip atau semua caption, menyalin checklist posting bila ada, lalu mengunduh satu klip atau semua klip dalam satu ZIP yang juga berisi `captions.txt` (AC-3.5, US-26.6, US-26.7, US-27.11).

**Expected Outcome:** Kreator mendapat klip yang dimulai dan berakhir di batas kalimat, dalam rentang durasi yang diminta (untuk campaign: ketat sesuai campaign) dan mengikuti aturan campaign, siap diposting.

**Edge Cases:** Format tidak didukung (400), file melebihi MAX_UPLOAD_MB (413), video melebihi MAX_VIDEO_MINUTES, file rusak, video tanpa ucapan, tidak ada segmen cocok (termasuk durasi campaign yang terlalu sempit), campaign tidak ditemukan/aset campaign tidak tersedia. Setiap kegagalan tampil sebagai pesan error di UI plus tombol “Coba lagi” (AC-1.2, AC-1.3, AC-1.6, AC-1.7, AC-2.1, AC-4.2, US-11.1).

#### Use Case 2: Kreator memproses video dari link

**Actor:** Kreator

**Preconditions:** Link video http/https publik (mis. YouTube).

**Flow:**

1. Kreator menempelkan link video.
2. System membuat job; progres naik selama pengunduhan dan file `source.*` muncul di folder job (US-02.1).
3. System melanjutkan seperti Use Case 1 (langkah 4 sampai 7).

**Expected Outcome:** Klip siap diunduh tanpa Kreator mengunduh video sumber secara manual.

**Edge Cases:** Link tidak diawali http/https ditolak (400); request tanpa file dan tanpa link ditolak; link privat atau 404 membuat status job menjadi error dengan pesan sementara server tetap melayani request lain (AC-1.4, AC-1.5, US-02.4).

#### Use Case 3: Pemilik memeriksa dan menyesuaikan aplikasi

**Actor:** Pemilik

**Preconditions:** Aplikasi terpasang di komputer pemilik.

**Flow:**

1. Pemilik memeriksa prasyarat aplikasi melalui konfigurasi, log, atau API; tidak ada chip status sistem di UI.
2. Pemilik mengatur model dan batas lewat environment variable, lalu menjalankan ulang server (US-20.1).
3. System mengantrekan beberapa job dan memprosesnya satu per satu; job dan file hasil tidak dihapus otomatis (AC-4.3, AC-4.6).

**Expected Outcome:** Pemilik cepat tahu apa yang kurang saat ada masalah, tanpa mengubah kode.

**Edge Cases:** Cloudflare Workers AI tidak dapat dihubungi atau kredensial/kuota bermasalah: `GET /health` milik Worker tetap merespons karena tidak memanggil layanan LLM eksternal; kegagalan layanan AI muncul sebagai status error Job dengan pesan yang jelas (US-19.2).

---

## Product Requirements

### Functional Requirements

Prioritas mengikuti dokumen User Stories: **Must** (tanpa ini MVP gagal) = P0, **Should** (sangat dianjurkan) = P1, **Could** (ditunda bila waktu mepet) = P2. Kolom “AC” di dokumen sumber merujuk ke nomor acceptance criteria tingkat fitur. Tanda di akhir butir menunjukkan cara memeriksa: API (curl atau pytest), UI (browser), File (ffprobe atau folder `data/jobs/<id>`).

#### Acceptance Criteria Tingkat Fitur

Kriteria tingkat fitur tetap berlaku di samping kriteria per user story.

**F1. Input video (upload atau link)**

- [ ] **AC-1.1** Pengguna bisa memilih file lewat klik atau drag and drop. Format yang diterima: mp4, mov, mkv, webm, m4v (video).
- [ ] **AC-1.2** File dengan format lain ditolak dengan pesan yang jelas (HTTP 415), tanpa membuat job.
- [ ] **AC-1.3** File yang melebihi MAX_UPLOAD_MB ditolak (HTTP 413) dan file sementara di `data/tmp` dibersihkan dari disk.
- [ ] **AC-1.4** Pengguna bisa memasukkan link http/https (mis. YouTube) lewat field `sourceUrl`. Link yang tidak diawali http/https ditolak.
- [ ] **AC-1.5** Request tanpa file dan tanpa link ditolak dengan pesan yang jelas.
- [ ] **AC-1.6** Video lebih panjang dari MAX_VIDEO_MINUTES menghasilkan error yang menyebut batasnya.
- [ ] **AC-1.7** File yang bukan video/audio valid menghasilkan pesan error yang bisa dipahami, bukan crash.

**F2. Analisis AI**

- [ ] **AC-2.1** Video ditranskripsi dengan timestamp per kata. Kalau tidak ada ucapan terdeteksi, pengguna mendapat pesan yang jelas.
- [ ] **~~AC-2.2** Sistem menghasilkan jumlah klip yang ditentukan oleh user.~~ **[DI LUAR SCOPE MVP: tanpa input jumlah klip. Digantikan AC-2.9.]**
- [ ] **AC-2.3** Setiap klip punya: judul, alasan, skor potensi viral (1 sampai 10), waktu mulai/selesai, dan durasi.
- [ ] **AC-2.4** Durasi klip berada dalam rentang yang diminta, dengan toleransi kecil (sekitar 30%) untuk Job tanpa campaign. Untuk Job dengan campaign, berlaku rentang ketat campaign tanpa toleransi (`min <= durasi <= max`, AC-2.11).
- [ ] **AC-2.5** Klip tidak saling tumpang tindih.
- [ ] **AC-2.6** Klip dimulai dan berakhir di batas kalimat, bukan terpotong di tengah kata.
- [ ] **AC-2.8** Kalau respons LLM rusak atau berisi id yang tidak valid, sistem tidak crash. Item tidak valid dibuang. Bila seluruh respons tidak valid atau tidak ada item valid, Job berstatus error dengan pesan “Analisis AI gagal menghasilkan klip yang valid.” dan tidak memakai fallback heuristik.
- [ ] **AC-2.9** **[BARU: keputusan scope MVP]** Jumlah klip mengikuti isi video: klip dengan skor di bawah ambang kualitas minimum tidak ditampilkan, dan tidak ada input jumlah klip dari pengguna. Nilai awal ambang adalah skor 7 dari 10 dan dapat diatur pemilik lewat `CLIP_MIN_SCORE`. Nilai ini dikalibrasi dari uji pada set 10 video nyata dengan membandingkan skor klip terhadap penilaian manusia “layak posting”. Worker menerapkan batas pengaman teknis maksimum 100 klip per Job.
- [ ] **AC-2.10** **[BARU: 28 Desember 2026]** Caption posting dan hashtag diminta untuk setiap klip dalam panggilan LLM analisis yang sama per chunk (bukan panggilan kedua) dengan `caption`/`hashtags` sebagai properti opsional (tidak `required`) di JSON schema. Caption divalidasi/dibersihkan (maks. 300 karakter, tanpa emoji/tanda kutip pembungkus) dan hashtag dinormalisasi (huruf kecil, diawali `#`, hanya huruf/angka/underscore, unik, maks. 10 tag, tiap tag maks. 30 karakter setelah `#`). Field yang kosong/invalid menjadi `caption: null` dan/atau `hashtags: []` tanpa membatalkan klip atau Job. Untuk Job URL, Worker menambahkan `\n\nSumber: <sourceUrl>` pada caption yang tidak kosong; Job upload tidak mendapat baris sumber otomatis.
- [ ] **AC-2.11** **[BARU: 29 Desember 2026]** Untuk Job dengan campaign, brief campaign (maks. 4000 karakter) dikirim ke Worker lewat `options.campaign` dan dimasukkan ke panggilan LLM analisis yang sama per chunk sebagai konteks editorial yang dibungkus blok khusus beserta instruksi penjaga (tidak boleh mengubah format, skema JSON, bahasa, atau aturan skor; tidak ada panggilan AI kedua). Kandidat klip di luar rentang ketat `minDurationSeconds <= durasi <= maxDurationSeconds` (5–180 detik, `min < max`) ditolak tanpa toleransi; preset `durationSeconds` diabaikan untuk Job campaign dan disimpan `null`. Bila tidak ada kandidat valid, Job `error` dengan pesan yang ada. Kegagalan/kekosongan brief tidak mengubah format output; Job tanpa campaign tetap memakai toleransi ±30% dan tidak mengirim brief.
- [ ] **AC-2.12** **[BARU: 29 Desember 2026]** Untuk Job dengan campaign yang memiliki `requiredHashtags` (0–10 tag tervalidasi), Worker menggabungkan hashtag wajib di depan hashtag AI secara deterministik: dedupe case-insensitive, total maksimal 10 tag, hashtag wajib dipertahankan lebih dulu. Hasil tersimpan di `Clip.hashtags`, tampil di kartu klip, `captions.txt`, dan ZIP sama seperti hashtag biasa. Tanpa `requiredHashtags`, perilaku hashtag sama seperti v1.3.0.
- [ ] **AC-2.13** **[BARU: 29 Desember 2026]** Untuk Job dengan campaign `captionMode=template`, Worker memakai `captionTemplate` (1–1000 karakter, wajib berisi/diisi saat mode template) dan mengganti setiap `{hook}` dengan hook AI (maks. 64 karakter; fallback `hook_title` → `title` → `Klip N`). Hook AI diminta pada panggilan LLM yang sama walaupun `clipTemplate=none`; `hook_title` tetap tidak disimpan/dikembalikan API. Teks template dipertahankan apa adanya termasuk baris baru dan emoji; untuk Job URL baris `\n\nSumber: <sourceUrl>` tetap ditambahkan; caption final dibatasi ≤1000 karakter UTF-16 (bagian template/AI dipotong lebih dulu, baris sumber dipertahankan). `captionTemplate` diabaikan saat `captionMode=ai`.

**F3. Render dan unduh**

- [ ] **AC-3.1** Setiap klip dirender sebagai mp4 (H.264 dan AAC) yang bisa diputar di browser dan ponsel.
- [ ] **AC-3.2** Pengguna dapat memilih rasio aspek output 16:9, 9:16, atau 1:1 dan mode framing `pad`, `smart`, atau `blur` (opsional di API, default `pad`; default form UI `smart`). Hasil klip video memiliki rasio aspek sesuai pilihan (diverifikasi dengan ffprobe dan toleransi pembulatan dimensi piksel). Pada mode `pad`, frame sumber diskalakan agar muat lalu di-pad (letterbox) ke kanvas output. Pada mode `blur`, seluruh frame sumber ditampilkan utuh di tengah kanvas tanpa zoom/crop konten, dan area kosong diisi versi blur dari video yang sama (tanpa bar hitam, tanpa deteksi wajah/scene). Pada mode `smart`, tiap shot dirender dengan aturan hybrid otomatis: crop statis/group bila semua wajah muat di jendela crop penuh, crop mengikuti subjek bila satu subjek bergerak, dan blur-fill (frame utuh di atas latar blur dari video yang sama) bila wajah berjauhan atau tidak ada wajah; tanpa zoom tambahan di luar crop-penuh; bila rasio sumber sama dengan target, deteksi dilewati. Kegagalan deteksi/analisis wajib jatuh ke `pad` atau blur-fill dan tidak boleh menggagalkan Job. Resolusi: `9:16` 1080×1920 (bawaan), `16:9` 1920×1080, `1:1` 1080×1080. Tidak tersedia kontrol crop, zoom, titik fokus, atau editor video manual di UI MVP.
- [ ] **AC-3.3** **[DIPERBARUI 30 Desember 2026]** Subtitle di-burn-in ke video memakai `subtitlePreset` pilihan Job (`none`, `bold`, `clean`, `classic`; default API/DB `none`, default form UI `bold`) dari word timestamp Whisper yang sama, tanpa transkripsi atau panggilan LLM kedua. `bold` menampilkan huruf kapital tebal putih dengan outline hitam tebal dan kata aktif berwarna lime `#A3E635` (1–3 kata per halaman); `clean` menampilkan huruf kalimat putih dengan outline tipis tanpa kotak dan tanpa sorotan kata (3–6 kata); `classic` menampilkan huruf kalimat putih di kotak gelap transparan tanpa sorotan kata (6–10 kata). Semua preset maksimal 2 baris, lebar ≤84% kanvas, bottom-center dengan margin bawah aman ±23% (9:16), 9% (16:9), 11% (1:1). `none` tidak mengubah output. Kegagalan render subtitle menggagalkan Job. Phase 1 hanya bahasa `id`/`en`; bahasa lain melewati subtitle dengan peringatan log dan Job tetap sukses. _(File, UI)_
- [ ] **AC-3.4** Volume klip dinormalisasi (loudnorm).
- [ ] **AC-3.5** Pengguna bisa memutar tiap klip di halaman web, mengunduh satuan (nama file mengikuti `clip-NN.mp4`, mis. `clip-01.mp4`), dan mengunduh semua dalam satu ZIP.
- [ ] **AC-3.6** ZIP tersedia setelah klip hasil render tersimpan; bila Job belum memiliki klip, endpoint ZIP mengembalikan 404.
- [ ] **AC-3.7** **[BARU: 28 Desember 2026]** ZIP `/api/jobs/{id}/download` selalu menyertakan `captions.txt` (UTF-8) selain file mp4. Isinya memuat header Clipze dan Job, semua klip urut `order` menaik dengan judul, skor, caption, dan hashtag (dipisah spasi), serta placeholder `(Caption belum tersedia untuk klip ini.)` untuk klip tanpa caption dan tanpa hashtag. `captions.txt` dibuat saat ZIP diminta dan tidak disimpan sebagai file tetap di folder Job.
- [ ] **AC-3.8** **[BARU: 29 Desember 2026, DIPERBARUI 30 Desember 2026]** Untuk Job dengan campaign, overlay dirender berurutan di atas video ter-framing: base → subtitle ter-burn-in (bila `subtitlePreset` bukan `none`) → title card (bila `clipTemplate=title_card`, opsional dibatasi `hookMaxPercent`) → logo (pojok atas kiri/kanan, dipilih otomatis menghindari wajah dengan sampling YuNet; default kanan atas; gagal deteksi → kanan atas) → poster (bila ada; full-frame di 4 detik terakhir, letterbox hitam bila rasio berbeda) → CTA (bila ada; bottom-center, offset ±16% tinggi kanvas, maks. 3 baris; 4 detik terakhir untuk `ctaTiming=end` atau sepanjang klip untuk `full`). Overlay tidak menambah durasi atau mengubah audio; codec H.264/AAC, `yuv420p`, dan dimensi tetap. `hookMaxPercent` (10–100) hanya membatasi banner `title_card` ke persentase awal durasi klip (minimal 1 detik); tanpa nilai banner tetap sepanjang klip; bila `clipTemplate=none` nilai diabaikan. Thumbnail diambil di tengah klip setelah overlay.
- [ ] **AC-3.9** **[BARU: 29 Desember 2026]** Aset campaign yang hilang atau rusak saat render (salinan logo/poster di direktori Job tidak ada/tidak bisa dibaca) menggagalkan Job berstatus `error` dengan pesan yang jelas dan tidak membuat Worker crash; kegagalan deteksi wajah untuk penempatan logo tidak pernah menggagalkan Job. Job tanpa campaign tidak terpengaruh.
- [ ] **AC-3.10** **[BARU: 30 Desember 2026]** Saat poster aktif (4 detik terakhir; atau sepanjang klip bila durasi klip ≤4 detik), subtitle tidak ditampilkan. Saat CTA aktif (4 detik terakhir untuk `ctaTiming=end` atau sepanjang klip untuk `full`), pita subtitle bergeser ke atas kotak CTA yang benar-benar dirender sehingga tidak menimpa CTA. File ASS sementara `.sub-NN.ass` dihapus setelah render, termasuk saat render gagal. _(File)_

**F4. Pengalaman dan keandalan**

- [ ] **AC-4.1** UI menampilkan persentase progres 0–100 yang naik monoton. Stepper lima tahap, label tahap, dan centang tahap tidak diwajibkan. Tahap pipeline tetap boleh dicatat internal/API.
- [ ] **AC-4.2** Setiap kegagalan pipeline menampilkan pesan error di UI plus tombol “Coba lagi”. Tidak ada layar yang menggantung tanpa penjelasan.
- [ ] **AC-4.3** Beberapa job yang dikirim bersamaan diproses satu per satu tanpa saling merusak.
- [ ] **AC-4.4** Memuat ulang halaman saat job berjalan tetap menampilkan job yang sama (lewat hash di URL).
- **AC-4.5 [DIHAPUS DARI SCOPE UI MVP]** Tidak ada chip status ffmpeg, Whisper, mesin analisis, atau versi build pada halaman. Tidak ada API status sistem publik; diagnostik dilakukan lewat log backend/Worker dan `GET /health` milik Worker.
- [ ] **AC-4.6** Tidak ada pembersihan otomatis atau TTL. Video sumber dihapus setelah render berhasil; pada Job gagal file sumber dipertahankan. Transcript, klip, dan thumbnail dipertahankan sampai dihapus manual melalui `DELETE /api/jobs/{id}`.
- [ ] **AC-4.7** ID job tidak bisa dipakai untuk membaca file di luar folder job (tidak ada path traversal).
- [ ] **AC-4.8** **[BARU: 28 Desember 2026]** Project Detail menampilkan caption posting dan hashtag secara read-only di kartu tiap klip yang memilikinya, dengan tombol “Salin caption” (umpan balik “Tersalin”) dan tombol “Salin semua caption” di header (nonaktif bila tidak ada klip yang memiliki caption/hashtag). Tidak ada textarea, input, `contentEditable`, atau kontrol edit caption; Job lama tanpa caption/hashtags tidak menampilkan blok caption. Bila clipboard gagal, UI menampilkan pesan singkat tanpa crash.
- [ ] **AC-4.9** **[BARU: 29 Desember 2026]** Halaman Campaigns (`/campaigns`, item sidebar “Campaigns”) menampilkan daftar campaign dengan ringkasan (nama, brief singkat, rentang durasi ketat, hashtag wajib, label fitur aktif, preview logo/poster) serta aksi buat, edit, dan hapus dengan dialog konfirmasi. Form `/campaigns/new` dan `/campaigns/:id/edit` memvalidasi seluruh field dengan pesan berbahasa Indonesia (nama 1–80, brief 1–4000, durasi 5–180 dan `min < max`, hashtag maks. 10 tervalidasi, template caption wajib ≤1000 saat mode template, CTA ≤160 tanpa emoji, `hookMaxPercent` 10–100, checklist maks. 10 item × 200 karakter, logo PNG/JPG/WebP ≤5 MB, poster ≤10 MB); edit mengirim hanya field/aset yang berubah; tanpa perubahan tidak mengirim request. Tidak ada kontrol posisi/warna/font overlay atau editor video.
- [ ] **AC-4.10** **[BARU: 29 Desember 2026]** Form Pre-processing memiliki pilihan Campaign opsional (default tanpa campaign). Tanpa campaign, form dan perilaku sama seperti v1.3.0. Saat campaign dipilih, pilihan preset durasi disembunyikan dan diganti ringkasan rentang durasi campaign beserta fitur/hashtag wajib; `POST /api/jobs` mengirim `campaignId` (upload maupun URL) dan tidak mengirim `durationSeconds`; `campaignId` basi yang tidak ada di daftar campaign dibersihkan otomatis; kegagalan memuat daftar campaign tidak memblokir pembuatan Job non-campaign. Bila `title_card` dipilih dan campaign punya `hookMaxPercent`, batas hook dijelaskan.
- [ ] **AC-4.11** **[BARU: 29 Desember 2026]** Project Detail menampilkan kartu ringkasan campaign setelah judul Job bila `job.campaign` tidak null: badge “Campaign” + nama, keterangan bila campaign asal sudah dihapus (`campaign.id === null`), rentang durasi ketat, hashtag wajib, label fitur aktif, dan checklist posting read-only (tanpa input/textarea/`contentEditable`) dengan tombol “Salin checklist” yang menyalin item sebagai baris `- item` (umpan balik “Tersalin”, fallback pesan gagal). Job lama/non-campaign tidak menampilkan kartu campaign.
- [ ] **AC-4.12** **[BARU: 29 Desember 2026]** Kartu proyek di My Projects dan recent projects di Home menampilkan chip “Campaign: {name}” bila Job berasal dari campaign; Job tanpa campaign tidak menampilkan chip.

#### Must Have (P0) - MVP

#### Epic 1. Memasukkan video

1. **US-01. Mengunggah file video**
   - **Description:** Kreator mengunggah file video dengan klik atau drag and drop.
   - **User Story:** Sebagai kreator, saya ingin mengunggah file video dengan klik atau drag and drop, agar saya bisa memproses rekaman yang ada di komputer saya.
   - **AC fitur:** 1.1, 1.2, 1.3
   - **Acceptance Criteria:**
     - [ ] **US-01.1** Given file mp4 berukuran di bawah MAX_UPLOAD_MB, When POST /api/jobs dikirim sebagai multipart dengan field file, Then respons 201 berisi envelope `{ success, data, meta }` dengan `data.id` 12 karakter heksadesimal dan folder `data/jobs/<id>/` berisi `source.mp4`. _(API, File)_
     - [ ] **US-01.2** Given file berekstensi di luar daftar (mis. .exe), When dikirim, Then respons 415 yang menyebut format tidak didukung, dan tidak ada folder job tersisa. _(API, File)_
     - [ ] **US-01.3** Given file lebih besar dari MAX_UPLOAD_MB, When dikirim, Then respons 413 dan folder job dihapus. _(API, File)_
     - [ ] **US-01.4** Given file dipilih lewat drag and drop atau klik, When file terpilih, Then nama file dan ukurannya (MB) tampil di area upload. _(UI)_
2. **US-02. Menempelkan link video**
   - **Description:** Kreator menempelkan link video (mis. YouTube).
   - **User Story:** Sebagai kreator, saya ingin menempelkan link video (mis. YouTube), agar saya tidak perlu mengunduh videonya dulu secara manual.
   - **AC fitur:** 1.4, 1.5
   - **Acceptance Criteria:**
     - [ ] **US-02.1** Given link http/https publik yang valid, When dikirim di field `sourceUrl`, Then respons 201 berisi envelope dengan `data.id`, progres naik selama pengunduhan, dan file `source.*` muncul di folder job. _(API, File)\*
     - [ ] **US-02.2** Given link berawalan selain http/https (mis. ftp://x), When dikirim, Then respons 400. _(API)_
     - [ ] **US-02.3** Given request tanpa file dan tanpa `sourceUrl`, When dikirim, Then respons 400 dengan pesan agar mengirim link atau file. _(API)_
     - [ ] **US-02.4** Given link yang tidak bisa diunduh (privat atau 404), When job berjalan, Then status job menjadi error dengan pesan, dan server tetap melayani request lain. _(API)_
3. **US-03. Pesan error input yang jelas**
   - **Description:** Kreator mendapat pesan jelas saat input bermasalah.
   - **User Story:** Sebagai kreator, saya ingin mendapat pesan yang jelas saat input bermasalah (format salah, file terlalu besar, video terlalu panjang, file rusak), agar saya tahu apa yang harus diperbaiki.
   - **AC fitur:** 1.2, 1.3, 1.6, 1.7
   - **Acceptance Criteria:**
     - [ ] **US-03.1** Given video lebih panjang dari MAX_VIDEO_MINUTES, When job berjalan, Then status error dengan pesan yang menyebut batas menit. _(API)_
     - [ ] **US-03.2** Given file berekstensi .mp4 tetapi isinya rusak, When job berjalan, Then status error dengan pesan bahwa file bukan video/audio yang valid, dalam 10 detik. _(API)_
     - [ ] **US-03.3** Given video tanpa ucapan, When transkripsi selesai, Then status error dengan pesan bahwa tidak ada ucapan terdeteksi. _(API)_
     - [ ] **US-03.4** Given salah satu error di atas, When halaman menampilkannya, Then pesan berbahasa Indonesia tanpa stack trace. _(UI)_

#### Epic 2. Mengatur hasil yang diinginkan

1. **US-04. ~~Jumlah klip dan~~ Rentang durasi**
   - **Description:** Kreator memilih rentang durasi klip hasil melalui satu select/dropdown berisi preset; bukan input angka bebas atau pemilihan segmen video sumber.
   - **User Story:** Sebagai kreator, saya ingin memilih preset rentang durasi klip hasil agar sesuai kebutuhan distribusi saya. Jumlah klip ditentukan sistem.
   - **AC fitur:** ~~2.2~~, 2.4
   - **Acceptance Criteria:**
     - [ ] **US-04.1** Given `durationSeconds=30` (preset 30–60 detik), When job selesai, Then durasi tiap klip (end dikurangi start) berada di antara 21 detik (0,7 × 30) dan 78 detik (1,3 × 60). Preset yang didukung: `15` → 15–30 detik, `30` → 30–60 detik, `60` → 60–90 detik; bila tidak diisi berlaku 30–60 detik. _(API)_
     - [ ] **~~US-04.2** Given clips=99, When job selesai, Then klip yang dihasilkan paling banyak 10.~~ _(API)_ **[DI LUAR SCOPE MVP: tanpa input jumlah klip dari pengguna; jumlah klip mengikuti ambang skor, dengan batas pengaman teknis 100 klip per Job.]**
     - [ ] **US-04.3** Given `durationSeconds` bernilai selain 15, 30, atau 60, When dikirim, Then respons 400 dengan pesan validasi yang jelas. _(API)_
2. **US-05. Pilihan rasio aspek output dan framing**
   - **Description:** Kreator memilih satu dari tiga rasio output pada radio card dengan skeleton preview: 16:9 (landscape), 9:16 (portrait), atau 1:1 (square), serta mode framing otomatis (`Smart reframe` default, `Latar blur`, atau `Latar hitam`), sebagaimana UI Figma saat ini.
   - **User Story:** Sebagai kreator, saya ingin memilih rasio aspek klip hasil tanpa mengoperasikan editor atau pengaturan teknis blur/crop/fill, agar format video sesuai kebutuhan distribusi saya.
   - **AC fitur:** 3.2
   - **Acceptance Criteria:**
     - [ ] **US-05.1** Given pilihan output 16:9, When klip dirender, Then rasio dimensi video hasil sesuai 16:9 (dengan toleransi pembulatan piksel). _(UI, File)_
     - [ ] **US-05.2** Given pilihan output 9:16, When klip dirender, Then rasio dimensi video hasil sesuai 9:16 (dengan toleransi pembulatan piksel). _(UI, File)_
     - [ ] **US-05.3** Given pilihan output 1:1, When klip dirender, Then rasio dimensi video hasil sesuai 1:1. _(UI, File)_
     - [ ] **US-05.4** Given nilai rasio selain 16:9, 9:16, atau 1:1, When dikirim, Then respons 400 dan pesan validasi jelas. _(API)_
     - [ ] **US-05.5** Given `framingMode` dikirim di `POST /api/jobs` (JSON atau multipart), When nilainya `pad`, `smart`, atau `blur`, Then Job disimpan dan dirender dengan mode tersebut; bila tidak diisi, API/DB memakai `pad`. Nilai selain `pad`, `smart`, atau `blur` ditolak dengan respons 400 dan pesan validasi yang jelas. Respons Job (list dan detail) memuat field `framingMode`. _(API)_
     - [ ] **US-05.6** Given pengguna berada di form Pre-processing, When form ditampilkan, Then tersedia pilihan framing `Smart reframe (otomatis)` (default), `Latar blur`, dan `Latar hitam`, dan request `POST /api/jobs` mengirim `framingMode` sesuai pilihan. Tidak ada kontrol manual crop, zoom, atau titik fokus. _(UI)_
     - [ ] **US-05.7** Given Job dengan `framingMode=smart` dan video sumber yang rasionya berbeda dari output, When klip dirender, Then tiap shot mengikuti aturan hybrid: satu subjek bergerak diikuti jendela crop tanpa zoom tambahan; semua wajah dalam shot dipertahankan dalam crop statis/group; wajah berjauhan atau tidak ada wajah memakai blur-fill (frame utuh di atas latar blur); resolusi, codec H.264/AAC, dan audio loudnorm tidak berubah. Kegagalan deteksi wajah/analisis tidak boleh membuat Job gagal. Sebanyak 10 video uji diverifikasi manusia. _(File, UI)_
     - [ ] **US-05.8** Given Job dengan `framingMode=blur` dan video sumber yang rasionya berbeda dari output, When klip dirender, Then seluruh frame sumber ditampilkan utuh tanpa zoom/crop konten di atas latar versi blur dari video yang sama (tanpa bar hitam), tanpa deteksi wajah/scene, dan resolusi, codec H.264/AAC, serta audio loudnorm tidak berubah. _(File)_
   - **Catatan implementasi:** Pemotongan durasi saja tidak dapat mengubah rasio sumber. Mode `pad` (default API/DB, perilaku lama) menskalakan frame agar muat lalu di-pad (letterbox) ke kanvas output. Mode `blur` (ditambahkan 1 Januari 2027) memakai blur-fill untuk seluruh klip: frame sumber utuh tanpa zoom di atas latar blur dari video yang sama, tanpa deteksi wajah/scene. Mode `smart` (default form UI) memakai smart reframe hybrid per shot: scene detection, deteksi wajah YuNet lewat OpenCV (model ONNX dibundel di Worker dan dimuat malas; bila model/OpenCV tidak tersedia, deteksi kosong dan shot memakai blur-fill), crop penuh berasio target tanpa zoom tambahan untuk subjek/group yang muat, serta blur-fill bila wajah berjauhan atau tidak terdeteksi; sumber dengan rasio sama dengan target langsung memakai full-frame. Kegagalan deteksi/analisis jatuh ke `pad`/blur-fill dan tidak menggagalkan Job. Resolusi output: `9:16` 1080×1920 (bawaan), `16:9` 1920×1080, `1:1` 1080×1080. Diverifikasi dengan test unit serta test integrasi ffmpeg termasuk model YuNet asli pada video sintetis.

#### Bahasa ucapan untuk transkripsi — P0

- **User Story:** Sebagai kreator, saya ingin memilih bahasa ucapan atau memakai deteksi otomatis agar Whisper membuat transkrip yang dipakai analisis momen dan subtitle opsional. Fitur ini tetap masuk MVP.
- [ ] **US-06.3** Select bahasa menyediakan Deteksi otomatis (default, API: auto), Bahasa Indonesia (id), dan English (en). Jika pengguna tidak mengubah pilihan, request memakai auto. Backend menerapkan deteksi bahasa otomatis untuk auto dan bahasa eksplisit untuk id/en. Nilai selain auto, id, atau en ditolak dengan HTTP 400 dan pesan validasi yang jelas. _(UI, API)_
- [ ] **US-06.4** Pemilihan bahasa mengatur transkripsi untuk analisis dan bahasa subtitle; tidak menambahkan terjemahan atau editor ke video hasil. Subtitle Phase 1 memakai bahasa transkrip yang terdeteksi dan hanya didukung untuk `id`/`en` (US-28.4). _(UI, File)_

#### Epic 3. Analisis AI

1. **US-07. AI menemukan momen berpotensi viral**
   - **Description:** AI menemukan momen berpotensi viral dari video panjang (analisis hanya lewat Cloudflare Workers AI).
   - **User Story:** Sebagai kreator, saya ingin AI menemukan momen yang berpotensi viral dari video panjang saya, agar saya tidak perlu menonton ulang berjam-jam rekaman.
   - **AC fitur:** ~~2.2~~, 2.3, 2.5, 2.9
   - **Acceptance Criteria:**
     - [ ] **US-07.1** Given transkrip dari video minimal 5 menit, When analisis selesai, Then minimal 1 klip dikembalikan (bila ada momen yang lolos ambang kualitas, AC-2.9) dan tiap klip punya title, reason, score (1 sampai 10), startSeconds, endSeconds, serta durasi yang diturunkan dari selisih keduanya. _(API)_ _(Catatan scope MVP: bila tidak ada klip yang melewati ambang kualitas, berlaku US-11.2.)_
     - [ ] **US-07.2** Given beberapa klip dihasilkan, When dibandingkan berpasangan, Then tidak ada dua klip yang tumpang tindih. _(API)_
     - [ ] **US-07.3** Given beberapa klip dihasilkan, When daftar dibaca, Then klip terurut ~~menurut waktu mulai~~ menurut skor menurun (skor tertinggi di atas). _(API)_ **[DIUBAH: keputusan scope MVP. Semula: terurut menurut waktu mulai. Rentang waktu tetap tampil di kartu klip.]**
2. **US-08. Klip rapi di batas kalimat**
   - **Description:** Klip dimulai dan berakhir di batas kalimat.
   - **User Story:** Sebagai kreator, saya ingin klip dimulai dan berakhir di batas kalimat, agar hasilnya tidak terpotong di tengah ucapan dan siap diposting.
   - **AC fitur:** 2.4, 2.6
   - **Acceptance Criteria:**
     - [ ] **US-08.1** Given hasil job selesai, When start dan end tiap klip dicocokkan dengan `transcript.json` di folder job, Then keduanya diselaraskan ke timestamp awal/akhir kata terdekat (toleransi 0,75 detik); bila tidak ada kata dalam toleransi, dipakai batas segmen Whisper. _(File)_
     - [ ] **US-08.2** Given set uji 10 video, When klip ditonton, Then minimal 90% klip dimulai dan berakhir di batas kalimat menurut penilai manusia. _(UI)_

#### Epic 4. Memantau proses dan mengambil hasil

1. **US-12. Progres terlihat**
   - **Description:** Kreator melihat persentase progres.
   - **User Story:** Sebagai kreator, saya ingin melihat persentase progres agar saya tahu proses sedang berjalan. Estimasi waktu selesai tidak diwajibkan.
   - **AC fitur:** 4.1
   - **Acceptance Criteria:**
     - [ ] **US-12.1** Given job berjalan, When GET /api/jobs/{id} dipanggil berulang, Then progress berada pada 0–100 dan tidak pernah turun. Field stage boleh dipertahankan untuk pipeline internal/API dan tidak perlu ditampilkan di UI. _(API)_
     - [ ] **US-12.2** Given job berjalan, When halaman dibuka, Then persentase progres tampil dan diperbarui. Tidak ada kewajiban menampilkan lima langkah, label tahap, centang tahap, atau ETA. _(UI)_
     - [ ] **US-12.3** Given job selesai, When status dibaca, Then progress bernilai 100 dan status bernilai done. _(API)_
2. **US-13. Error dan tombol Coba lagi**
   - **Description:** Kreator melihat pesan error yang bisa dipahami beserta tombol “Coba lagi”.
   - **User Story:** Sebagai kreator, saya ingin melihat pesan error yang bisa dipahami beserta tombol “Coba lagi”, agar saya tidak terjebak di layar yang menggantung.
   - **AC fitur:** 4.2
   - **Acceptance Criteria:**
     - [ ] **US-13.1** Given status job error, When halaman memuat status itu, Then pesan error tampil dan tombol “Coba lagi” mengembalikan form ke kondisi awal. _(UI)_
     - [ ] **US-13.2** Given pengecualian tak terduga di dalam pipeline, When terjadi, Then status job menjadi error, bukan tertahan di running. _(API)_
3. **US-15. Pratinjau klip di halaman**
   - **Description:** Kreator memutar pratinjau tiap klip langsung di halaman.
   - **User Story:** Sebagai kreator, saya ingin memutar pratinjau tiap klip langsung di halaman, agar saya bisa memilih klip sebelum mengunduh.
   - **AC fitur:** 3.1, 3.5
   - **Acceptance Criteria:**
     - [ ] **US-15.1** Given job selesai, When kartu klip tampil, Then tiap klip punya pemutar video yang bisa diputar. _(UI)_
     - [ ] **US-15.2** Given GET /api/jobs/{id}/clips/{clipId}/stream, When dipanggil, Then respons 200 dengan Content-Type video/mp4 dan dukungan `Range` (206 Partial Content bila diminta). _(API)_
4. **US-16. Unduh satu klip**
   - **Description:** Kreator mengunduh satu klip dengan nama file yang konsisten dan mudah dikenali.
   - **User Story:** Sebagai kreator, saya ingin mengunduh satu klip dengan nama file yang konsisten, agar mudah dikenali di folder saya.
   - **AC fitur:** 3.5
   - **Acceptance Criteria:**
     - [ ] **US-16.1** Given GET /api/jobs/{id}/clips/{clipId}/download, When dipanggil, Then respons 200 dengan Content-Disposition attachment dan nama file mengikuti `clip-NN.mp4` (mis. `clip-01.mp4`). _(API)_
     - [ ] **US-16.2** Given `clipId` yang tidak ada atau bukan milik Job tersebut, When dipanggil, Then respons 404. _(API)_

#### Epic 5. Merawat aplikasi (peran: pemilik)

1. **US-23. Keamanan akses file**
   - **Description:** Pemilik memastikan ID job tidak bisa dipakai membuka file di luar folder job.
   - **User Story:** Sebagai pemilik, saya ingin memastikan ID job tidak bisa dipakai membuka file di luar folder job, agar data di komputer saya tetap aman.
   - **AC fitur:** 4.7
   - **Acceptance Criteria:**
     - [ ] **US-23.1** Given job_id yang tidak cocok dengan pola 12 karakter heksadesimal (mis. ../etc), When endpoint job dipanggil, Then respons 404 dan tidak ada file di luar folder job yang terbaca. _(API)_
     - [ ] **US-23.2** Given nomor klip milik job lain atau tidak ada, When endpoint klip dipanggil, Then respons 404. _(API)_
     - [ ] **US-23.3** Given upload dengan nama file berisi path (mis. ../../x.mp4), When disimpan, Then file hanya ditulis sebagai source.mp4 di dalam folder job. _(File)_
2. **US-24. Menghapus proyek secara manual** **[BARU: revisi 18 Desember 2026]**
   - **Description:** Pemilik dapat menghapus satu Job beserta Klip dan file-nya secara permanen untuk mengelola penggunaan disk, tanpa penghapusan otomatis.
   - **User Story:** Sebagai pemilik, saya ingin menghapus proyek yang tidak diperlukan beserta file-nya, agar ruang disk tetap terkendali.
   - **AC fitur:** 4.6
   - **Acceptance Criteria:**
     - [ ] **US-24.1** Given Job berstatus `done`, `error`, atau `queued`, When `DELETE /api/jobs/{id}` dipanggil, Then respons 200 `{ success: true, data: { id }, meta: null }`, baris Job dan seluruh Clip-nya hilang dari PostgreSQL, dan direktori `data/jobs/<id>` tidak ada lagi. Job `queued` juga dikeluarkan dari antrean in-memory. _(API, File)_
     - [ ] **US-24.2** Given Job berstatus `running`, When `DELETE /api/jobs/{id}` dipanggil, Then respons 409 `JOB_NOT_DELETABLE` dan tidak ada metadata, Clip, maupun file yang dihapus. Bila penghapusan direktori gagal, respons 500 `JOB_DELETE_FAILED` dan metadata dipertahankan agar dapat dicoba lagi. _(API, File)_
     - [ ] **US-24.3** Given My Projects atau Project Detail, When pengguna menekan aksi hapus dan mengonfirmasi dialog yang menyatakan penghapusan permanen (video sumber, klip, dan thumbnail), Then Job hilang dari daftar, tampilan detail yang sudah dihapus menampilkan pesan tidak ditemukan, dan Job `running` tidak dapat dihapus (tombol nonaktif dengan tooltip). _(UI)_
     - [ ] **US-24.4** Given Job sudah dihapus, When `GET /api/jobs/{id}` atau endpoint klip Job tersebut dipanggil, Then respons 404. _(API)_
3. **US-25. Title card putih + hook title AI** **[BARU: 27 Desember 2026]**
   - **Description:** Kreator dapat memilih template `title_card` saat membuat Job agar tiap klip menampilkan banner putih full width berisi hook singkat hasil AI di bagian atas video.
   - **User Story:** Sebagai kreator, saya ingin klip memiliki hook title menarik di banner atas video, agar klip lebih siap diposting tanpa saya mengedit teks manual.
   - **AC fitur:** 2.3, 3.2
   - **Acceptance Criteria:**
     - [ ] **US-25.1** Given `POST /api/jobs` tanpa `clipTemplate` atau `none`, When job selesai, Then klip dirender tanpa overlay teks dan respons Job memuat `clipTemplate: "none"`. _(API, File)_
     - [ ] **US-25.2** Given `clipTemplate=title_card`, When job selesai, Then tiap klip mp4 memuat banner putih penuh selebar kanvas di bagian atas (offset aman ±12% tinggi kanvas), teks hitam rata tengah, padding medium, font bawaan, maksimal 3 baris, statis sepanjang klip; H.264/AAC, `yuv420p`, dimensi, dan durasi tetap valid; thumbnail ikut memuat banner. _(File)_
     - [ ] **US-25.3** Given `clipTemplate=title_card`, When analisis AI berjalan, Then prompt & JSON schema meminta `hook_title` per klip (Bahasa Indonesia, maks. 64 karakter, jujur sesuai isi klip, tanpa emoji/hashtag/tanda kutip); `title` kartu tetap seperti sebelumnya; `hook_title` tidak disimpan di DB/dikembalikan API; bila `hook_title` kosong/invalid banner memakai `title` lalu `Klip N`; kegagalan analisis lain mengikuti AC-2.8. _(API, File)_
     - [ ] **US-25.4** Given `clipTemplate` selain `none`/`title_card`, When `POST /api/jobs` dikirim, Then respons 400 dengan pesan "clipTemplate harus salah satu dari none atau title_card."; detail & list Job memuat field `clipTemplate`. _(API)_
     - [ ] **US-25.5** Given form Pre-processing, When ditampilkan, Then tersedia pilihan "Tanpa template" (default) dan "Title card putih" beserta preview; request mengirim `clipTemplate` sesuai pilihan; tidak ada kontrol posisi/editor, halaman baru, atau ubah template setelah klip selesai. _(UI)_
4. **US-26. Caption posting otomatis per klip** **[BARU: 28 Desember 2026]**
   - **Description:** Setiap klip Job baru mendapat caption posting dan hashtag berbahasa Indonesia yang dihasilkan AI pada analisis yang sama, disimpan bersama klip, ditampilkan read-only di Project Detail dengan aksi salin, dan disertakan sebagai `captions.txt` di ZIP. Caption ini adalah teks caption/deskripsi untuk posting ke media sosial, bukan subtitle di dalam video.
   - **User Story:** Sebagai kreator, saya ingin setiap klip memiliki caption dan hashtag siap posting yang bisa saya salin, agar saya tidak perlu menulis caption dari nol saat memposting klip.
   - **AC fitur:** 2.10, 3.7, 4.8
   - **Acceptance Criteria:**
     - [ ] **US-26.1** Given Job baru selesai dengan `clipTemplate` apa pun (`none` atau `title_card`), When `GET /api/jobs/{id}`, `GET /api/jobs/{id}/clips`, dan `GET /api/jobs/{id}/clips/{clipId}` dipanggil, Then tiap klip memuat `caption` (`string | null`) dan `hashtags` (`string[]`, 0–10 item). Caption berbahasa Indonesia, jujur sesuai isi klip, tanpa emoji; hashtag huruf kecil dan diawali `#`. _(API)_
     - [ ] **US-26.2** Given Job baru dibuat, When analisis AI berjalan, Then caption dan hashtag diminta pada panggilan LLM analisis yang sama per chunk (bukan panggilan kedua) dan tidak ada field, opsi, atau toggle baru di form Pre-processing maupun `POST /api/jobs`. _(API, UI)_
     - [ ] **US-26.3** Given Job berasal dari input URL dengan `sourceUrl`, When caption tersimpan, Then `caption` diakhiri `\n\nSumber: <sourceUrl>`; untuk Job input upload tidak ada baris `Sumber:` otomatis. _(API)_
     - [ ] **US-26.4** Given caption dan/atau hashtag dari model kosong atau invalid, When klip valid, Then klip tetap dihasilkan dengan `caption: null` dan/atau `hashtags: []`; Job tidak gagal karena caption/hashtag. _(API)_
     - [ ] **US-26.5** Given Job lama sebelum fitur ini, When detail klip dibaca, Then `caption: null` dan `hashtags: []`; kartu klip tidak menampilkan blok caption dan tidak ada backfill. _(API, UI)_
     - [ ] **US-26.6** Given klip memiliki caption dan/atau hashtag, When kartu klip di Project Detail tampil, Then blok “Caption posting” ditampilkan read-only dengan tombol “Salin caption” (umpan balik “Tersalin” setelah klik) dan header memiliki tombol “Salin semua caption” (nonaktif bila tidak ada klip yang memiliki caption/hashtag); tidak ada kontrol edit teks caption. _(UI)_
     - [ ] **US-26.7** Given Job selesai dan memiliki klip, When `GET /api/jobs/{id}/download` dipanggil, Then ZIP berisi semua file mp4 dan `captions.txt` berisi caption serta hashtag semua klip urut `order`, dengan placeholder `(Caption belum tersedia untuk klip ini.)` untuk klip tanpa caption dan hashtag. _(API, File)_
5. **US-27. Campaign Kit reusable** **[BARU: 29 Desember 2026]**
   - **Description:** Kreator dapat menyimpan brief dan aturan clipping sebuah campaign sekali (nama, brief, rentang durasi ketat, hashtag wajib, logo, poster, CTA, mode/template caption, batas hook, checklist posting), lalu memilihnya saat membuat Job agar setiap klip otomatis mengikuti aturan tersebut tanpa hardcode per campaign. Job menyimpan snapshot dan salinan aset sehingga perubahan/penghapusan campaign tidak mengubah Job lama.
   - **User Story:** Sebagai kreator yang mengelola beberapa campaign klien/brand, saya ingin menyimpan aturan tiap campaign dan menerapkannya otomatis ke setiap video, agar klip siap posting mengikuti brief campaign tanpa mengedit video manual dan tanpa mengatur ulang opsi tiap kali.
   - **AC fitur:** 2.4, 2.11, 2.12, 2.13, 3.8, 3.9, 4.9, 4.10, 4.11, 4.12
   - **Acceptance Criteria:**
     - [ ] **US-27.1** Given pengguna di halaman Campaigns, When membuat/mengubah/menghapus campaign lewat API `/api/campaigns` dan UI, Then nama (1–80), brief (1–4000), `minDurationSeconds`/`maxDurationSeconds` (5–180, `min < max`), `requiredHashtags` (0–10 setelah dedupe), logo opsional (PNG/JPG/WebP ≤5 MB), poster opsional (≤10 MB), `ctaText` opsional (≤160, disimpan tanpa emoji/simbol), `ctaTiming` (`end` default/`full`), `captionMode` (`ai` default/`template`), `captionTemplate` (≤1000, wajib saat mode template, placeholder `{hook}` diizinkan, baris baru/emoji dipertahankan), `hookMaxPercent` opsional (10–100), dan `postingChecklist` (≤10 item × 200 karakter) divalidasi dengan pesan Indonesia. Daftar campaign memuat `logoUrl`/`posterUrl`; aset disajikan lewat `/api/campaigns/{id}/logo` dan `/api/campaigns/{id}/poster`. _(API, UI)_
     - [ ] **US-27.2** Given form Pre-processing, When pengguna memilih campaign (opsional) dan mengirim Job (file atau URL), Then `campaignId` dikirim, preset `durationSeconds` tidak dikirim dan tersimpan `null`, dan Job memakai aturan campaign; tanpa campaign, `POST /api/jobs` berperilaku sama seperti v1.3.0 (preset durasi + toleransi ±30%). `campaignId` tidak dikenal ditolak 400/404 dengan pesan jelas; `campaignId` yang bukan 12 hex ditolak 400. _(UI, API)_
     - [ ] **US-27.3** Given Job dibuat dengan campaign, When Job tersimpan, Then Job menyimpan `campaignId` (FK `ON DELETE SET NULL`) dan `campaignSnapshot` (JSONB) serta menyalin logo/poster ke `data/jobs/<id>/campaign-logo.*`/`campaign-poster.*`; mengubah atau menghapus campaign tidak mengubah Job lama, dan menghapus Job tidak menghapus campaign. Bila penyalinan aset gagal (aset hilang/rusak atau campaign dihapus di tengah proses), Job gagal dengan `CAMPAIGN_ASSET_UNAVAILABLE` dan direktori Job dibersihkan. Job tanpa campaign memiliki `campaignId: null` dan `campaignSnapshot: null`. _(API, File)_
     - [ ] **US-27.4** Given Job dengan campaign, When analisis AI berjalan, Then brief campaign dikirim ke Worker dan dimasukkan ke prompt panggilan LLM analisis per chunk yang sama sebagai konteks editorial dalam blok berpenjaga (tidak mengubah format/skema/bahasa/skor; tanpa panggilan AI kedua). `captionMode=template` dengan `{hook}` juga meminta `hook_title` pada panggilan yang sama walaupun `clipTemplate=none`. _(API)_
     - [ ] **US-27.5** Given Job dengan campaign, When kandidat klip dianalisis, Then hanya klip dengan `minDurationSeconds <= durasi <= maxDurationSeconds` (tanpa toleransi) yang diterima; preset durasi diabaikan; bila tidak ada kandidat valid Job `error` dengan pesan yang ada. _(API)_
     - [ ] **US-27.6** Given Job dengan campaign yang memiliki `requiredHashtags`, When klip disimpan, Then hashtag wajib selalu berada di depan `Clip.hashtags`, digabung dengan hashtag AI tanpa duplikat (case-insensitive), total ≤10, dan tampil di kartu klip, `captions.txt`, serta ZIP. _(API)_
     - [ ] **US-27.7** Given Job dengan campaign yang memiliki logo, When klip dirender, Then logo tampil di pojok atas semua klip; kiri/kanan dipilih otomatis menghindari wajah (YuNet, sampling beberapa frame; default kanan atas; kegagalan deteksi jatuh ke kanan atas tanpa menggagalkan Job). Aset logo/poster hilang/rusak saat render menggagalkan Job dengan pesan jelas. _(API, File)_
     - [ ] **US-27.8** Given Job dengan campaign yang memiliki poster dan/atau `ctaText`, When klip dirender, Then poster tampil full-frame di 4 detik terakhir (letterbox hitam bila rasio berbeda) dan CTA tampil bottom-center (offset ±16% tinggi kanvas, maks. 3 baris) pada 4 detik terakhir (`ctaTiming=end`) atau sepanjang klip (`full`); overlay berurutan base → subtitle ter-burn-in (bila ada) → title card → logo → poster → CTA dan tidak mengubah durasi/audio/format. Saat CTA aktif, subtitle bergeser ke atas kotak CTA; saat poster aktif, subtitle disembunyikan (AC-3.10). _(API, File)_
     - [ ] **US-27.9** Given Job campaign dengan `clipTemplate=title_card` dan `hookMaxPercent` terisi, When klip dirender, Then banner putih hanya tampil pada persentase awal durasi klip (minimal 1 detik) lalu hilang; tanpa `hookMaxPercent` banner tetap sepanjang klip; `hookMaxPercent` diabaikan untuk `clipTemplate=none`. _(API, File)_
     - [ ] **US-27.10** Given Job campaign dengan `captionMode=template`, When klip disimpan, Then caption memakai `captionTemplate` dengan setiap `{hook}` diganti hook AI (fallback `hook_title` → `title` → `Klip N`), baris baru dan emoji dipertahankan, Job URL tetap mendapat `\n\nSumber: <sourceUrl>`, dan panjang final ≤1000 karakter UTF-16 (dipotong dari bagian AI/template lebih dulu). Untuk `captionMode=ai`, caption dihasilkan AI dengan konteks brief dan `captionTemplate` diabaikan. _(API)_
     - [ ] **US-27.11** Given Job selesai dari campaign dengan `postingChecklist`, When Project Detail dibuka, Then kartu campaign menampilkan checklist sebagai daftar read-only dan tombol “Salin checklist” menyalin item sebagai baris `- item`; tidak ada input teks, checkbox yang dapat diedit, atau aksi otomasi posting/bio. _(UI)_
     - [ ] **US-27.12** Given Job lama sebelum fitur ini atau Job tanpa campaign, When dibaca lewat API dan UI, Then `campaignId`/`campaign` bernilai `null` (kecuali `campaignId` Job campaign yang sudah dihapus) dan seluruh perilaku (preset durasi dengan toleransi ±30%, caption AI, `title_card` penuh, ZIP `captions.txt`) sama seperti v1.3.0; Job campaign tetap menampilkan snapshot setelah campaign dihapus dan `captions.txt` mempertahankan caption template multi-baris. `subtitlePreset` default `none` untuk Job lama. _(API, UI, File)_
6. **US-28. Preset subtitle otomatis (Phase 1)** **[BARU: 30 Desember 2026]**
   - **Description:** Kreator dapat memilih satu preset subtitle saat membuat Job (`none`, `bold`, `clean`, atau `classic`) yang di-burn-in ke semua klip Job memakai word timestamp Whisper yang sudah ada. Bukan editor: tidak ada kontrol manual teks, timing, posisi, font, warna, atau re-render.
   - **User Story:** Sebagai kreator, saya ingin klip memiliki subtitle otomatis bergaya siap posting, agar klip lebih mudah ditonton tanpa saya mengedit teks atau timing secara manual.
   - **AC fitur:** 3.3, 3.10, 6.4
   - **Acceptance Criteria:**
     - [ ] **US-28.1** Given `POST /api/jobs`, When `subtitlePreset` dikirim, Then nilainya harus salah satu dari `none`, `bold`, `clean`, atau `classic` (selain itu 400 dengan pesan validasi Indonesia); nilai disimpan di Job dan dikembalikan di respons detail dan list. Tanpa field tersebut, API/DB menyimpan `none`; form Pre-processing default `bold`. Field ini dikirim ke Worker di `options.subtitlePreset` dan payload Worker tanpa field tersebut diperlakukan sebagai `none`. _(API)_
     - [ ] **US-28.2** Given Job dengan `subtitlePreset` selain `none` dan bahasa transkrip `id`/`en`, When klip dirender, Then subtitle ditulis ke file ASS sementara `.sub-NN.ass` dan di-burn-in oleh FFmpeg/libass pada proses encode yang sama (tanpa transkripsi atau panggilan LLM kedua), memakai font Plus Jakarta Sans yang dibundel; `bold` memakai huruf kapital tebal putih dengan outline hitam tebal dan sorotan kata aktif lime `#A3E635` (1–3 kata per halaman), `clean` memakai huruf kalimat putih dengan outline tipis tanpa kotak/sorotan kata (3–6 kata), `classic` memakai huruf kalimat putih di kotak gelap transparan tanpa sorotan kata (6–10 kata). Semua preset maksimal 2 baris, lebar ≤84% kanvas, bottom-center dengan margin bawah ±23% (9:16), 9% (16:9), 11% (1:1); file ASS sementara dihapus setelah render termasuk saat gagal; `none` tidak mengubah output klip. _(File)_
     - [ ] **US-28.3** Given Job dengan subtitle dan campaign yang memiliki poster dan/atau CTA, When klip dirender, Then urutan layer adalah base/framing → subtitle → title card → logo → poster → CTA; saat poster aktif (4 detik terakhir, atau sepanjang klip bila durasi ≤4 detik) subtitle tidak ditampilkan; saat CTA aktif (`end` = 4 detik terakhir, `full` = sepanjang klip) pita subtitle bergeser ke atas kotak CTA yang benar-benar dirender sehingga tidak menimpa CTA. _(File)_
     - [ ] **US-28.4** Given bahasa transkrip yang terdeteksi di luar `id`/`en`, When `subtitlePreset` bukan `none`, Then subtitle dilewati, Worker mencatat peringatan di log, dan Job tetap sukses tanpa subtitle. Dukungan bahasa/script lain di luar cakupan Phase 1. _(API, File)_
     - [ ] **US-28.5** Given form Pre-processing, When ditampilkan, Then bagian "Subtitle" muncul setelah "Clip template" berisi pilihan `none`, `bold`, `clean`, `classic` dengan preview dan deskripsi berbahasa Indonesia, default `bold`; request `POST /api/jobs` mengirim `subtitlePreset` untuk upload maupun URL. Tidak ada editor teks/timing/posisi/font/warna dan preset tidak dapat diubah setelah Job dibuat. _(UI)_
     - [ ] **US-28.6** Given subtitle sedang dibuat atau di-burn-in, When terjadi error, Then Job berstatus `error` dengan pesan yang jelas dan tidak diam-diam menghasilkan klip tanpa subtitle; file ASS sementara tetap dibersihkan. _(API, File)_
     - [ ] **US-28.7** Given Job lama sebelum fitur ini, When dibaca lewat API/UI, Then `subtitlePreset` bernilai `none` dan output lama tidak berubah; tidak ada backfill atau re-render Job lama. SRT sidecar, default/locking subtitle per campaign, dan preset tambahan ditunda ke Phase 2. _(API, UI)_
     - [ ] **US-28.8** Given video uji berbahasa Indonesia dan Inggris dengan tiap preset, When klip ditonton, Then teks sinkron dengan ucapan, kata aktif `bold` tidak terlambat/mendahului lebih dari ±0,3 detik, teks tidak keluar frame/terpotong, dan subtitle tidak bertabrakan dengan CTA/poster. _(File, UI)_

#### Should Have (P1) - Post-Launch

#### Epic 3. Analisis AI

1. **US-09. Skor, judul, dan alasan terlihat**
   - **Description:** Kreator melihat judul, skor, dan alasan tiap klip dipilih.
   - **User Story:** Sebagai kreator, saya ingin melihat judul, skor, dan alasan tiap klip dipilih, agar saya bisa menilai sendiri klip mana yang paling layak diposting.
   - **AC fitur:** 2.3
   - **Acceptance Criteria:**
     - [ ] **US-09.1** Given job selesai, When kartu klip tampil, Then terlihat judul, skor “x/10”, rentang waktu mm:ss sampai mm:ss, durasi dalam detik, dan alasan. Skor di atas 8 (>8) menggunakan lime; skor 8 atau kurang (≤8) tetap putih. Tidak ada kategori kuning. Warna ini hanya penekanan visual dan tidak mengubah ambang kualitas minimum skor 7. _(UI)_
     - [ ] **US-09.2** Given GET /api/jobs/{id} pada job selesai, When respons dibaca, Then tiap elemen `clips[]` memuat `id`, `order`, `title`, `reason`, `score`, `startSeconds`, `endSeconds`, `streamUrl`, dan `downloadUrl`; durasi diturunkan dari `endSeconds - startSeconds`. _(API)_

#### Epic 4. Memantau proses dan mengambil hasil

1. **US-14. Proses bertahan saat halaman dimuat ulang**
   - **Description:** Proses tetap terlihat setelah halaman dimuat ulang.
   - **User Story:** Sebagai kreator, saya ingin proses tetap terlihat setelah halaman dimuat ulang, agar saya tidak kehilangan pekerjaan yang sedang berjalan.
   - **AC fitur:** 4.4
   - **Acceptance Criteria:**
     - [ ] **US-14.1** Given job berjalan dengan # di URL, When halaman dimuat ulang, Then progres atau hasil job yang sama tampil lagi tanpa mengirim ulang video. _(UI)_
     - [ ] **US-14.2** [DIPERBARUI: metadata job disimpan di PostgreSQL] Given job sudah selesai dan file hasilnya masih ada di `data/jobs/<id>` (tidak ada penghapusan otomatis), When server di-restart lalu halaman memuat # job lama, Then metadata dan hasil job tetap dapat ditampilkan tanpa mengirim ulang video. Untuk job berstatus queued/running saat restart, job dibiarkan apa adanya dan tidak dilanjutkan otomatis. _(UI, API, Database)_
2. **US-17. Unduh semua klip dalam ZIP**
   - **Description:** Kreator mengunduh semua klip sekaligus dalam satu ZIP.
   - **User Story:** Sebagai kreator, saya ingin mengunduh semua klip sekaligus dalam satu ZIP, agar tidak perlu mengunduh satu per satu.
   - **AC fitur:** 3.5, 3.6
   - **Acceptance Criteria:**
     - [ ] **US-17.1** Given job selesai dan sudah memiliki klip, When GET /api/jobs/{id}/download dipanggil, Then respons 200 application/zip yang berisi file mp4 sebanyak klip yang dihasilkan. _(API)_
     - [ ] **US-17.2** Given job belum memiliki klip hasil render, When endpoint yang sama dipanggil, Then respons 404. _(API)_

#### Epic 5. Merawat aplikasi (peran: pemilik)

1. **US-19. Kesehatan sistem melalui endpoint health dan log (tanpa chip UI)**
   - **Description:** Pemilik memeriksa kesehatan teknis melalui endpoint health milik Worker dan log; chip status sistem dan API status publik tidak termasuk UI/API MVP.
   - **User Story:** Sebagai pemilik, saya ingin memeriksa kesehatan teknis melalui endpoint health dan log untuk diagnostik tanpa chip status di halaman.
   - **AC fitur:** 4.5
   - **Acceptance Criteria:**
     - [ ] **US-19.1** Given `GET /health` pada Python Worker, When dipanggil tanpa token, Then respons 200 `{"status":"ok"}`. Tidak ada endpoint status sistem publik di NestJS; konfigurasi efektif (model, path tool) diperiksa lewat log saat startup. _(API)_
     - [ ] **US-19.2** Given kredensial Cloudflare Workers AI salah, `CLOUDFLARE_MODEL` tidak tersedia, atau kuota habis, When `GET /health` dipanggil, Then respons tetap datang cepat karena health tidak memanggil layanan LLM eksternal; kegagalan layanan AI muncul saat Job berjalan sebagai status error dengan pesan yang jelas. Tidak ada kewajiban chip status pada UI. _(API)_
2. **US-20. Konfigurasi lewat environment variable**
   - **Description:** Pemilik mengatur model dan batas lewat environment variable.
   - **User Story:** Sebagai pemilik, saya ingin mengatur model dan batas lewat environment variable, agar saya bisa menyesuaikan dengan kemampuan komputer tanpa mengubah kode.
   - **AC fitur:** 1.3, 1.6
   - **Acceptance Criteria:**
     - [ ] **US-20.1** Given WHISPER_MODEL=base, When server dijalankan ulang, Then konfigurasi efektif melalui API/log menunjukkan model base tanpa perubahan kode. Tidak ada chip Whisper pada UI. _(API/Log)_
     - [x] **US-20.2** Given file `worker/src/clipze_worker/config.py`, When dibandingkan dengan README, Then setiap variabel yang dibaca config.py terdokumentasi di `worker/README.md` beserta nilai bawaannya. _(File)_ _(Dipenuhi: seluruh variabel Worker terdokumentasi.)_
3. **US-21. Job diproses bergantian**
   - **Description:** Pemilik ingin beberapa job diproses bergantian.
   - **User Story:** Sebagai pemilik, saya ingin beberapa job diproses bergantian, agar komputer tidak kehabisan memori saat ada banyak permintaan.
   - **AC fitur:** 4.3
   - **Acceptance Criteria:**
     - [ ] **US-21.1** Given dua job dikirim berurutan, When yang pertama masih berjalan, Then yang kedua berstatus queued dengan pesan menunggu antrean, hanya satu proses Whisper atau ffmpeg yang aktif, dan keduanya akhirnya selesai tanpa error. _(API)_
4. **US-22. Pembersihan file sementara dan pengelolaan disk**
   - **Description:** Pemilik ingin file sementara dibersihkan dan pertumbuhan disk terkendali.
   - **User Story:** Sebagai pemilik, saya ingin file sementara dibersihkan dan pertumbuhan disk terkendali, agar disk tidak penuh oleh file yang tidak diperlukan.
   - **AC fitur:** 4.6
   - **Acceptance Criteria:**
     - [ ] **US-22.1** Given job selesai, When folder job diperiksa, Then file `source.*` sudah dihapus dan klip masih ada. _(File)\*
     - [ ] **US-22.2** [DIPERBARUI] Tidak ada pembersihan otomatis berdasarkan `JOB_TTL_HOURS`; Job dan file hasil dipertahankan. Server tidak memindai atau menghapus folder Job saat dinyalakan. Penghapusan dilakukan manual oleh pengguna melalui `DELETE /api/jobs/{id}` (US-24). _(File)_

#### Nice to Have (P2) - Future Consideration

1. **US-06. Subtitle (arsip scope sumber)** — Prioritas sumber: _Nice to have (not mvp)_. **[DIPINDAHKAN KE SCOPE MVP 30 Desember 2026 sebagai preset subtitle otomatis US-28; pemilihan bahasa ucapan tetap P0 di Epic 2.]**
   - **Description:** Kontrol subtitle manual tetap dikeluarkan dari MVP; subtitle tersedia lewat preset otomatis `subtitlePreset` (US-28) dan pemilihan bahasa untuk transkripsi tetap menjadi kebutuhan P0.
   - **User Story (sumber):** Subtitle otomatis tersedia lewat preset saat membuat Job; transkripsi Whisper tetap dipakai untuk analisis momen dan subtitle.
   - **AC fitur:** 2.1, 3.3
   - **Acceptance Criteria:**
     - [ ] **US-06.1** Given subtitles=true, When klip dirender, Then teks karaoke tampil di video dan file clip_NN.ass dibuat. _(File, UI)_ **[DIPINDAHKAN KE SCOPE MVP 30 Desember 2026: diimplementasikan sebagai preset subtitle otomatis US-28; file ASS hanya sementara (`.sub-NN.ass`) dan dibersihkan setelah render, tidak disimpan sebagai `clip_NN.ass`.]**
     - [ ] **US-06.2** Given subtitles=false, When klip dirender, Then tidak ada teks di video dan tidak ada file .ass. _(File)_ **[DIPINDAHKAN KE SCOPE MVP 30 Desember 2026: `subtitlePreset=none` (default API/DB) tidak menampilkan subtitle dan tidak menyisakan file ASS; lihat US-28.]**
     - **US-06.3** Dipindahkan ke Epic 2 sebagai kebutuhan P0 pemilihan bahasa ucapan; tidak bergantung pada fitur subtitle, tetapi bahasa yang dipilih/dideteksi juga menentukan apakah subtitle Phase 1 didukung (`id`/`en`).

#### Prioritas Tidak Dinyatakan di Dokumen User Stories

US-10, US-11, dan US-18 memiliki acceptance criteria di dokumen Acceptance Criteria, tetapi teks cerita dan prioritasnya tidak ada di dokumen User Stories.

1. **US-10. Tetap berjalan tanpa Cloudflare Workers AI** _(judul disesuaikan dengan backend LLM saat ini)_
   - **Catatan scope MVP:** Karena analisis hanya lewat Cloudflare Workers AI, jalur tanpa LLM (heuristik) dikeluarkan dari MVP.
   - **Acceptance Criteria:**
     - [ ] **~~US-10.1** Given layanan LLM tidak berjalan dan LLM_BACKEND=auto, When job selesai, Then engine berbunyi “Heuristik (tanpa LLM)” disertai alasannya, dan klip tetap dihasilkan.~~ \*(API, UI)**\* [DI LUAR SCOPE MVP: tanpa fallback heuristik]**
     - [ ] **US-10.2** Given Cloudflare Workers AI dapat dipanggil dan model tersedia, When job selesai, Then engine berbunyi “Cloudflare” diikuti nama model. _(API)_
     - [ ] **US-10.3** Given kredensial Cloudflare Workers AI salah atau kuota habis, When job berjalan, Then status error dengan pesan “Layanan analisis AI sedang tidak tersedia.” _(API)_
     - [ ] **US-10.4** Given Cloudflare Workers AI membalas teks yang bukan JSON atau berisi id kalimat yang tidak ada, When analisis berjalan, Then server tidak crash, item tidak valid dibuang, dan bila seluruh respons tidak valid Job berstatus error dengan pesan “Analisis AI gagal menghasilkan klip yang valid.” _(API)_ **[Bagian fallback heuristik: DI LUAR SCOPE MVP, tanpa fallback heuristik]**
2. **US-11. Saran saat tidak ada segmen cocok** _(judul sesuai dokumen sumber)_
   - **Acceptance Criteria:**
     - [ ] **US-11.1** Given video 15 detik dengan preset durasi `60` (60–90 detik), When analisis tidak menemukan segmen yang memenuhi rentang, Then status error dengan pesan yang menyarankan mencoba video lain atau memilih durasi klip berbeda. _(API, UI)_
     - [ ] **US-11.2** **[BARU: keputusan scope MVP]** Given tidak ada klip yang melewati ambang kualitas minimum, When analisis selesai, Then status error dengan pesan yang menyarankan mencoba video lain atau melonggarkan rentang durasi, dan tombol “Coba lagi” tersedia. Hasil 1 klip tetap dianggap berhasil. _(API, UI)_
3. **US-18. Klip siap posting** _(judul sesuai dokumen sumber)_
   - **Acceptance Criteria:**
     - [ ] **US-18.1** Given klip hasil render, When diperiksa dengan ffprobe, Then codec video H.264, codec audio AAC, dan pixel format yuv420p. _(File)_
     - [ ] **US-18.2** **[DIPINDAHKAN KE SCOPE MVP 30 Desember 2026]** Given 5 klip sampel dengan subtitle preset, When subtitle diamati, Then kata yang disorot tidak terlambat atau mendahului ucapan lebih dari kira-kira 0,3 detik, dan teks tidak terpotong di tepi frame. _(UI)_ Verifikasi visual word timestamp tetap diperlukan (lihat US-28.8).
     - [ ] **US-18.3** Given klip sampel, When loudness diukur (ffmpeg -i klip.mp4 -af ebur128 -f null -), Then hasilnya sekitar -16 LUFS (toleransi 2 LU). _(File)_

### Non-Functional Requirements

#### Performance

- Kecepatan (target awal): video 10 menit selesai dalam 10 menit atau kurang pada CPU biasa dengan Whisper small, dan jauh lebih cepat dengan GPU. Angka ini harus dikalibrasi setelah diukur di perangkat pengguna.
- `GET /health` milik Worker tetap merespons cepat walaupun layanan Cloudflare Workers AI tidak dapat dihubungi, karena health tidak memanggil layanan LLM eksternal; kegagalan layanan AI terdeteksi saat Job berjalan (US-19.2).
- File yang bukan video/audio valid menghasilkan error dalam 10 detik (US-03.2).
- Beberapa job diproses satu per satu; hanya satu proses Whisper atau ffmpeg yang aktif pada satu waktu (AC-4.3, US-21.1).
- Batas masukan: MAX_UPLOAD_MB (upload) dan MAX_VIDEO_MINUTES (durasi video). Nilai awal MAX_VIDEO_MINUTES adalah 60 menit, sejalan dengan set uji yang berdurasi sampai 60 menit, dan dikalibrasi setelah uji waktu proses di perangkat pengguna. Nilai MAX_UPLOAD_MB ditetapkan dari ukuran file terbesar di set uji ditambah margin.
- ~~Jumlah klip paling banyak 10 per job (US-04.2).~~ **[DI LUAR SCOPE MVP]** Jumlah klip tidak diinput pengguna; pembatas ada di sisi input (ukuran file dan durasi video) dan ambang skor. Worker menerapkan batas pengaman teknis maksimum 100 klip per Job.

#### Security & Privacy

- Tidak ada path traversal: ID job harus cocok dengan pola 12 karakter heksadesimal; nomor klip milik job lain atau tidak ada menghasilkan 404; nama file upload hanya disimpan sebagai `source.<ekstensi>` di folder job (AC-4.7, US-23.1 sampai US-23.3).
- Video sumber dihapus setelah render berhasil; transcript, klip, dan thumbnail dipertahankan. Tidak ada TTL atau penghapusan otomatis (AC-4.6). Penghapusan manual lewat `DELETE /api/jobs/{id}` hanya menghapus metadata dan file Job yang diminta (US-24).
- Aplikasi dijalankan di komputer pemilik sendiri dan analisis AI hanya lewat Cloudflare Workers AI (transkrip dikirim ke layanan Cloudflare melalui HTTPS).
- Autentikasi, enkripsi data, dan kepatuhan regulasi (mis. GDPR, CCPA): _tidak tercantum di dokumen sumber_. Akun dan tim berada di luar cakupan MVP.

#### Scalability

- MVP memproses job satu per satu. Antrean persisten berada di luar cakupan MVP: daftar antrean in-memory hilang saat server restart. Metadata job tetap tersimpan di PostgreSQL; pemulihan job queued/running setelah restart belum ditetapkan.
- Target pertumbuhan pengguna dan pertimbangan infrastruktur: _tidak tercantum di dokumen sumber_.

#### Accessibility

- _Tidak tercantum di dokumen sumber._

#### Browser/Platform Support

- Klip mp4 (H.264 dan AAC, pixel format yuv420p) harus bisa diputar di browser dan ponsel (AC-3.1, US-18.1).
- Aplikasi harus bisa dijalankan dari README di komputer pengguna, termasuk di Windows atau macOS kalau itu target pengguna (Definition of Done).
- Daftar versi browser, platform mobile, dan breakpoint responsif: _tidak tercantum di dokumen sumber_.

---

## User Experience & Design

### User Flow Diagram

_Tautan diagram alur tidak tercantum di dokumen sumber._ Tahap berikut adalah pipeline internal; UI MVP hanya menampilkan persentase progres:

```
Persiapan → Transkripsi → Analisis AI → Memotong → Selesai
(prepare)   (transcribe)   (analyze)     (render)    (done)
```

### Wireframes/Mockups

Desain: Clipze — page UI.

Keputusan sinkronisasi UI:

- Select durasi klip: Pendek 15–30 detik, Sedang 30–60 detik (default), Panjang 60–90 detik. Select bahasa: Deteksi otomatis (default), Bahasa Indonesia, English. State antrean memakai variasi kartu proyek dengan badge “Menunggu” dan pesan singkat, tanpa halaman baru.
- Subtitle preset (v2.3): Pre-processing menambah bagian “Subtitle” setelah “Clip template” berisi radio card `Tanpa subtitle` (`none`), `Bold` (default), `Clean`, dan `Classic` dengan preview gaya; tidak ada kontrol teks/timing/posisi/font/warna. Preset berlaku untuk semua klip Job dan tidak dapat diubah setelah Job dibuat. Project Detail tidak menambah picker/aksi re-render subtitle.
- Campaign Kit (v2.2): sidebar utama menambah item “Campaigns” menuju `/campaigns` (daftar + aksi buat/edit/hapus) dengan form `/campaigns/new` dan `/campaigns/:id/edit` di Main Layout. Pre-processing menambah pilihan “Campaign (opsional)” di atas pengaturan lain; saat campaign dipilih, select preset durasi diganti kotak informasi rentang durasi ketat campaign, ringkasan fitur/hashtag wajib tampil, dan batas hook dijelaskan bila `title_card` dipilih. Project Detail menampilkan kartu ringkasan campaign (badge, nama, rentang durasi, hashtag wajib, label fitur, checklist posting read-only + tombol “Salin checklist”) setelah judul Job untuk Job campaign; kartu proyek menampilkan chip “Campaign: {name}”. Tidak ada kontrol posisi/ukuran/warna/font overlay, editor checklist, atau otomasi posting.
- Error input/pipeline dan hasil tanpa klip yang lolos ambang tetap wajib memiliki pesan jelas serta tombol “Coba lagi” sesuai US-13 dan US-11.2. Desain state ini dibuat pada frame baru; frame yang sudah ada tidak ditimpa untuk membuat error state.
- Nama file dan ukuran MB tetap wajib tampil (US-01.4). Penambahan ukuran file diperbolehkan pada frame upload yang sudah ada.
- Klik atau drag-and-drop berlaku sebelum file dipilih; area upload awal dikonfirmasi sudah tersedia oleh pemilik produk. Jangan dianggap sebagai kebutuhan layar baru yang belum dibuat.
- Skor >8 menggunakan lime; skor ≤8 putih. Pembaruan badge diperbolehkan pada frame hasil yang sudah ada.
- Pembaruan PRD ini tidak menyatakan perubahan Figma tersebut sudah dikerjakan.

### Key Interactions

1. **Memilih video**
   - **Trigger:** Kreator memilih file lewat klik atau drag and drop, atau menempelkan link.
   - **Behavior:** Nama file dan ukurannya (MB) tampil di area upload.
   - **Feedback:** Pesan jelas bila format salah, file terlalu besar, atau request kosong.
2. **Memantau progres**
   - **Trigger:** Job berjalan.
   - **Behavior:** UI hanya menampilkan persentase progres yang naik monoton; tanpa stepper atau label tahap. ETA tidak diwajibkan.
   - **Feedback:** URL memuat `#<id>` sehingga memuat ulang halaman menampilkan job yang sama.
3. **Menangani error**
   - **Trigger:** Pipeline gagal.
   - **Behavior:** Pesan error berbahasa Indonesia tanpa stack trace tampil di UI.
   - **Feedback:** Tombol “Coba lagi” mengembalikan form ke kondisi awal.
4. **Meninjau hasil**
   - **Trigger:** Job selesai.
   - **Behavior:** Kartu klip menampilkan judul, skor “x/10”, rentang waktu mm:ss sampai mm:ss, durasi dalam detik, alasan, caption posting dan hashtag read-only (bila ada), dan pemutar video. Tombol “Salin caption” menyalin caption dan hashtag klip; tombol “Salin semua caption” di header menyalin caption semua klip yang memilikinya dan nonaktif bila tidak ada. Tidak ada editor teks caption. Skor di atas 8 (>8) menggunakan lime; skor 8 atau kurang (≤8) tetap putih. Tidak ada kategori kuning. Warna ini hanya penekanan visual dan tidak mengubah ambang kualitas minimum skor 7.
   - **Feedback:** Label tombol berubah “Tersalin”/“Semua caption tersalin” selama ±2 detik setelah berhasil; bila clipboard gagal tampil pesan “Gagal menyalin. Salin manual.”. Unduh satuan (nama file `clip-NN.mp4`) atau unduh semua dalam ZIP (termasuk `captions.txt`).
5. **Diagnostik sistem oleh pemilik**
   - **Trigger:** Pemilik memeriksa kesiapan atau masalah aplikasi.
   - **Behavior:** Kesehatan Worker diperiksa lewat `GET /health`; detail konfigurasi dan error diperiksa lewat log. Tidak ada API status sistem publik atau chip status sistem pada UI.
   - **Feedback:** Bila ada masalah, log dan pesan error Job menjelaskan penyebabnya tanpa stack trace.
6. **Menghapus proyek**
   - **Trigger:** Pengguna menekan aksi hapus pada kartu My Projects atau header Project Detail.
   - **Behavior:** Dialog konfirmasi menampilkan judul proyek dan peringatan bahwa video sumber, klip, dan thumbnail dihapus permanen. Tombol hapus nonaktif dengan tooltip "Job sedang diproses dan belum dapat dihapus." selama Job `running`.
   - **Feedback:** Setelah konfirmasi berhasil, Job hilang dari My Projects (atau halaman kembali ke `/projects` dari Project Detail). Kegagalan menampilkan pesan error berbahasa Indonesia di dalam dialog tanpa menutupnya.
7. **Mengelola dan memakai campaign**
   - **Trigger:** Pengguna membuka sidebar “Campaigns” atau memilih campaign di form Pre-processing.
   - **Behavior:** Halaman Campaigns menampilkan daftar campaign dengan preview aset dan aksi buat/edit/hapus; form campaign memuat field brief, durasi wajib, hashtag, caption, branding visual (logo/poster/CTA), batas hook, dan checklist. Di Pre-processing, pilihan campaign bersifat opsional dan default “Tanpa campaign (pengaturan manual)”; memilih campaign menampilkan ringkasan aturannya dan menyembunyikan preset durasi. Di Project Detail Job campaign, kartu campaign menampilkan ringkasan + checklist read-only.
   - **Feedback:** Validasi field menampilkan pesan berbahasa Indonesia; simpan/edit menghapus field yang tidak berubah (tanpa request bila tidak ada perubahan); hapus campaign memakai dialog konfirmasi yang menjelaskan Job lama tetap aman. Tombol “Salin checklist” menyalin item sebagai baris `- item` dengan umpan balik “Tersalin”.
8. **Memilih preset subtitle**
   - **Trigger:** Pengguna membuka Pre-processing dan memilih salah satu preset di bagian “Subtitle” setelah “Clip template”.
   - **Behavior:** Pilihan `Tanpa subtitle`, `Bold` (default), `Clean`, atau `Classic` ditampilkan sebagai kartu preview; preset dikirim sebagai `subtitlePreset` untuk upload maupun URL dan berlaku untuk semua klip Job. Tidak ada editor teks, timing, posisi, font, atau warna; preset tidak dapat diubah setelah Job dibuat.
   - **Feedback:** Subtitle ter-burn-in ke video klip; saat CTA campaign aktif subtitle bergeser ke atas CTA, dan saat poster tampil subtitle disembunyikan. Bahasa di luar `id`/`en` dilewati dengan Job tetap sukses.

### Design Principles for This Product

- Tidak ada layar yang menggantung tanpa penjelasan: setiap kegagalan punya pesan dan jalan keluar (AC-4.2).
- Pengguna baru bisa dari membuka halaman sampai mengunduh klip pertama tanpa bantuan, dengan paling banyak 4 klik utama setelah memilih video (target Kemudahan pakai).
- Pesan error berbahasa Indonesia tanpa stack trace (US-03.4).
- Pengguna tidak diasumsikan paham teknis editing video.

---

## Technical Specifications

### System Architecture

**Keputusan arsitektur MVP (21 November 2026):**

- **Frontend:** React, berjalan sebagai aplikasi web dan berkomunikasi hanya dengan REST API NestJS.
- **Backend API:** NestJS menangani validasi request, pembuatan job, status/progress, metadata hasil, serta endpoint preview dan download.
- **Database:** PostgreSQL sebagai penyimpanan persisten metadata job dan klip, diakses oleh NestJS melalui Prisma ORM. Database tidak digunakan untuk menyimpan binary video.
- **Worker:** Python Worker menjalankan pipeline yang membutuhkan ekosistem Python/media: yt-dlp, Whisper, pemanggilan Cloudflare Workers AI melalui HTTPS, dan FFmpeg/ffprobe. Worker berjalan sebagai proses/service terpisah dari NestJS.
- **Komunikasi backend–worker:** NestJS mengirim instruksi job ke internal HTTP endpoint milik Python Worker. Worker menerima `jobId`, path file sumber, dan opsi pemrosesan; worker melaporkan perubahan status/progress/hasil kembali ke endpoint internal NestJS. Endpoint internal tidak diekspos sebagai API publik untuk frontend.
- **File storage:** local filesystem pada direktori bersama `data/jobs/<id>`. NestJS menyimpan upload dan menyediakan file hasil melalui endpoint API; Python Worker membaca sumber dan menulis transcript serta klip ke direktori job yang sama. File video tidak dikirim bolak-balik sebagai payload HTTP antarservice.
- **Queue:** antrean in-memory di NestJS untuk MVP; beberapa job diproses satu per satu agar proses Whisper/FFmpeg tidak berjalan bersamaan dan membebani komputer. Redis/BullMQ tidak digunakan pada MVP.
- **Runtime:** seluruh komponen dijalankan dan dirawat di komputer pemilik. Docker Compose dapat digunakan untuk membantu menjalankan service pendukung, tetapi bukan persyaratan arsitektur. Tidak ada service LLM lokal yang perlu dijalankan; analisis memakai kredensial Cloudflare Workers AI yang diatur lewat environment variable.

**Alur utama:** React mengirim file/link dan opsi ke `POST /api/jobs` → NestJS membuat record job di PostgreSQL dan menyimpan file upload → NestJS memasukkan job ke antrean in-memory → Python Worker memproses file melalui yt-dlp/Whisper/Cloudflare Workers AI/FFmpeg → worker menulis file hasil ke `data/jobs/<id>` dan melaporkan progress/hasil ke NestJS → React mengambil status melalui `GET /api/jobs/{id}` secara berkala → NestJS menyajikan preview/download klip.

**Komponen pipeline:**

- **ffmpeg / ffprobe** untuk render klip (H.264, AAC, loudnorm), smart reframe hybrid (scene detection dan `filter_complex` untuk crop/blur-fill), burn-in subtitle lewat filter `subtitles`/libass dari file ASS sementara, dan pemeriksaan hasil.
- **libass (via FFmpeg)** untuk merender subtitle dari file `.sub-NN.ass` sementara buatan Worker; layout dan pengukuran teks memakai Pillow + font Plus Jakarta Sans yang dibundel. Tidak ada dependency baru di luar FFmpeg yang sudah dipakai.
- **OpenCV (YuNet)** untuk deteksi wajah pada mode `smart` (model ONNX dibundel di Worker). Bersifat opsional saat runtime: bila model atau OpenCV tidak tersedia, deteksi kosong dan shot memakai blur-fill tanpa menggagalkan Job.
- **Whisper** untuk transkripsi dengan timestamp per kata (model diatur lewat `WHISPER_MODEL`).
- **Cloudflare Workers AI (HTTPS API)** untuk analisis dan pemilihan momen. **[Scope MVP: satu-satunya mesin analisis]**
- **Pillow + font Plus Jakarta Sans** untuk merender banner putih `title_card` (PNG RGBA) sebelum di-overlay FFmpeg. Font dibundel di Worker dengan lisensi SIL OFL 1.1.
- **yt-dlp** untuk mengunduh video dari link.

### Data Model

Metadata disimpan di PostgreSQL melalui Prisma. Struktur konseptual MVP:

- **Campaign** (`campaigns`, baru v2.2): `id` (12 karakter heksadesimal), `name` (1–80), `brief` (`TEXT`, 1–4000), `minDurationSeconds`/`maxDurationSeconds` (5–180, `min < max`), `requiredHashtags` (`TEXT[]`, default `[]`, 0–10 setelah dedupe, lowercase berawalan `#`), `captionMode` (enum `CampaignCaptionMode`: `ai`/`template`, default `ai`), `captionTemplate` (`TEXT`, nullable, ≤1000, wajib saat `template`), `ctaText` (nullable, ≤160, tanpa emoji/simbol), `ctaTiming` (enum `CampaignCtaTiming`: `end`/`full`, default `end`), `logoFile`/`posterFile` (nullable, nama file basename di direktori campaign), `hookMaxPercent` (nullable, 10–100), `postingChecklist` (`TEXT[]`, default `[]`, ≤10 item × 200 karakter), `createdAt`, `updatedAt`, dan relasi `jobs`. Tidak menyimpan binary gambar di PostgreSQL.
- **Job:** `id` (12 karakter heksadesimal, primary identifier), `inputType` (`upload` atau `url`), `sourceUrl`, `sourceFileName`, `title` (Job upload: nama file asli tanpa ekstensi sejak dibuat; Job URL: judul asli video dari metadata sumber saat `prepare`; judul klip AI hanya fallback bila judul sumber tidak tersedia sampai selesai), `thumbnailPath` (`source-thumbnail.jpg` selama proses lalu `thumbnail.jpg` frame klip setelah selesai), `status` (`queued`, `running`, `done`, `error`), `stage` (`prepare`, `transcribe`, `analyze`, `render`, `done`), `progress` (0 sampai 100), `engine`, `durationSeconds` (preset 15/30/60; `null` untuk Job campaign karena preset diabaikan), `language`, `aspectRatio`, `framingMode` (`pad`, `smart`, atau `blur`, default `pad`), `clipTemplate` (`none` atau `title_card`, default `none`), `subtitlePreset` (`none`, `bold`, `clean`, atau `classic`, default `none`), `errorMessage` (nullable), `campaignId` (nullable, FK ke `campaigns.id` dengan `ON DELETE SET NULL`, index), `campaignSnapshot` (`JSONB`, nullable; salinan konfigurasi campaign saat Job dibuat tanpa `brief`/nama file internal), `createdAt`, `updatedAt`, `startedAt`, `finishedAt`, dan relasi `clips`.
- **Clip:** `id` (UUID), `jobId` (foreign key ke Job), `order`, `title`, `reason`, `score` (1 sampai 10), `startSeconds`, `endSeconds`, `fileName`, `caption` (`TEXT`, nullable; null untuk Job lama atau bila caption AI kosong/invalid), `hashtags` (`TEXT[]`, default array kosong; 0–10 tag), dan `createdAt`. Durasi diturunkan dari `endSeconds - startSeconds`; `streamUrl` dan `downloadUrl` dibentuk oleh API berdasarkan Job dan Clip, bukan disimpan sebagai path absolut. `caption` untuk Job URL sudah termasuk baris `\n\nSumber: <sourceUrl>`.
- **File job:** `data/jobs/<id>` berisi `source.*` (dihapus setelah render berhasil; dipertahankan pada Job gagal), `source-thumbnail.jpg` (thumbnail video sumber, best-effort saat `prepare`, dihapus setelah Job sukses), `transcript.json`, `clip-01.mp4`, `clip-02.mp4`, dan seterusnya, serta `thumbnail.jpg`. Untuk Job campaign, direktori Job juga memuat salinan aset `campaign-logo.<ext>` dan/atau `campaign-poster.<ext>` (dibuat saat Job dibuat; menjadi sumber overlay dan ikut terhapus saat Job dihapus). File sementara seperti `audio.wav`, `*.progress`, banner sementara `.banner-NN.png`, file ASS subtitle sementara `.sub-NN.ass`, overlay sementara CTA/poster, dan sejenisnya dibersihkan otomatis. Hook title tidak disimpan di DB maupun file metadata; hasilnya hanya di-burn-in ke video. `captions.txt` tidak disimpan sebagai file tetap di folder Job; file itu dibentuk saat respons ZIP diminta. Path file disimpan relatif terhadap direktori data bila diperlukan; jangan menyimpan path absolut yang bergantung pada mesin.
- **File campaign:** `data/campaigns/<campaign-id>/` berisi `logo.<ext>` dan/atau `poster.<ext>` (PNG/JPEG/WebP tervalidasi magic bytes; logo ≤5 MB, poster ≤10 MB). Direktori campaign dihapus saat campaign dihapus dan tidak memengaruhi salinan aset di Job lama. `data/campaigns/` berada di bawah `data/` yang di-ignore git.

**Catatan:** Prisma schema dan tipe kolom final ditentukan saat implementasi. PostgreSQL menyimpan metadata; binary video/audio tetap di local filesystem.

### API Requirements

#### Endpoints Needed

| Endpoint                               | Method | Purpose                         | Request                                                                                                                                                    | Response                                                                                                                                                                                                 |
| -------------------------------------- | ------ | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/api/jobs`                            | POST   | Membuat job dari file atau link | multipart `file` **atau** JSON/form `sourceUrl`; opsional `durationSeconds` (15, 30, 60), `language` (`auto`, `id`, `en`), `aspectRatio` (`9:16`, `1:1`, `16:9`), `framingMode` (`pad`, `smart`, `blur`; bawaan `pad`), `clipTemplate` (`none`, `title_card`; bawaan `none`), `subtitlePreset` (`none`, `bold`, `clean`, `classic`; bawaan `none`), `campaignId` (12 hex; opsional, `null`/kosong = tanpa campaign) | 201 envelope `{ success, data, meta }` berisi detail Job (`id`, `inputType`, `status`, `stage`, `progress`, opsi termasuk `framingMode`, `clipTemplate`, `subtitlePreset`, `campaignId`, `campaignName`, `campaign`, `clips[]`); 400 bila sumber bukan tepat satu atau opsi tidak valid (termasuk `campaignId` bukan 12 hex / `CAMPAIGN_NOT_FOUND`); 415 format file; 413 melebihi MAX_UPLOAD_MB; Job campaign mengabaikan `durationSeconds` dan menyimpan `null` |
| `/api/jobs?page=1&limit=20`            | GET    | Daftar Job untuk My Projects    | `page` (bawaan 1), `limit` (bawaan 20, maksimum 100)                                                                                                       | 200 envelope dengan `data[]` ringkasan Job (termasuk `clipTemplate`, `subtitlePreset`, `campaignId`, `campaignName`, nullable) dan `meta` pagination (`page`, `limit`, `total`, `totalPages`)                                                                                                  |
| `/api/jobs/{id}`                       | GET    | Status dan hasil job            | `id` (12 heksadesimal)                                                                                                                                     | 200 detail Job berisi `status`, `stage`, `progress`, `framingMode`, `clipTemplate`, `subtitlePreset`, `campaignId`, `campaignName`, `campaign` (objek snapshot `{ id, name, minDurationSeconds, maxDurationSeconds, requiredHashtags, captionMode, ctaText, ctaTiming, hasLogo, hasPoster, hookMaxPercent, postingChecklist }` atau `null`; `id` bernilai `null` bila campaign asal sudah dihapus; tanpa `brief`/nama file internal/`captionTemplate`), `engine`, `title`, `thumbnailUrl`, `errorMessage`, `clips[]`; tiap elemen `clips[]` memuat `caption` (`string \| null`) dan `hashtags` (`string[]`, 0–10); 404 bila job tidak ditemukan atau id tidak valid                                          |
| `/api/jobs/{id}/clips`                 | GET    | Daftar klip Job                 | `id`                                                                                                                                                       | 200 envelope dengan `data[]` klip (termasuk `caption` dan `hashtags`); 404 bila job tidak ditemukan                                                                                                                                           |
| `/api/jobs/{id}/clips/{clipId}`        | GET    | Detail satu klip                | `id`, `clipId` (UUID)                                                                                                                                      | 200 envelope dengan detail klip (`caption`, `hashtags`, `streamUrl`/`downloadUrl`); 404 bila klip tidak ada                                                                                                                    |
| `/api/jobs/{id}/clips/{clipId}/stream` | GET    | Pratinjau klip                  | `id`, `clipId`                                                                                                                                             | 200 `video/mp4`; 206 Partial Content bila header `Range` valid; 404 bila klip tidak ada                                                                                                                   |
| `/api/jobs/{id}/clips/{clipId}/download` | GET  | Unduh satu klip                 | `id`, `clipId`                                                                                                                                             | 200 dengan `Content-Disposition: attachment`, nama file mengikuti `clip-NN.mp4` (mis. `clip-01.mp4`); 404 bila klip tidak ada                                                                            |
| `/api/jobs/{id}/download`              | GET    | Unduh semua klip sebagai ZIP    | `id`                                                                                                                                                       | 200 `application/zip` berisi mp4 sebanyak klip ditambah `captions.txt` (caption + hashtag semua klip urut `order`, placeholder untuk klip tanpa caption); 404 bila job belum memiliki klip                                                                                                                          |
| `/api/jobs/{id}/thumbnail`             | GET    | Thumbnail Job                   | `id`                                                                                                                                                       | 200 `image/jpeg` (atau tipe thumbnail yang tersimpan); 404 bila thumbnail belum tersedia                                                                                                                  |
| `/api/jobs/{id}`                       | DELETE | Hapus Job secara permanen       | `id` (12 heksadesimal)                                                                                                                                    | 200 envelope `{ success: true, data: { id }, meta: null }`; 404 `JOB_NOT_FOUND` bila Job tidak ada atau id tidak valid; 409 `JOB_NOT_DELETABLE` bila Job `running`; 500 `JOB_DELETE_FAILED` bila direktori gagal dihapus (metadata dipertahankan) |
| `/api/campaigns`                       | GET    | Daftar campaign                 | —                                                                                                                                                          | 200 envelope `{ success: true, data: CampaignResponse[], meta: null }`; tiap campaign memuat field konfigurasi + `logoUrl`/`posterUrl` (nullable) |
| `/api/campaigns`                       | POST   | Membuat campaign                | multipart/form-data atau JSON: `name`, `brief`, `minDurationSeconds`, `maxDurationSeconds`, `requiredHashtags` (array atau JSON string multipart; opsional), `captionMode` (opsional, default `ai`), `captionTemplate`, `ctaText`, `ctaTiming` (opsional, default `end`), `hookMaxPercent`, `postingChecklist` (array/JSON string; opsional), file `logo`/`poster` (opsional) | 201 envelope berisi `CampaignResponse`; 400 pesan validasi Indonesia; 415 format/tipe aset tidak didukung; 413 ukuran melebihi batas |
| `/api/campaigns/{id}`                  | GET    | Detail campaign                 | `id` (12 hex)                                                                                                                                              | 200 envelope berisi `CampaignResponse`; 404 `CAMPAIGN_NOT_FOUND` |
| `/api/campaigns/{id}`                  | PATCH  | Mengubah sebagian campaign      | multipart/form-data atau JSON: hanya field yang dikirim yang diubah; string kosong `""` untuk field nullable (`captionTemplate`, `ctaText`, `hookMaxPercent`) berarti `null`; `requiredHashtags`/`postingChecklist` mengganti seluruh daftar; file `logo`/`poster` baru mengganti aset; flag `removeLogo`/`removePoster` (`true`) menghapus aset; `captionTemplate` kosong diabaikan saat `captionMode=ai` | 200 envelope berisi `CampaignResponse`; 400/404/413/415 sesuai validasi |
| `/api/campaigns/{id}`                  | DELETE | Menghapus campaign              | `id` (12 hex)                                                                                                                                              | 200 envelope `{ success: true, data: { id }, meta: null }`; 404 `CAMPAIGN_NOT_FOUND` bila tidak ada/id tidak valid. Job lama tetap ada (`campaignId` menjadi `null`, snapshot dan aset Job tetap) |
| `/api/campaigns/{id}/logo`             | GET    | Menyajikan logo campaign        | `id`                                                                                                                                                       | 200 `image/png`/`image/jpeg`/`image/webp`; 404 bila tidak ada |
| `/api/campaigns/{id}/poster`           | GET    | Menyajikan poster campaign      | `id`                                                                                                                                                       | 200 `image/png`/`image/jpeg`/`image/webp`; 404 bila tidak ada |

Tidak ada endpoint `/api/status` atau endpoint status sistem publik lain. Diagnostik tersedia lewat log NestJS/Worker dan `GET /health` milik Worker (tanpa token, respons `{"status":"ok"}`).

Kontrak error tambahan Campaign Kit: `CAMPAIGN_NOT_FOUND` (404 untuk endpoint campaign; 400 “Campaign yang dipilih tidak ditemukan.” saat `POST /api/jobs` dengan `campaignId` yang tidak ada), `CAMPAIGN_ASSET_UNAVAILABLE` (error Job saat penyalinan aset campaign gagal: “Aset campaign tidak ditemukan di penyimpanan. Perbarui campaign lalu coba lagi.”), `campaignId` bukan 12 hex → 400 “campaignId tidak valid.”, format aset tidak didukung → 415 `UNSUPPORTED_MEDIA_TYPE` dengan pesan “Format logo/poster tidak didukung. Gunakan PNG, JPG, atau WebP.”, ukuran aset melebihi batas → 413. Pesan validasi campaign berbahasa Indonesia ada di `campaign-rules.ts` dan dicerminkan di form frontend.

**Internal service endpoints (bukan API publik frontend):** Semua endpoint internal berada di luar prefix `/api` dan memerlukan header `X-Internal-Token` yang cocok dengan `INTERNAL_API_TOKEN`; bila token belum dikonfigurasi, endpoint gagal tertutup (401).

- NestJS → Worker: `POST {WORKER_URL}/internal/jobs` dengan payload `{ jobId, inputType, sourcePath, sourceUrl, options }` dan `options.framingMode` (`pad`, `smart`, atau `blur`; payload lama tanpa field ini diperlakukan sebagai `pad`) serta `options.clipTemplate` (`none` atau `title_card`; payload lama tanpa field ini diperlakukan sebagai `none`), `options.subtitlePreset` (`none`, `bold`, `clean`, atau `classic`; payload lama tanpa field ini diperlakukan sebagai `none`), dan `options.campaign` selalu dikirim (bernilai `null` untuk Job non-campaign) berisi `name`, `brief`, `minDurationSeconds`, `maxDurationSeconds`, `requiredHashtags`, `captionMode`, `captionTemplate`, `ctaText`, `ctaTiming`, `hookMaxPercent`, `logoFile`, `posterFile` (basename polos di direktori Job; tanpa `postingChecklist`/`campaignId`/versi). `POST {WORKER_URL}/internal/jobs/{id}/cancel` untuk pembatalan best-effort.
- Worker → NestJS: `POST /internal/jobs/{id}/progress`, `/clips`, `/complete`, dan `/fail`. Callback `/progress` menerima `title` (opsional, maks. 200) dan `thumbnailPath` (opsional, nama file polos) agar judul dan thumbnail video sumber tampil selama Job berjalan; `markDone` tidak menimpa `title` yang sudah ada. Callback `/clips` membawa `caption` (opsional, maks. 1000 karakter) dan `hashtags` (opsional, maks. 10 item, tiap item maks. 31 karakter termasuk `#`) per klip; payload lama tanpa kedua field tetap diterima (menjadi `null`/`[]`).
- Callback Worker memakai retry eksponensial untuk error jaringan/5xx (3 retry setelah percobaan pertama) dan tidak mengulang pada 4xx. Timeout dispatch memakai `WORKER_DISPATCH_TIMEOUT_MS`; batas total pemrosesan memakai `WORKER_JOB_TIMEOUT_MS`.

### Third-Party Integrations

- **Whisper:** transkripsi lokal dengan timestamp per kata. Model: WHISPER_MODEL (small dipakai sebagai acuan target kecepatan; medium atau large-v3 sebagai opsi bila perlu). Rate limit dan autentikasi: tidak berlaku/tidak tercantum.
- **Cloudflare Workers AI:** LLM eksternal untuk analisis melalui endpoint chat completions yang kompatibel OpenAI (`POST https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/v1/chat/completions`) dengan header `Authorization: Bearer <CLOUDFLARE_API_TOKEN>`. `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`, dan `CLOUDFLARE_MODEL` wajib diisi; model harus mendukung JSON mode. Transkrip video dikirim ke Cloudflare untuk dianalisis. `GET /health` Worker tidak memeriksa ketersediaan layanan Cloudflare; kegagalan kredensial atau kuota muncul saat Job berjalan dengan pesan “Layanan analisis AI sedang tidak tersedia.”
- **yt-dlp:** unduhan dari link http/https publik.
- **ffmpeg / ffprobe:** render dan verifikasi.

### Technical Constraints

- Metadata job dan klip disimpan persisten di PostgreSQL. Antrean eksekusi tetap in-memory; setelah restart, antrean yang belum diproses tidak otomatis dipulihkan. Job `queued`/`running` yang terputus dibiarkan apa adanya dan tidak di-resume otomatis pada MVP.
- Tidak ada TTL atau penghapusan otomatis. `source.*` dihapus setelah render berhasil dan dipertahankan pada Job gagal; transcript, klip, dan thumbnail dipertahankan. Penggunaan disk bertambah seiring jumlah Job; pengguna dapat menghapus Job secara manual melalui `DELETE /api/jobs/{id}` (hard delete metadata, Clip, dan direktori `data/jobs/<id>`), kecuali saat Job `running` (409).
- Konfigurasi runtime dibagi sesuai komponen: konfigurasi NestJS/backend dan konfigurasi Python Worker. Semua environment variable yang benar-benar dibaca kedua komponen didokumentasikan di README beserta nilai bawaannya.
- Variabel NestJS: `DATABASE_URL`, `PORT` (bawaan 3000), `API_PREFIX` (bawaan `api`), `CORS_ORIGIN` (bawaan `*`), `MAX_UPLOAD_MB` (bawaan 500), `MAX_VIDEO_MINUTES` (bawaan 60), `DATA_DIR` (bawaan `../data`), `WORKER_URL`, `INTERNAL_API_TOKEN`, `WORKER_DISPATCH_TIMEOUT_MS` (bawaan 15000), `WORKER_JOB_TIMEOUT_MS` (bawaan 7200000).
- Variabel Python Worker: `WORKER_HOST` (bawaan `127.0.0.1`), `WORKER_PORT` (bawaan 8000), `DATA_DIR` (bawaan `../data`), `NESTJS_URL` (bawaan `http://localhost:3000`), `INTERNAL_API_TOKEN` (wajib), `WHISPER_MODEL` (bawaan `small`), `WHISPER_COMPUTE` (bawaan `int8`), `WHISPER_DEVICE` (bawaan `auto`), `CLOUDFLARE_ACCOUNT_ID` (wajib), `CLOUDFLARE_API_TOKEN` (wajib), `CLOUDFLARE_MODEL` (wajib), `LLM_TIMEOUT_SECONDS` (bawaan 120), `LLM_CHUNK_CHARS` (bawaan 6000), `CLIP_MIN_SCORE` (bawaan 7), `FFMPEG_PATH`, `FFPROBE_PATH`, `REFRAME_SAMPLE_FPS` (bawaan 2.0; rentang >0 sampai 10), `REFRAME_FACE_MODEL_PATH` (opsional; bawaan model YuNet yang dibundel di Worker), `CALLBACK_TIMEOUT_SECONDS` (bawaan 10), `CALLBACK_MAX_RETRIES` (bawaan 3), `CALLBACK_BACKOFF_SECONDS` (bawaan 0.5), `LOG_LEVEL` (bawaan `INFO`).
- `JOB_TTL_HOURS` tidak lagi digunakan. `LLM_BACKEND`, `OLLAMA_URL`, `OLLAMA_MODEL`, `OLLAMA_TIMEOUT_SECONDS`, dan `LLM_NUM_CTX` telah dihapus; mode `auto` dan fallback heuristik tidak digunakan, dan satu-satunya backend analisis adalah Cloudflare Workers AI. Label `engine` pada Job berbentuk `Cloudflare <model>`.
- Worker membatasi hasil analisis maksimum 100 klip per Job sebagai batas pengaman teknis, bukan input pengguna.
- `clipTemplate` (`none`/`title_card`, default `none`) hanya dipilih saat membuat Job dan tidak dapat diubah setelahnya. Untuk `title_card`, `hook_title` diminta secara kondisional dalam panggilan LLM yang sama per chunk dan hanya di-burn-in ke video; field ini tidak disimpan di DB dan tidak dikembalikan API. Banner PNG sementara di `.banner-NN.png` dihapus setelah tiap klip dirender.
- `subtitlePreset` (`none`/`bold`/`clean`/`classic`; default API/DB `none`, default form UI `bold`) hanya dipilih saat membuat Job dan tidak dapat diubah setelahnya. Subtitle memakai word timestamp dari `transcript.json` (tanpa transkripsi atau panggilan LLM kedua) dan di-burn-in oleh FFmpeg/libass dari file `.sub-NN.ass` sementara pada proses encode yang sama. Preset: `bold` = huruf kapital tebal (gaya ExtraBold, ±7% sisi pendek) putih dengan outline hitam tebal + bayangan dan kata aktif lime `#A3E635`, 1–3 kata/halaman; `clean` = huruf kalimat (gaya SemiBold, ±5,2%) putih dengan outline/bayangan tipis tanpa kotak dan tanpa sorotan kata, 3–6 kata/halaman; `classic` = huruf kalimat (gaya SemiBold, ±4,5%) putih di kotak gelap transparan tanpa sorotan kata, 6–10 kata/halaman. Semua preset maks. 2 baris, lebar ≤84% kanvas, bottom-center dengan margin bawah ±23% (9:16), 9% (16:9), 11% (1:1). Urutan layer: base/framing → subtitle → title card → logo → poster → CTA. Poster aktif (4 detik terakhir; atau sepanjang klip bila durasi ≤4 detik) menyembunyikan subtitle; CTA aktif (`end` 4 detik terakhir, `full` sepanjang klip) menggeser pita subtitle ke atas kotak CTA yang dirender. Kegagalan pembuatan/rendering subtitle menggagalkan Job; file `.sub-NN.ass` dibersihkan dalam `finally` termasuk saat gagal. Phase 1 hanya memproses bahasa transkrip `id`/`en`; bahasa lain melewati subtitle dengan log warning dan Job tetap sukses. Font bundled Plus Jakarta Sans hanya mendukung Latin. SRT sidecar, default/locking subtitle per campaign, dan preset tambahan ditunda ke Phase 2; tidak ada backfill/re-render Job lama.
- Urutan deploy subtitle preset: **Worker lebih dulu** (Worker lama memakai Pydantic `extra="ignore"` sehingga akan diam-diam mengabaikan `options.subtitlePreset` dari NestJS baru dan menghasilkan klip tanpa subtitle; Worker baru menerima payload lama tanpa `subtitlePreset` sebagai `none`), lalu migrasi additive `20261230000000_add_job_subtitle_preset` (`npm run prisma:deploy`) dan NestJS, lalu frontend. Frontend lama tetap berfungsi dengan backend baru (field tambahan diabaikan).
- Caption posting dan hashtag diminta dalam panggilan LLM analisis yang sama per chunk untuk semua Job baru (tanpa field/opsi/toggle baru). Prompt meminta caption Bahasa Indonesia 1–2 kalimat (target 120–220 karakter, tanpa emoji/hashtag/tanda kutip) dan 6–10 hashtag huruf kecil; `caption` (maks. 300 karakter) dan `hashtags` (maks. 10 item, maks. 30 karakter setelah `#`) adalah properti opsional di JSON schema (tidak `required`). `MAX_RESPONSE_TOKENS` Cloudflare Worker dinaikkan menjadi 1536. Bila field kosong/invalid, klip tetap valid dengan `caption: null` dan/atau `hashtags: []`. Untuk Job URL, Worker menempelkan `\n\nSumber: <sourceUrl>` di luar teks AI (total caption callback maks. 1000 karakter; baris sumber dipertahankan utuh). `captions.txt` di ZIP selalu ada untuk Job yang memiliki klip dan dibentuk saat request ZIP.
- Urutan deploy: NestJS (dengan migrasi kolom `caption`/`hashtags` dan DTO callback baru) harus di-deploy lebih dulu atau bersamaan dengan Worker karena `ValidationPipe` memakai `forbidNonWhitelisted`. NestJS baru dengan Worker lama tetap aman; Worker baru dengan NestJS lama akan ditolak 400.
- Campaign Kit (v2.2, US-27): tabel `campaigns` + enum `CampaignCaptionMode`/`CampaignCtaTiming` + kolom Job `campaignId` (FK `ON DELETE SET NULL`, index) dan `campaignSnapshot` (`JSONB`) ditambahkan lewat migrasi additive `20261228145026_add_campaign_kit`; Job lama otomatis `campaignId: null`, `campaignSnapshot: null`. Endpoint `/api/campaigns` (CRUD) dan `/api/campaigns/{id}/logo|poster`; upload multipart memakai `FileFieldsInterceptor` (maks. 2 file, batas multer 10 MB per file; logo >5 MB ditolak di service) dengan validasi ekstensi + MIME + magic bytes PNG/JPEG/WebP; file sementara dibersihkan bila validasi gagal. Aset campaign disimpan di `data/campaigns/<id>/logo.<ext>`/`poster.<ext>`; saat Job campaign dibuat, NestJS memuat campaign, menyalin aset ke `data/jobs/<id>/campaign-logo.<ext>`/`campaign-poster.<ext>`, menyimpan snapshot (`version: 1`, termasuk `brief` dan nama file salinan) dan mengosongkan `durationSeconds`; kegagalan menyalin → `CAMPAIGN_ASSET_UNAVAILABLE` dan direktori Job dibersihkan. API Job tidak mengembalikan `brief` atau nama file internal. Batas/konstanta: nama 80, brief 4000, durasi 5–180 (`min < max`), hashtag wajib 0–10 tervalidasi (`[\p{L}\p{N}\p{M}_]{1,30}` setelah NFKC/lowercase/`#`), template caption 1000, CTA 160 (dinormalisasi membuang emoji/simbol), `hookMaxPercent` 10–100, checklist ≤10 item × 200 karakter, logo ≤5 MB, poster ≤10 MB. Tidak ada dependency, environment variable, atau service baru.
- Pipeline analisis Worker untuk Job campaign: `options.campaign` (Pydantic `extra="ignore"` untuk kompatibilitas payload lama) memvalidasi `captionMode=template` wajib `captionTemplate` non-kosong, `logoFile`/`posterFile` basename polos, `min/max` 5–180 dan `min < max`, `hookMaxPercent` 10–100. Prompt tiap chunk menyisipkan blok brief terdelimitasi beserta instruksi penjaga (brief adalah konteks editorial, tidak boleh mengubah format JSON/skema/bahasa/skor); tidak ada panggilan LLM kedua. Bila `clipTemplate=title_card` atau `captionMode=template` membutuhkan hook, `hook_title` diminta secara kondisional di panggilan yang sama dan tetap burn-in/caption saja (tidak disimpan). Kandidat klip campaign difilter ketat `min <= durasi <= max`; Job non-campaign tetap memakai toleransi ±30%. Hashtag wajib digabung di depan hashtag AI tanpa duplikat (case-insensitive) dan total ≤10. Mode `template` mengganti `{hook}` dengan hook (fallback `hook_title` → `title` → `Klip N`), mempertahankan baris baru/emoji, menambahkan `\n\nSumber: <sourceUrl>` untuk Job URL, dan memotong caption final ≤1000 code unit UTF-16 (bagian AI/template dipotong lebih dulu; baris sumber dipertahankan). Mode `ai` dengan brief memakai caption AI seperti biasa dan mengabaikan `captionTemplate`.
- Pipeline render Worker untuk Job campaign: urutan layer `base → subtitle ter-burn-in (bila subtitlePreset bukan none) → title card → logo → poster → CTA`. Title card memakai aturan v2.0 kecuali `hookMaxPercent` membatasi visibilitas banner ke persentase awal durasi klip (minimal 1 detik; tanpa nilai = sepanjang klip; diabaikan untuk `clipTemplate=none`). Logo diposisikan otomatis di pojok atas kanan (default) atau kiri berdasarkan sampling hingga 8 frame per klip dengan YuNet/OpenCV (padding wajah 20%); kegagalan deteksi selalu fallback ke kanan atas tanpa menggagalkan Job; lebar logo 16% lebar kanvas, tinggi maksimal 10% tinggi kanvas, margin 4%. Poster menutup full-frame pada 4 detik terakhir (letterbox hitam bila rasio berbeda). CTA dirender Pillow (font Plus Jakarta Sans, teks putih di atas latar hitam semi-transparan bersudut bulat, lebar maks. 82% kanvas, bottom-center dengan offset 16% tinggi kanvas, maks. 3 baris, ukuran font 44px turun hingga 26px) dan tampil pada 4 detik terakhir (`end`) atau sepanjang klip (`full`); CTA di atas poster bila keduanya tampil. Saat CTA aktif, pita subtitle bergeser ke atas kotak CTA yang benar-benar dirender (metadata `content_top`); saat poster aktif, subtitle tidak ditampilkan. Overlay tidak menambah durasi atau mengubah audio/codec/dimensi; thumbnail diambil di tengah klip setelah overlay. Aset Job yang hilang/rusak saat render → error Job dengan pesan jelas.
- Urutan deploy Campaign Kit: **Worker lebih dulu** (Worker baru menerima payload lama tanpa `options.campaign`; Worker lama dengan `extra="ignore"` akan diam-diam mengabaikan `options.campaign` dari NestJS baru sehingga Job campaign kehilangan aturan/overlay). Setelah Worker naik, deploy NestJS + `prisma migrate deploy` (migrasi additive), lalu Frontend. Frontend lama tetap berfungsi dengan backend baru (field tambahan diabaikan).

### Analytics & Tracking

#### Events to Track

_Tidak tercantum di dokumen sumber._ Di tahap MVP, keberhasilan diukur lewat penilaian manusia, bukan views atau analitik pemakaian.

| Event Name | Trigger | Properties | Purpose |
| ---------- | ------- | ---------- | ------- |
| —          | —       | —          | —       |

---

## Go-to-Market Strategy

Dokumen sumber tidak memuat strategi go-to-market. Aplikasi dijalankan oleh pemilik di komputernya sendiri.

### Launch Plan

- **Beta/Alpha Testing:** Pengujian dengan set uji minimal 10 video nyata dan satu orang yang belum pernah melihat proyek ini menjalankan aplikasi dari README (lihat Definition of Done). Jadwal dan kriteria peserta lain: _tidak tercantum_.
- **Phased Rollout:** _Tidak tercantum._
- **Launch Date:** _Tidak tercantum._
- **Launch Channels:** _Tidak tercantum._

### Marketing & Positioning

- **Value Proposition:** _Tidak tercantum sebagai pernyataan resmi._ Dari dokumen sumber: potong video panjang menjadi klip pendek berpotensi viral tanpa menonton ulang berjam-jam rekaman.
- **Key Messages:** _Tidak tercantum._
- **Marketing Channels:** _Tidak tercantum._

### Sales Enablement (if B2B)

_Tidak berlaku / tidak tercantum di dokumen sumber._

### Support & Documentation

- **User Documentation:** README yang cukup untuk dijalankan oleh orang yang belum pernah melihat proyek ini; setiap variabel yang dibaca `config.py` terdokumentasi beserta nilai bawaannya (US-20.2).
- **Support Team Training:** _Tidak tercantum._
- **FAQ:** _Tidak tercantum._

---

## Dependencies & Risks

### Dependencies

Status mengikuti bagian “Status verifikasi saat ini” di dokumen sumber.

| Dependency            | Owner              | Status                                                                                                                                  | Impact if Delayed                                      | Mitigation                                      |
| --------------------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Whisper (transkripsi) | _Tidak dinyatakan_ | Jalur upload → faster-whisper berhasil pada E2E manual 2 Desember 2026; kualitas pada set 10 video nyata belum diukur.                   | _Tidak dinyatakan_                                     | Uji pada set 10 video nyata (rencana pengujian) |
| yt-dlp (unduhan link) | _Tidak dinyatakan_ | Belum terverifikasi; pengujian URL ditunda sampai alur frontend siap.                                                                   | _Tidak dinyatakan_                                     | Uji manual (US-02.1, US-02.4)                   |
| Cloudflare Workers AI  | _Tidak dinyatakan_ | Dipakai lewat HTTPS API dan diuji otomatis dengan klien HTTP dimock. Kualitas pilihan klip pada set uji manusia belum diverifikasi. | _Tidak dinyatakan_                                     | Uji manual (US-10.2) dan penilaian manusia      |
| ffmpeg / ffprobe      | _Tidak dinyatakan_ | Sudah diuji; render 9:16 diverifikasi E2E, sedangkan 16:9 dan 1:1 dicakup test integrasi dengan video sintetis. Smart reframe (pad, static/tracked crop, blur-fill, multi-shot, short-circuit rasio sama) dicakup 9 test integrasi ffmpeg pada 25 Desember 2026. | _Tidak dinyatakan_                                     | Pemeriksaan semi-otomatis ffprobe/ffmpeg        |
| README                | _Tidak dinyatakan_ | Diperbarui 2 Desember 2026; seluruh variabel NestJS dan `config.py` Worker terdokumentasi beserta nilai bawaannya.                       | Definition of Done butir 3 dan US-20.2 terpenuhi       | Jaga README tetap sinkron saat konfigurasi berubah |

### Status Verifikasi Saat Ini

**Sudah teruji:** E2E manual NestJS + Python Worker + PostgreSQL pada 2 Desember 2026 untuk alur upload → transkripsi faster-whisper → analisis Ollama `qwen2.5:3b` → render → selesai. Hasil: 1 klip, skor 9, durasi 30,7 detik, H.264/AAC 1080×1920, thumbnail dan ZIP tersedia, serta `source.*` terhapus. Setelah migrasi ke Cloudflare Workers AI, seluruh test otomatis lulus pada 20 Desember 2026: NestJS 66 test unit dan 29 test e2e, Worker 95 test, termasuk validasi input, antrean berurutan, callback internal, path safety, tiga rasio output, dan log konfigurasi startup Worker. Setelah penambahan smart reframe (25 Desember 2026), test otomatis lulus: NestJS 67 test unit dan 31 test e2e, Worker 145 test (termasuk 9 test integrasi ffmpeg untuk smart reframe dan model YuNet asli pada video sintetis tanpa wajah); frontend lolos `lint` dan `build`.

**Belum terverifikasi:**

- Kualitas visual smart reframe pada 10 video nyata (akurasi deteksi wajah, aturan hybrid per shot, sinkronisasi audio multi-shot, dan kenyamanan gerakan crop).
- Unduhan lewat link (yt-dlp) secara end-to-end; pengujian ditunda sampai alur frontend siap.
- Kualitas pilihan klip dengan Cloudflare Workers AI pada set 10 video nyata dan penilaian manusia.
- Batas upload dan durasi dengan file nyata di perangkat pengguna.
- Rasio 16:9 dan 1:1 dengan video nyata (saat ini dicakup test integrasi video sintetis).
- Semua metrik pada _Success Metrics (Detailed)_, karena butuh video nyata dan penilaian manusia.
- Penghapusan manual Job lewat UI frontend (endpoint `DELETE /api/jobs/{id}` sudah tercakup test otomatis NestJS).

### Risks & Mitigation

Probabilitas, dampak, dan pemilik risiko tidak dinyatakan di dokumen sumber. Pengelompokan di bawah mengikuti penekanan dokumen sumber (“hambatan terbesar saat ini”) dan daftar “Celah yang diketahui”.

#### High Risk

1. **Transkripsi Whisper belum diverifikasi pada set 10 video nyata** (jalur upload berhasil pada E2E manual, tetapi kualitas dan ketahanan input nyata belum diukur; memengaruhi US-03.2, US-03.3, US-07, US-08, dan metrik kualitas potongan)
   - **Probability:** _Tidak dinyatakan_
   - **Impact:** _Tidak dinyatakan_
   - **Mitigation:** Uji manual pada set 10 video nyata. Model Whisper bisa dinaikkan (medium atau large-v3) bila akurasi belum tercapai.
   - **Owner:** _Tidak dinyatakan_

#### Medium Risk

1. **Dokumentasi konfigurasi bisa melenceng lagi:** dokumentasi sudah diselaraskan pada 2 Desember 2026, tetapi variabel baru atau perubahan nilai bawaan dapat membuat README tidak lagi sesuai.
   - **Probability / Impact / Owner:** _Tidak dinyatakan_
   - **Mitigation:** Perbarui README setiap kali konfigurasi NestJS atau Worker berubah.
2. **Pertumbuhan disk tanpa pembersihan otomatis:** Job dan file hasil tidak dihapus otomatis, sehingga penggunaan disk terus bertambah.
   - **Probability / Impact / Owner:** _Tidak dinyatakan_
   - **Mitigation:** Pantau penggunaan disk secara operasional dan gunakan penghapusan manual (`DELETE /api/jobs/{id}`) untuk Job yang tidak diperlukan.
3. **Antrean in-memory tidak bertahan saat restart:** metadata job tetap ada di PostgreSQL, tetapi job queued/running dapat terhenti dan tidak otomatis dilanjutkan.
   - **Probability / Impact / Owner:** _Tidak dinyatakan_
   - **Mitigation:** Tetapkan kebijakan pemulihan job yang terputus; antrean persisten tetap di luar scope MVP.
4. **Belum diuji dengan masukan nyata secara lengkap:** unduhan yt-dlp (US-02.1) ditunda, kualitas Cloudflare Workers AI pada set 10 video belum diukur, dan pengukuran loudness (US-18.3) belum dilakukan; batas upload/durasi serta rasio 16:9 dan 1:1 dengan video nyata juga belum diuji.
   - **Probability / Impact / Owner:** _Tidak dinyatakan_
   - **Mitigation:** Uji manual dan semi-otomatis sesuai rencana pengujian, dimulai dari alur frontend.
5. **Ambang kualitas minimum belum ditetapkan:** karena jumlah klip kini ditentukan oleh ambang pada skor (AC-2.9), nilai ambang menentukan apakah klip lemah ikut keluar atau klip bagus terbuang. Nilai ini disetel dari uji pada video nyata, dan skor dari Cloudflare Workers AI belum terbukti terkalibrasi.
   - **Probability / Impact / Owner:** _Tidak dinyatakan_
   - **Mitigation:** Mulai dari ambang skor 7 dari 10, lalu tetapkan nilai final dari hasil uji pada set 10 video nyata dan penilaian manusia (“layak posting”); ambang dibuat dapat diatur lewat environment variable.
6. **Upscaling pada smart reframe 16:9 → 9:16:** crop penuh berasio target dari sumber 16:9 1080p hanya sekitar 608×1080 piksel lalu di-upscale ke 1080×1920 (sekitar 1,78×). Tanpa zoom tambahan, ketajaman dan potensi artefak perlu dinilai pada video nyata.
   - **Probability / Impact / Owner:** _Tidak dinyatakan_
   - **Mitigation:** Batasi ke crop-penuh tanpa zoom tambahan; nilai visual pada set 10 video nyata; mode `pad` tetap tersedia sebagai alternatif.
7. **Akurasi deteksi wajah smart reframe:** wajah dengan profil samping, backlight, masker, atau avatar/game dapat gagal terdeteksi (berdampak blur-fill), sedangkan poster/layar dapat menjadi false positive (berdampak crop yang wajar). Hasilnya dapat berbeda antarvideo.
   - **Probability / Impact / Owner:** _Tidak dinyatakan_
   - **Mitigation:** Threshold skor dan ukuran wajah minimum, aturan mayoritas per shot, fallback blur-fill yang menjaga konten utuh, dan penilaian manusia pada set 10 video nyata.

### Open Questions

- [x] Arsitektur worker: **diputuskan dan diimplementasikan.** Kontrak internal HTTP, autentikasi shared token `INTERNAL_API_TOKEN`, timeout dispatch/job, dan payload progress/error mengikuti implementasi (lihat _Technical Specifications_).
- [x] Restart recovery: **diputuskan.** Job berstatus queued/running saat NestJS atau Worker restart dibiarkan apa adanya dan tidak di-resume otomatis pada MVP. Metadata job tetap tersimpan di PostgreSQL.
- [x] Retensi data: **diputuskan.** Tidak ada TTL/penghapusan otomatis. `source.*` dihapus setelah render berhasil; Job gagal mempertahankan source; transcript, klip, dan thumbnail dipertahankan. Penghapusan manual tersedia melalui `DELETE /api/jobs/{id}` (lihat US-24).
- [x] AC-2.8 dan US-10.4: **diputuskan dan diimplementasikan.** Item tidak valid dibuang; bila seluruh respons tidak valid atau tidak ada item valid, Job error dengan pesan “Analisis AI gagal menghasilkan klip yang valid.” Tidak ada fallback heuristik.
- [x] Metrik “Nilai tambah LLM”: **diputuskan dan ditunda.** Pembanding heuristik dikeluarkan dari scope MVP sehingga metrik ini belum dapat diukur; kualitas pilihan sementara dinilai lewat metrik “Kualitas pilihan” oleh penilai manusia sampai pembanding non-heuristik ditetapkan.
- [x] Pemilihan bahasa ucapan dipertahankan sebagai kebutuhan P0 terpisah untuk transkripsi Whisper: auto (default), id, en. Sejak 30 Desember 2026 subtitle otomatis tersedia lewat preset `subtitlePreset` (US-28) dan memakai transkrip yang sama; Phase 1 hanya mendukung bahasa `id`/`en`, bahasa lain melewati subtitle. Pengganti metrik “Akurasi subtitle” untuk evaluasi transkrip belum ditetapkan; verifikasi visual set uji belum dilakukan.
- [x] Cakupan “tidak ada editor”: MVP tidak menyediakan editor video atau kontrol blur/crop/fill manual untuk pengguna; hanya memilih rasio aspek output 16:9, 9:16, atau 1:1, memilih mode framing otomatis (`smart`/`pad`/`blur`; `smart`/`pad` ditambahkan 25 Desember 2026, `blur` 1 Januari 2027), memilih template otomatis `none`/`title_card` (ditambahkan 27 Desember 2026), memilih preset subtitle otomatis `none`/`bold`/`clean`/`classic` (ditambahkan 30 Desember 2026), dan memotong klip otomatis.
- [x] Caption posting otomatis per klip: **diputuskan dan diimplementasikan (28 Desember 2026).** Caption dan hashtag Bahasa Indonesia dihasilkan pada panggilan LLM analisis yang sama (properti opsional di schema agar kegagalan caption tidak membatalkan klip), disimpan di `Clip.caption`/`Clip.hashtags`, dan dikembalikan API. Kredit `Sumber: <sourceUrl>` ditempel Worker untuk Job URL. UI hanya read-only/copy-only (“Salin caption” per klip dan “Salin semua caption” di header); tidak ada field form/opsi Job baru, editor teks, caption per platform, atau auto-upload media sosial. ZIP menyertakan `captions.txt`; Job lama tidak di-backfill (US-26). Captions/auto-upload medsos (selain caption posting + hashtag yang dapat disalin) tetap di luar scope MVP.
- [x] Template klip `title_card` + hook title AI: **diputuskan dan diimplementasikan (27 Desember 2026).** Opsi `clipTemplate` default `none`; saat `title_card`, LLM diminta menghasilkan `hook_title` per klip (Bahasa Indonesia, maks. 64 karakter, jujur sesuai klip, tanpa emoji/hashtag/kutip) di panggilan yang sama. Banner putih penuh selebar kanvas di atas (offset ±12% tinggi kanvas), teks hitam center, font bundled, maks. 3 baris, statis sepanjang klip; overlay dipasang setelah framing sehingga thumbnail ikut. Fallback `hook_title` → `title` → `Klip N`; hook tidak disimpan di DB/dikembalikan API; tidak ada ganti template setelah Job selesai (US-25).
- [x] Rasio sumber berbeda dari rasio output: **diputuskan dan diimplementasikan.** Mode `pad` (default API/DB) menskalakan frame agar muat lalu di-pad (letterbox); resolusi `9:16` 1080×1920 (bawaan), `16:9` 1920×1080, `1:1` 1080×1080. Sejak 25 Desember 2026, mode opsional `smart` (default form UI) memakai smart reframe hybrid per shot: crop statis/group, crop mengikuti subjek, atau blur-fill; tanpa zoom tambahan; kegagalan deteksi tidak menggagalkan Job. Sejak 1 Januari 2027 tersedia mode `blur` (blur-fill seluruh klip tanpa zoom, tanpa deteksi wajah/scene) (AC-3.2, US-05.5–05.8).
- [ ] Teks cerita dan prioritas US-10, US-11, dan US-18 tidak ada di dokumen User Stories. Perlu dilengkapi atau dikonfirmasi.
- [ ] Penomoran AC-2.7 tidak ada di dokumen sumber (melompat dari AC-2.6 ke AC-2.8). Apakah sengaja dihapus?
- [ ] Launch target, Product Manager, dan tim kontributor belum tercantum di dokumen sumber.
- [x] Nilai ambang kualitas minimum (AC-2.9): **diputuskan** mulai dari skor 7 dari 10 lewat `CLIP_MIN_SCORE`, dikalibrasi dari uji pada 10 video nyata. Nilai final menunggu hasil uji.
- [x] Perilaku bila tidak ada klip yang melewati ambang: **diputuskan** status error dengan pesan saran dan tombol “Coba lagi” (US-11.2); hasil 1 klip tetap sukses.
- [x] Urutan tampil klip: **diputuskan** terurut menurut skor menurun (US-07.3 diubah).
- [x] Nilai MAX_VIDEO_MINUTES dan MAX_UPLOAD_MB: **diputuskan** MAX_VIDEO_MINUTES mulai dari 60 menit, MAX_UPLOAD_MB dari ukuran file terbesar di set uji ditambah margin; keduanya dikalibrasi setelah uji waktu proses di perangkat pengguna.
- [x] Penghapusan manual Job: **diputuskan dan diimplementasikan (18 Desember 2026).** Pengguna dapat menghapus Job berstatus `queued`, `done`, atau `error` melalui `DELETE /api/jobs/{id}`. Penghapusan bersifat permanen (hard delete): direktori `data/jobs/<id>` dihapus terlebih dahulu, lalu baris Job beserta Clip-nya di PostgreSQL. Job `running` ditolak dengan 409 `JOB_NOT_DELETABLE`. Bila penghapusan direktori gagal, API mengembalikan 500 `JOB_DELETE_FAILED` dan metadata dipertahankan agar dapat dicoba lagi (US-24).
- [x] Preset subtitle otomatis (Phase 1): **diputuskan dan diimplementasikan (30 Desember 2026).** Opsi Job `subtitlePreset` `none`/`bold`/`clean`/`classic` (default API/DB `none`, default form UI `bold`) dipilih sekali saat membuat Job, disimpan di Job, dikembalikan API, dan dikirim ke Worker. Subtitle di-burn-in via ASS sementara + FFmpeg libass dalam proses encode yang sama memakai word timestamp Whisper; `none` tidak mengubah output. Gaya tiap preset tetap (tanpa editor teks/timing/posisi/font/warna), aman di dalam kanvas, bergeser ke atas CTA aktif, dan disembunyikan saat poster aktif; kegagalan subtitle menggagalkan Job. Phase 1 hanya bahasa `id`/`en`; bahasa lain dilewati dengan log warning. Tanpa backfill/re-render. Ditunda ke Phase 2: SRT sidecar, default/locking subtitle campaign, preset tambahan. Deploy Worker → migrasi/NestJS → frontend.
- [x] Campaign Kit reusable: **diputuskan dan diimplementasikan (29 Desember 2026).** Campaign disimpan di tabel `campaigns` dan dipilih opsional saat membuat Job (US-27, AC-2.11–2.13, AC-3.8–3.9, AC-4.9–4.12). Job menyimpan `campaignId` (FK `ON DELETE SET NULL`) + `campaignSnapshot` dan menyalin logo/poster ke direktori Job; edit/hapus campaign tidak mengubah Job lama dan Job lama tidak di-backfill. Brief campaign masuk sebagai konteks editorial berpenjaga di panggilan LLM yang sama; durasi campaign ketat tanpa toleransi (non-campaign tetap ±30%); hashtag wajib digabung deterministik di depan (total ≤10); overlay otomatis logo (pojok atas kiri/kanan menghindari wajah, default kanan), poster (full-frame 4 detik terakhir), CTA (bottom-center, 4 detik terakhir atau sepanjang klip), `hookMaxPercent` membatasi banner `title_card`; mode caption `template` mendukung `{hook}` dan mempertahankan baris baru/emoji; checklist posting hanya read-only + salin di Project Detail. Bukan editor overlay dan bukan otomasi posting/bio. Hal yang tetap manual/di luar scope: hook eksternal/premium footage, aturan “wajah dalam 10 detik pertama”, jaminan 100% patuh do & don't tanpa review manusia, auto-posting/auto-bio, placeholder selain `{hook}`, multi-sumber, re-render/backfill. Deploy Worker lebih dulu sebelum NestJS agar `options.campaign` tidak diabaikan Worker lama (`extra="ignore"`).
- [ ] Retry untuk input upload: karena `source.*` dihapus setelah render berhasil, tentukan apakah frontend mengirim ulang file atau Job baru menyimpan referensi ke sumber. Untuk MVP, retry adalah `POST /api/jobs` baru dengan input yang dikirim ulang.
- [ ] Pengujian end-to-end input URL (yt-dlp): ditunda sampai alur frontend siap; pastikan error link privat/404 menghasilkan status error yang aman.

---

## Timeline & Milestones

Dokumen sumber tidak memuat jadwal. Satu-satunya tahap yang tercantum adalah rencana pengujian.

### Development Phases

| Phase                    | Timeline          | Key Deliverables                                                                                                                                                                                                                                | Owner             |
| ------------------------ | ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| **Discovery**            | _Tidak tercantum_ | _Tidak tercantum_                                                                                                                                                                                                                               | _Tidak tercantum_ |
| **Design**               | _Tidak tercantum_ | _Tidak tercantum_                                                                                                                                                                                                                               | _Tidak tercantum_ |
| **Development Sprint 1** | _Tidak tercantum_ | _Tidak tercantum_                                                                                                                                                                                                                               | _Tidak tercantum_ |
| **Development Sprint 2** | _Tidak tercantum_ | _Tidak tercantum_                                                                                                                                                                                                                               | _Tidak tercantum_ |
| **QA & Testing**         | _Tidak tercantum_ | Rencana pengujian: (1) otomatiskan butir kategori pertama dengan pytest, lalu jalankan; (2) uji butir manual pada set 10 video nyata; (3) isi hasilnya di kolom Test result dan lampirkan log atau tangkapan layar di kolom Evidence pada tiket | _Tidak tercantum_ |
| **Beta Launch**          | _Tidak tercantum_ | _Tidak tercantum_                                                                                                                                                                                                                               | _Tidak tercantum_ |
| **Full Launch**          | _Tidak tercantum_ | _Tidak tercantum_                                                                                                                                                                                                                               | _Tidak tercantum_ |
| **Post-Launch**          | _Tidak tercantum_ | _Tidak tercantum_                                                                                                                                                                                                                               | _Tidak tercantum_ |

### Key Milestones

- **Semua user story punya acceptance criteria yang bisa diperiksa:** tercapai pada dokumen versi 23 Oktober 2026. Semua 23 user story kini punya minimal satu kriteria yang bisa diperiksa (60 butir), sehingga syarat tiket “setiap user story wajib punya acceptance criteria yang dapat diperiksa” terpenuhi. Hasil pengujian belum ada, jadi status Test result tetap **Not tested**.
- **Definition of Done MVP:** tanggal tidak tercantum (lihat subbagian _Definition of Done_).

---

## Resources & Team

### Core Team

- **Product Manager:** _Tidak tercantum_
- **Engineering Lead:** _Tidak tercantum_
- **Design Lead:** _Tidak tercantum_
- **QA Lead:** _Tidak tercantum_
- **Marketing Lead:** _Tidak tercantum_

Peran pengguna yang tercantum: Kreator dan Pemilik (developer yang menjalankan dan merawat aplikasi).

### Budget (if applicable)

_Tidak tercantum di dokumen sumber._

---

## Post-Launch Plan

### Success Criteria Check-in Schedule

- **Week 1:** _Tidak tercantum_
- **Week 4:** _Tidak tercantum_
- **Week 12:** _Tidak tercantum_

### Iteration Plan

- **Feedback Collection:** _Tidak tercantum._ Di tahap MVP keberhasilan diukur lewat penilaian manusia.
- **Update Cadence:** _Tidak tercantum._
- **Sunset Plan:** _Tidak tercantum._

### Learning Goals

- Validasi sebenarnya baru terjadi kalau klip diposting dan performanya dicatat. Metrik lanjutan yang disarankan: persentase klip yang melebihi rata-rata views akun.
- Kalibrasi target kecepatan setelah diukur di perangkat pengguna.
- Skor “potensi viral” adalah penilaian AI, bukan prediksi jumlah penonton.

---

## Appendix

### References

- User Stories MVP: Viral Clipper (versi 23 Oktober 2026)
- Acceptance Criteria dan Kriteria Keberhasilan MVP: Viral Clipper (versi 23 Oktober 2026)
- PRD_TEMPLATE.md (struktur dokumen ini)
- Riset pengguna, analisis kompetitor, dokumen desain teknis, dan file desain: _tidak tercantum_

### Cakupan Pengujian Terhadap User Story

Tanda **†** menandai butir yang terdampak penyesuaian scope MVP (preset subtitle otomatis US-28, tanpa fallback heuristik, atau tanpa input jumlah klip).

| Cara uji                                      | Cerita                                                                                                | Catatan                                                                                              |
| --------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Otomatis dengan test backend (Whisper ditiru) | US-01, 02.2, 02.3, 03.1, 04†, 05.4, 05.5, 06.2†, 06.3†, 10.1†, 10.3, 10.4†, 12, 13.2, 15.2, 16, 17, 19, 21, 22, 23, 24, 25.1, 25.3, 25.4, 25.5, 26.1–26.4, 26.7, 27.1–27.7, 27.9, 27.10, 27.12, 28.1, 28.4, 28.5, 28.6, 28.7 | Gunakan test/e2e NestJS, test Prisma/PostgreSQL, mock Python Worker, video sintetis dari ffmpeg, dan test `GET /health` Worker. Termasuk unit/e2e campaign CRUD, validasi DTO, snapshot & salinan aset, error `CAMPAIGN_NOT_FOUND`/`CAMPAIGN_ASSET_UNAVAILABLE`, unit test Worker untuk brief, durasi ketat, hashtag, caption template, timing overlay, serta test subtitle Worker (preset, ASS/escaping, margin aman, pergeseran CTA, cutoff poster, skip bahasa tak didukung, cleanup file sementara). |
| Semi-otomatis (ffprobe atau ffmpeg)           | US-05.1 sampai 05.3, 05.7, 06.1†, 06.2†, 18.1, 18.3, 25.2, 27.7, 27.8, 28.2, 28.3                                                        | Skrip memeriksa file hasil render; US-05.7, US-25.2, US-27.7, US-27.8, US-28.2, dan US-28.3 juga membutuhkan penilaian visual manusia untuk aturan banner/subtitle/hybrid smart reframe/posisi logo/poster/CTA. Test integrasi ffmpeg Worker mencakup render kampanye dengan overlay dan burn-in subtitle (pixel subtitle, pergeseran sorotan kata aktif, pergeseran di atas CTA, poster menyembunyikan subtitle, cleanup ASS sementara). |
| Manual (penilaian manusia atau video nyata)   | US-02.1, 02.4, 03.2 sampai 03.4, 05.6, 07, 08, 09.1, 10.2, 11, 14, 18.2†, 20, 26.5, 26.6, 27.1, 27.8, 27.11, 28.8                 | Butuh Whisper, yt-dlp, Cloudflare Workers AI, atau mata manusia. US-26.6, US-27.1/27.11, dan US-28.8 juga dicek di browser/form (form campaign, pemilihan campaign, bagian Subtitle di Pre-processing, kartu campaign + checklist read-only, salin caption/checklist, fallback clipboard, dan layout responsif). Penilaian visual subtitle pada video Indonesia/Inggris dengan tiap preset belum dilakukan. |

### Changelog

Keputusan revisi UI versi 1.3 dicatat pada 25 Oktober 2026.

| Date             | Version | Changes                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Author            |
| ---------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| 23 Oktober 2026  | 1.0     | Initial draft: disusun dari dokumen User Stories dan Acceptance Criteria (versi 23 Oktober 2026) dengan penyesuaian scope MVP: tanpa subtitle, tanpa editor, pemrosesan hanya lewat LLM lokal                                                                                                                                                                                                                                                            | _Tidak tercantum_ |
| 25 Oktober 2026  | 1.1     | Keputusan scope MVP: tanpa input jumlah klip dan tanpa batas jumlah klip. AC-2.2, US-04.1 (bagian jumlah), US-04.2, dan parameter `clips` ditandai di luar scope; ditambahkan AC-2.9 (ambang kualitas minimum); metrik Kualitas pilihan menjadi 5 klip berskor tertinggi; ditambahkan risiko dan open questions terkait                                                                                                                                  | _Tidak tercantum_ |
| 25 Oktober 2026  | 1.2     | Menetapkan keputusan lanjutan: ambang kualitas awal skor 7 dari 10 (AC-2.9), hasil 0 klip menjadi error dengan pesan saran (US-11.2, US-07.1), urutan tampil menurut skor menurun (US-07.3), MAX_VIDEO_MINUTES awal 60 menit dan MAX_UPLOAD_MB dari file terbesar di set uji ditambah margin                                                                                                                                                             | _Tidak tercantum_ |
| 25 Oktober 2026  | 1.3     | Sinkronisasi UI: preset durasi lewat select; progres persentase saja; hapus chip status UI; skor >8 lime dan ≤8 putih; error/no-clips pada frame baru; ukuran file pada frame upload; area drag-and-drop awal dikonfirmasi tersedia.                                                                                                                                                                                                                     | Pemilik produk    |
| 25 Oktober 2026  | 1.4     | Menetapkan tiga preset durasi (15–30, 30–60 default, 60–90 detik); bahasa ucapan masuk P0 dengan auto default, id, en; state queued berupa variasi kartu proyek dengan badge Menunggu, tanpa halaman/nomor antrean/ETA.                                                                                                                                                                                                                                  | Pemilik produk    |
| 21 November 2026 | 1.5     | Memperbarui arsitektur implementasi: React frontend terpisah; NestJS sebagai API dan job manager; PostgreSQL + Prisma untuk metadata persisten; Python Worker terpisah untuk pipeline Whisper/Ollama/FFmpeg/yt-dlp; local filesystem untuk file; internal HTTP untuk komunikasi service; antrean in-memory tetap memproses satu job pada satu waktu. US-14.2 dan catatan restart disesuaikan; recovery job queued/running dicatat sebagai Open Question. | Pemilik produk    |
| 2 Desember 2026  | 1.6     | Menyelaraskan kontrak MVP dengan implementasi: request `sourceUrl`/`durationSeconds`/`language`/`aspectRatio`, respons 201 ber-envelope, format upload MP4/MOV/MKV/WEBM/M4V dan 415 untuk format lain, endpoint klip berbasis `clipId`, ZIP di `/api/jobs/{id}/download`, nama unduhan `clip-NN.mp4`, tanpa `/api/status` (hanya `GET /health` Worker), tanpa TTL/penghapusan otomatis, retry sebagai Job baru, kegagalan LLM total menjadi error, aspect ratio letterbox 9:16/16:9/1:1, dan batas pengaman 100 klip. Status verifikasi, risiko, dan open questions diperbarui. | Pemilik produk    |
| 18 Desember 2026 | 1.7     | Menambahkan penghapusan proyek manual ke scope MVP: `DELETE /api/jobs/{id}` dengan hard delete Job + Clip + direktori `data/jobs/<id>`, respons 200 envelope `{ id }`, 404 untuk Job tidak ada/id tidak valid, 409 `JOB_NOT_DELETABLE` saat Job `running`, dan 500 `JOB_DELETE_FAILED` dengan metadata dipertahankan bila direktori gagal dihapus. Menambahkan US-24 beserta dialog konfirmasi di My Projects/Project Detail, tombol nonaktif saat `running`, dan pembaruan catatan retensi/open question. | Pemilik produk    |
| 20 Desember 2026 | 1.8     | Menyelaraskan PRD dengan `ARCHITECTURE.md` decision #15: analisis AI via Cloudflare Workers AI (transkrip dikirim ke Cloudflare), hapus `LLM_BACKEND`/`OLLAMA_*`/`LLM_NUM_CTX`, tambah `CLOUDFLARE_ACCOUNT_ID`/`CLOUDFLARE_API_TOKEN`/`CLOUDFLARE_MODEL`/`LLM_TIMEOUT_SECONDS` (bawaan 120), `WORKER_JOB_TIMEOUT_MS` bawaan 7200000, label engine `Cloudflare <model>`, metrik “Nilai tambah LLM” ditunda, status verifikasi dan risiko diperbarui. | Pemilik produk    |
| 25 Desember 2026 | 1.9     | Menambahkan smart reframe otomatis sebagai opsi framing (AC-3.2, US-05.5–05.7): `framingMode` `pad` (default API/DB) atau `smart` (hybrid per shot: static/group crop, subject-follow crop tanpa zoom tambahan, blur-fill; fallback tanpa menggagalkan Job; default form UI). Merevisi Non-Goals face tracking, menambah field Job `framingMode`, opsi request/response API, env Worker `REFRAME_SAMPLE_FPS` dan `REFRAME_FACE_MODEL_PATH`, komponen pipeline OpenCV YuNet, risiko upscaling/akurasi deteksi, dan status verifikasi. | Pemilik produk    |
| 27 Desember 2026 | 2.0     | Menambahkan template klip `title_card` dan hook title AI (US-25): opsi Job `clipTemplate` `none` (default) atau `title_card`, banner putih full width di atas dengan teks hitam center maks. 3 baris dan font bundled, hook `hook_title` kondisional dari LLM yang hanya tampil di video (tidak disimpan/dikembalikan API), fallback `hook_title` → `title` → `Klip N`, thumbnail ikut ber-banner, dan tidak ada ganti template setelah Job selesai. Memperbarui scope note, Non-Goals, data model, kontrak API/dispatch, technical constraints, open questions, dan cakupan pengujian. | Pemilik produk    |
| 28 Desember 2026 | 2.1     | Menambahkan caption posting otomatis dan hashtag per klip (US-26, AC-2.10, AC-3.7, AC-4.8): caption Bahasa Indonesia + hashtag dari panggilan LLM analisis yang sama (properti opsional di schema, fallback `null`/`[]`), kredit `Sumber: <sourceUrl>` untuk Job URL, disimpan di `Clip.caption`/`Clip.hashtags`, dikembalikan di API klip, ditampilkan read-only/copy-only di Project Detail (“Salin caption”, “Salin semua caption”), dan disertakan sebagai `captions.txt` di ZIP. Tanpa field form/opsi Job baru, tanpa editor teks, tanpa backfill Job lama; memperbarui scope note, Non-Goals, use case, data model, API, technical constraints, open questions, dan cakupan pengujian. | Pemilik produk    |
| 29 Desember 2026 | 2.2     | Menambahkan Campaign Kit reusable (US-27, AC-2.11–2.13, AC-3.8–3.9, AC-4.9–4.12): tabel `campaigns` + CRUD `/api/campaigns` + aset logo/poster; `campaignId` opsional di `POST /api/jobs`; Job menyimpan snapshot campaign dan salinan aset; brief masuk panggilan LLM analisis yang sama; durasi ketat tanpa toleransi; hashtag wajib digabung deterministik; overlay logo/poster/CTA + `hookMaxPercent`; caption mode `template` dengan `{hook}`; kartu ringkasan + checklist posting read-only di Project Detail; halaman Campaigns dan pilihan campaign di Pre-processing. Job lama/non-campaign tetap seperti v1.3.0. Memperbarui scope note, Non-Goals, data model, API, technical constraints, urutan deploy (Worker dulu), open questions, dan cakupan pengujian. | Pemilik produk    |
| 30 Desember 2026 | 2.3     | Menambahkan preset subtitle otomatis Phase 1 (US-28, AC-3.3, AC-3.10): opsi Job `subtitlePreset` `none` (default API/DB), `bold` (default form UI), `clean`, `classic`; burn-in ASS sementara + FFmpeg libass pada encode yang sama memakai word timestamp Whisper; style per preset, safe area bottom-center, urutan layer base → subtitle → title card → logo → poster → CTA, subtitle bergeser di atas CTA aktif dan disembunyikan saat poster; kegagalan subtitle menggagalkan Job; Phase 1 bahasa `id`/`en` (bahasa lain dilewati dengan log warning). Memperbarui scope note, Non-Goals, US-06/US-18.2, data model, API, technical constraints, urutan deploy Worker → migrasi/NestJS → frontend, open questions, dan cakupan pengujian. SRT sidecar, default/locking subtitle campaign, dan preset tambahan ditunda ke Phase 2. | Pemilik produk    |
| 1 Januari 2027   | 2.4     | Menambahkan mode framing `blur` (US-05.8, AC-3.2): opsi Job `framingMode` `blur` di API/form/DB; seluruh klip memakai blur-fill (frame sumber utuh tanpa zoom/crop konten di atas latar blur dari video yang sama) tanpa deteksi wajah/scene. Memperbarui scope note, data model, kontrak API/dispatch, US-05, dan urutan deploy Worker → migrasi/NestJS → frontend. | Pemilik produk    |
| 1 Januari 2027   | 2.5     | Thumbnail dan judul video sumber di halaman Processing: Worker mengambil judul asli + thumbnail video (best-effort, tidak menggagalkan Job) pada `prepare` untuk Job URL dan mengekstrak frame sumber untuk Job upload ke `source-thumbnail.jpg`, lalu melaporkannya lewat callback `/progress` (`title`, `thumbnailPath`); NestJS mengisi `Job.title` awal dari nama file asli untuk upload dan tidak menimpa judul yang sudah ada saat `complete`; thumbnail Job memakai thumbnail sumber selama proses lalu diganti frame klip saat selesai; `GET /api/jobs/{id}/thumbnail` memakai `Cache-Control: no-cache`; kartu Processing menampilkan thumbnail (fallback gradient) dan judul tersebut. Urutan deploy NestJS → Worker → frontend. | Pemilik produk    |
| 1 Januari 2027   | 2.6     | Thumbnail dan judul video sumber di kartu halaman Pre-processing: untuk upload memakai pratinjau video dan nama file tanpa ekstensi; untuk URL frontend memanggil `POST /api/jobs/source-preview` (best-effort, tanpa membuat Job/menulis file) yang diteruskan NestJS ke Worker `POST /internal/source-preview` untuk mengambil judul asli dan data URL thumbnail JPEG, dengan fallback ke judul turunan dan kotak gradient. Urutan deploy NestJS → Worker → frontend; saat NestJS baru dengan Worker lama, endpoint pratinjau mengembalikan `null` dan UI tetap memakai fallback. | Pemilik produk    |

### Stakeholder Approvals

- [ ] Engineering Lead - _[Nama]_ - _[Tanggal]_
- [ ] Design Lead - _[Nama]_ - _[Tanggal]_
- [ ] Marketing Lead - _[Nama]_ - _[Tanggal]_
- [ ] Executive Sponsor - _[Nama]_ - _[Tanggal]_
