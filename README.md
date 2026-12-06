# 🎬 KAL Motion & 2.5D Lyric Video Skill

> **Created by Kinginul & Team — [KAL-Agent AI](https://github.com/KAL-AGENT)**  
> Skill AI terprogram untuk bikin **2.5D Spatial Camera-Swipe Motion Graphics**, **Kinetic Typography**, dan **Beat-Synced Lyric Videos** pakai **Remotion** (React + TypeScript + CSS 3D `perspective` + `@remotion/motion-blur` + `@remotion/media-utils`).

Dirancang supaya AI **nggak cuma bikin slide teks 2D datar yang ngebosenin**, tapi juga **nggak nyasar bikin 3D modeling WebGL kaku/berat** kecuali memang diminta. Fokus utamanya adalah gaya **After Effects / Alight Motion 2.5D Camera Swipe**: tipografi 2D bersih, paralaks kedalaman Z, perpindahan antar-zona/tempat (*multi-zone travel*), dan sinkronisasi kata presisi.

---

## 📦 Isi Repository / ZIP

```text
kal-motion-lyric-skill/
├── README.md
├── SKILL.md                          # Instruksi utama skill (dibaca otomatis oleh agent)
└── references/
    ├── camera-swipe-25d.md           # Pola 2.5D camera whip-swipe, Z-dive & multi-zone travel
    ├── remotion-patterns.md          # LRC parser, Whisper word-timestamps & multi-band audio FFT
    └── three-3d-patterns.md          # Mode opsional WebGL Three.js (hanya jika diminta eksplisit)
```

---

## 🛠️ Cara Pakai di Berbagai Platform AI

### 1. Google Antigravity
Copy folder ini ke direktori global skill Antigravity sebagai `motion-lyric-video`:
- **Windows:** `C:\Users\<USER>\.gemini\config\skills\motion-lyric-video\`
- **macOS / Linux:** `~/.gemini/config/skills/motion-lyric-video/`

Atau taruh di workspace project: `<project>/.agents/skills/motion-lyric-video/`.

### 2. Claude (Claude Code / Claude Desktop / Claude Projects)
- **Claude Code:** Copy ke `~/.claude/skills/motion-lyric-video/` (atau `.claude/skills/motion-lyric-video/` di repo).
- **Claude Projects (Web/Desktop):** Upload `SKILL.md` dan semua file di `references/` ke **Project Knowledge**, lalu tambahkan instruksi singkat di *Custom Instructions*: *"Ikuti workflow di `SKILL.md` dan baca file di `references/` saat membuat motion graphic / lyric video."*

### 3. ChatGPT (Projects / Custom GPT / Codex CLI)
- **Codex CLI:** Taruh di `~/.codex/skills/motion-lyric-video/` (atau referensikan di `AGENTS.md`).
- **ChatGPT Projects / Custom GPT:** Upload `SKILL.md` + `references/*.md` ke **Knowledge Files**, lalu minta ChatGPT generate kode Remotion atau jalankan di environment lokal yang punya Node.js.

### Syarat Environment Lokal (untuk Render MP4)
- **Node.js** (`>= 20`) + `npm`
- **Python + `faster-whisper`** *(opsional tapi sangat disarankan kalau cuma punya `.mp3` tanpa `.lrc` presisi)*
- **GPU (opsional, direkomendasikan):** Remotion mendukung render cepat pakai `--gl=angle --hardware-acceleration=if-possible` (pastikan **tanpa** `--crf`).

---

## 🚀 Kegunaan Lain Selain Video Lirik Lagu

Walaupun namanya `motion-lyric-video`, mesin 2.5D camera-swipe ini bisa dipakai untuk banyak hal lain:
- **Reels / TikTok / Shorts Promo (9:16):** Video promosi produk, fitur aplikasi, atau pengumuman event dengan teks kinetik cepat.
- **YouTube Intro & Outro:** Opening/closing channel dengan animasi swipe tipografi + logo watermark.
- **Podcast & Quote Audiogram:** Potongan audio podcast/ceramah dengan kata kunci yang muncul sinkron sesuai suara.
- **Music Visualizer / Teaser Lagu:** Preview 15–60 detik buat rilis lagu dengan audio-reactive bass/mid/high.
- **Developer & SaaS Showcase:** Video demo changelog, fitur UI, atau pitch deck bergerak tanpa perlu ngedit manual di After Effects.

---

## 💀 Fakta Pahit (Baca Sebelum Kecewa!)

Biar nggak salah ekspektasi: **skill ini bukan tombol ajaib 1x prompt langsung jadi video sekelas editor manusia tanpa revisi.**

1. **AI tetap butuh lu jadi "Art Director":** Kalau lu cuma bilang *"bikinin video lirik lagu X"*, AI bakal pakai template aman yang kadang terasa datar atau kameranya cuma muter di tempat yang sama.
2. **Timing & Vokal Panjang Sering Meleset di Percobaan Pertama:** Ekstraksi AI (`faster-whisper`) kadang salah dengar lirik rap/slang, kepanjangan nahan kata, atau ada kata yang kelewat di tengah beat cepat. **Lu wajib cek hasil still/preview video dan koreksi AI-nya.**
3. **Makin detail arahan & revisi lu, makin gila hasilnya:** Video yang keren hampir selalu lahir dari **3–5 kali prompt iterasi** (minta AI bikin plan + nanya dulu -> cek visual -> koreksi kamera biar pindah tempat -> koreksi timing & efek spesifik per bait).

---

## 💡 Contoh Prompt yang Terbukti Bikin Hasilnya Bagus

### Tahap 1 — Suruh AI Planning & Bertanya Dulu (Jangan Langsung Ngoding)
> *"Gunakan skill `motion-lyric-video` gaya 2.5D. Lagu ada di `D:\musik\lagu.mp3` (potong 0:00 sampai 1:03). Sebelum mulai ngoding, tanyakan aku beberapa pertanyaan pakai multiple-choice soal rasio layar, konsep suasana/emosi lagu, gaya transisi antar bait, dan bikin plan dulu."*

### Tahap 2 — Koreksi Kalau Kamera Masih Terasa "Situ-Situ Aja"
> *"Bre, aku masih ngerasa awalnya kurang kerasa luas—kameranya kayak masih di tempat yang situ-situ aja. Jangan cuma atas-bawah-kiri-kanan-dalam, tapi bikin beneran **pindah tempat / beda zona** tiap bagian lagu dan sesuaikan suasananya sama emosi liriknya."*

### Tahap 3 — Koreksi Timing, Vokal Panjang, & Ide Kreatif Per Bait
> *"Teks panjangnya masih kurang pas: ada yang kelewat, ada yang kelamaan, ada yang nggak tepat sama suara penyanyi. Sekalian panjangin ngikutin nada penyanyinya (nggak usah nambahin huruf akhir aneh kalau nggak pas), tambahin lirik yang belum masuk, terus bikin konsep unik per bait—misalnya pas bagian lirik nyebut 'phone', teksnya muncul dari dalam layar HP 2.5D. Tanyain aku dulu kalau perlu opsi konsepnya."*

---

## 📄 Lisensi & Kredit

**Copyright © 2026 Kinginul & Team (KAL-Agent AI). All Rights Reserved.**

Skill ini boleh dipakai langsung untuk membuat video di AI assistant masing-masing, tetapi **tidak diizinkan** untuk memodifikasi, mendistribusikan ulang, atau mengklaim/menjual ulang sebagai karya pihak lain tanpa izin resmi dari **Kinginul / KAL-Agent AI**.
