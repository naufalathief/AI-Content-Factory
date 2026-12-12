# AI Content Factory

Pipeline Python yang membuat **video pendek vertikal 1080x1920** (YouTube Shorts,
TikTok, Reels) secara otomatis hanya dari sebuah topik. Cukup masukkan topik,
lalu pipeline menulis naskah, membuat suara narasi, gambar, subtitle, merender
video, dan menyiapkan judul, deskripsi, serta tag untuk diunggah.

Contoh: topik `"Why the Moon is drifting away"` menghasilkan
`storage/videos/1_final.mp4` (30 fps, 10–60 detik, subtitle sudah tertanam)
dan `storage/metadata/1.json`.

## Urutan tahap pipeline

| # | Tahap (`--from`) | Apa yang dilakukan | Hasil di `storage/` |
|---|---|---|---|
| 1 | `script` | Gemini menulis naskah dalam format JSON yang dibatasi skema | `scripts/{id}.json` |
| 2 | `voice` | edge-tts membuat narasi beserta waktu tiap kata | `voices/{id}.mp3`, `voices/{id}.words.json` |
| 3 | `image` | Gemini Image membuat gambar 9:16 per adegan, dengan cadangan Pollinations dan cache | `images/{id}/`, `cache/images/` |
| 4 | `subtitle` | SRT disusun dari waktu tiap kata (Whisper hanya sebagai cadangan) | `subtitles/{id}.srt` |
| 5 | `timeline` | Gambar disinkronkan dengan kalimat yang sedang diucapkan | `timeline/{id}.json` |
| 6 | `video` | Remotion merender video dengan gerakan Ken Burns dan crossfade | `videos/{id}.mp4` |
| 7 | `final` | FFmpeg menanamkan (burn) subtitle ke video | `videos/{id}_final.mp4` |
| 8 | `metadata` | Gemini membuat judul, deskripsi, dan tag YouTube | `metadata/{id}.json` |
| 9 | QC | ffprobe memeriksa 1080x1920, 30 fps, durasi 10–60 detik, dan video menutupi seluruh narasi | (hanya laporan di terminal) |

Status topik di database ikut berubah seiring tahap: `draft` → `scripted` →
`voiced` → `images_generated` → `rendered` → `completed` → `qc_passed`.

## Kebutuhan

- Python 3.12 atau lebih baru
- Docker dan Docker Compose (untuk PostgreSQL dan container renderer Remotion)
- FFmpeg dan ffprobe
- API key Gemini ([Google AI Studio](https://aistudio.google.com/apikey))
- Opsional: Node.js, bila ingin merender tanpa Docker (`RENDER_MODE=local`)

## Setup

```bash
git clone https://github.com/naufalathief/AI-Content-Factory.git
cd AI-Content-Factory
git checkout content-factory

# 1. Konfigurasi
cp .env.example .env            # isi GEMINI_API_KEY

# 2. Database PostgreSQL dan renderer
docker compose up -d
docker compose exec renderer npm ci

# 3. Lingkungan Python
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# 4. Buat tabel database
python -m scripts.init_db
```

**FFmpeg.** FFmpeg harus ada di PATH. Di Windows, Anda juga bisa menaruh
`ffmpeg.exe` dan `ffprobe.exe` di `tools/ffmpeg/` (diabaikan git) atau mengisi
`FFMPEG_PATH` dan `FFPROBE_PATH` di `.env`.

**Whisper (opsional).** `pip install -r requirements-whisper.txt` hanya
diperlukan untuk membuat subtitle dari audio yang tidak punya waktu kata dari
edge-tts.

**Tanpa Docker untuk render.** Isi `RENDER_MODE=local` di `.env`, lalu jalankan
`npm ci` di folder `renderer/`. PostgreSQL tetap diperlukan.

## Menjalankan pipeline dari awal

```bash
# 1. Tambahkan topik. Perintah ini mencetak ID video.
python -m scripts.add_topic "Why the Moon is drifting away"

# 2. Jalankan seluruh pipeline untuk ID tersebut
python -m scripts.pipeline 1
```

Hasil akhir ada di `storage/videos/1_final.mp4` dan `storage/metadata/1.json`.
Pipeline gagal dengan exit code 1 bila QC tidak lolos.

Pipeline bisa dilanjutkan kapan saja. Tahap yang hasilnya sudah ada akan
dilewati (`SKIP`):

```bash
python -m scripts.pipeline 1                  # lanjutkan, lewati tahap yang sudah selesai
python -m scripts.pipeline 1 --from image     # ulangi gambar dan semua tahap setelahnya
python -m scripts.pipeline 1 --force          # ulangi semua tahap
```

### Perintah lain

| Perintah | Kegunaan |
|---|---|
| `python -m scripts.list_topics` | Daftar semua topik beserta ID dan status |
| `python -m scripts.delete_topic 1` | Hapus topik dari database |
| `python -m scripts.generate_script 1` | Jalankan satu tahap saja (juga `generate_voice`, `generate_images`, `generate_subtitle`, `generate_video`, `generate_final_video`, `generate_metadata`, `qc`) |
| `python -m scripts.check_image_model` | Cek bahwa model gambar Gemini bisa diakses |

## Konfigurasi `.env`

Hanya `GEMINI_API_KEY` dan `DATABASE_URL` yang wajib. Semua nilai lain punya
default di `app/settings.py`.

| Variabel | Default | Keterangan |
|---|---|---|
| `CONTENT_LANGUAGE`, `WHISPER_LANGUAGE` | `Native American English`, `en` | Bahasa narasi, subtitle, dan metadata (samakan) |
| `GEMINI_TEXT_MODEL` | `gemini-2.5-flash` | Model untuk naskah dan metadata |
| `GEMINI_IMAGE_MODEL` | `gemini-2.5-flash-image` | Model untuk gambar |
| `TTS_VOICE`, `TTS_RATE` | `en-US-AndrewMultilingualNeural`, `+0%` | Suara edge-tts |
| `IMAGE_STYLE` | `default` | `default`, `space`, `history`, `science`, atau `tech` |
| `IMAGE_PROVIDER` | `gemini` | `gemini` (otomatis pindah ke Pollinations saat kuota habis) atau `pollinations` |
| `POLLINATIONS_TOKEN` | kosong | Tanpa token, Pollinations gratis dibatasi 1 gambar per 45 detik |
| `RENDER_MODE` | `docker` | `docker` atau `local` |
| `VIDEO_TAIL_SECONDS` | `0.6` | Jeda setelah kata terakhir agar CTA tidak terpotong |
| `STORAGE_DIR` | `storage` | Lokasi semua hasil pipeline |

## Struktur folder

```
AI-Content-Factory/
├── app/
│   ├── settings.py          # Semua konfigurasi dan path storage
│   ├── database.py, db.py   # Koneksi SQLAlchemy ke PostgreSQL
│   ├── models.py            # Tabel videos (topik, status, path hasil)
│   ├── schemas.py           # Skema Pydantic untuk output Gemini
│   ├── image_styles.py      # Gaya prompt gambar per kategori
│   ├── ffmpeg.py, qc.py     # Lokasi FFmpeg/ffprobe dan pemeriksaan video
│   ├── providers/           # Klien Gemini (teks, gambar) dan Pollinations
│   ├── generators/          # Logika inti: naskah, suara, gambar, subtitle, metadata
│   ├── timeline/            # Penyusunan timeline dan gerakan Ken Burns
│   ├── renderer/            # Burn subtitle dengan FFmpeg
│   └── services/            # Satu service per tahap pipeline (dipanggil scripts/)
├── renderer/                # Proyek Remotion (React + TypeScript) dan Dockerfile
├── scripts/                 # Perintah CLI: pipeline, add_topic, generate_*, qc, ...
├── tests/                   # Unit test (generator, subtitle, timeline)
├── storage/                 # Semua hasil pipeline (diabaikan git, dibuat otomatis)
│   ├── scripts/             #   {id}.json        naskah
│   ├── voices/              #   {id}.mp3, {id}.words.json
│   ├── images/{id}/         #   gambar per adegan + metadata.json
│   ├── cache/images/        #   cache gambar agar tidak dibuat ulang
│   ├── subtitles/           #   {id}.srt
│   ├── timeline/            #   {id}.json
│   ├── videos/              #   {id}.mp4 dan {id}_final.mp4
│   └── metadata/            #   {id}.json        judul, deskripsi, tag
├── tools/ffmpeg/            # (Windows, opsional) ffmpeg.exe dan ffprobe.exe
├── docker-compose.yml       # PostgreSQL 17 + container renderer
├── requirements.txt
├── requirements-whisper.txt
└── .env.example
```

Folder `storage/`, `renderer/public/storage/`, dan `renderer/props/` berisi
hasil yang dibuat ulang oleh pipeline dan tidak di-commit.

## Test

```bash
pip install pytest
python -m pytest
cd renderer && npm run typecheck
```

## Status progress

Berdasarkan riwayat git di branch `content-factory`:

| Tanggal | Tonggak |
|---|---|
| 12 Jul 2026 | Sprint 0: PostgreSQL di Docker, SQLAlchemy, skema database |
| 12 Jul 2026 | Sprint 1: naskah Gemini, pipeline naskah, pipeline suara, pembersih subtitle |
| 12 Jul 2026 | Rilis **MVP v1.0** (tag `v1.0.0`) |
| 16 Jul 2026 | Checkpoint perbaikan generator subtitle |
| 22 Okt 2026 | Pipeline end-to-end berjalan dan tersinkron dengan narasi; file biner, media hasil, dan kode mati dibersihkan |
| 23 Okt 2026 | **MVP v1.1** (PR #1): perbaikan gaya gambar dan batas gratis Pollinations |
| 23 Okt 2026 | Opsi `IMAGE_PROVIDER` dan `RENDER_MODE`; Pollinations tidak menunggu sebelum request pertama |

Saat ini kesembilan tahap sudah terhubung dalam `scripts/pipeline.py`,
termasuk QC otomatis.

Hal yang belum ada: unggah otomatis ke YouTube atau platform lain, dan
pemrosesan banyak topik sekaligus (pipeline dijalankan per ID).
