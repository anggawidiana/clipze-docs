# Clipze — Dokumentasi

Clipze mengubah satu video panjang (unggahan file atau URL publik) menjadi beberapa klip pendek siap posting, lengkap dengan caption, hashtag, subtitle, dan opsi Campaign Kit. Repositori ini (`clipze-docs`) adalah rumah untuk dokumen lintas repo: PRD dan peta dokumentasi. Kodenya sendiri berada di dua repositori terpisah.

| Repositori | Isi |
| --- | --- |
| [`clipze-be`](https://github.com/anggawidiana/clipze-be) | Backend: REST API & Job manager (NestJS + PostgreSQL/Prisma) dan Python Worker (pipeline media/AI) |
| [`clipze-fe`](https://github.com/anggawidiana/clipze-fe) | Frontend: aplikasi web React + Vite + TypeScript |
| `clipze-docs` (repo ini) | PRD, peta dokumentasi, catatan lintas repo |

## Pratinjau

![Project detail Clipze: klip hasil generate dengan subtitle, title card, caption, dan hashtag](https://raw.githubusercontent.com/anggawidiana/clipze-fe/master/docs/screenshots/project-detail.png)

## Peta dokumen

| Dokumen | Lokasi | Peran |
| --- | --- | --- |
| PRD | [`docs/prd.md`](docs/prd.md) | Sumber kebenaran scope produk: user story, acceptance criteria, batas MVP |
| Arsitektur backend + kontrak API publik | [`clipze-be/ARCHITECTURE.md`](https://github.com/anggawidiana/clipze-be/blob/master/ARCHITECTURE.md) | Arsitektur NestJS + Worker, data, endpoint publik, kontrak internal, urutan deploy |
| Cara menjalankan backend | [`clipze-be/README.md`](https://github.com/anggawidiana/clipze-be/blob/master/README.md) | Quickstart NestJS + Worker |
| Arsitektur frontend | [`clipze-fe/ARCHITECTURE.md`](https://github.com/anggawidiana/clipze-fe/blob/master/ARCHITECTURE.md) | Routing, fitur, state, integrasi API |
| Cara menjalankan frontend | [`clipze-fe/README.md`](https://github.com/anggawidiana/clipze-fe/blob/master/README.md) | Quickstart frontend |
| Aturan agent | `AGENTS.md` di masing-masing repo | Konvensi, command, batasan untuk coding agent |
| TODO | [`TODO.md`](TODO.md) | Catatan pekerjaan yang sedang berjalan |

## Prinsip dokumentasi

- Dokumen tinggal di repo pemilik kodenya; repo lain merujuk lewat link, bukan menyalin.
- PRD dan dokumen lintas repo tinggal di repo ini.
- Kontrak API publik dimiliki `clipze-be`; `clipze-fe` merujuk ke sana.
- Kalau ada dokumen yang bertentangan dengan PRD atau kode, buka issue/PR untuk menyelaraskannya.

## License

[MIT](LICENSE) © 2027 A.A.Angga Widiana Putra
