# KPU Pontianak — Digital Signage (Scaffold)

Repository scaffold untuk aplikasi Digital Signage KPU Kota Pontianak.

Isi commit awal:
- frontend/ — Vite + React signage view + admin skeleton (TypeScript)
- backend/ — Node/Express adapter skeleton (JWT auth placeholders)
- canisters/ — Motoko canister scaffold untuk metadata
- scripts/ — setup Windows/WSL helpers
- docs/ — instruksi dasar

Quick start (Windows 11 / WSL2)
1. Instal prasyarat:
   - Node 18+, npm
   - Git
   - DFINITY SDK (dfx)
2. Clone repo:
   git clone https://github.com/kreasikoe99/digital-signage.git
   cd digital-signage
3. Mulai dfx lokal:
   dfx start --background
4. Deploy canister:
   dfx deploy
5. Install deps:
   npm install
   cd frontend && npm install
   cd ../backend && npm install
6. Jalankan:
   - Frontend dev (Vite): cd frontend && npm run dev
   - Backend: cd backend && npm run dev
7. Untuk signage full-screen, buka browser pada host Vite dan gunakan resolusi 1920×1080.

Env / Secrets (tambahkan ke GitHub Settings → Secrets):
- JWT_SECRET
- S3_PROVIDER, S3_ENDPOINT, S3_BUCKET, S3_ACCESS_KEY, S3_SECRET_KEY
- NODE_ENV

Dokumentasi & instruksi lengkap akan ditambahkan selanjutnya.