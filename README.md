# GENVORA-AI

Generator video pendek berbasis AI. Berikan topik atau kata kunci, lalu aplikasi
menyusun naskah, mencocokkan footage, membuat subtitle, dan menggabungkannya
menjadi video.

## Asal proyek dan kredit

GENVORA-AI adalah fork dari [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo)
karya Harry, yang dirilis dengan lisensi MIT. Proyek itu sendiri berbasis
MoneyPrinter karya FujiwaraChoki. Hak cipta kode asli tetap milik pembuat
aslinya (lihat `LICENSE`). Repo ini dikembangkan terpisah dan tidak mengikuti
pembaruan dari proyek asal.

## Fitur bawaan

- Banyak penyedia LLM untuk membuat naskah (OpenAI, Gemini, DeepSeek, Kimi/Moonshot, dan lainnya)
- Footage stok (Pexels, Pixabay, Coverr), footage lokal, serta sumber video dan gambar AI
- Suara lewat Edge TTS dan penyedia TTS lain, subtitle otomatis dengan faster-whisper
- WebUI Streamlit (14 bahasa), REST API (FastAPI), dan CLI
- Publikasi lewat Upload-Post

## Persyaratan

- Python 3.11 atau lebih baru
- GPU tidak wajib, tetapi mempercepat transkripsi dan pemrosesan video lokal
- Minimal 4 inti CPU dan RAM 4 GB; disarankan 8 GB RAM
- Di Windows, hindari path proyek yang mengandung spasi, karakter khusus, atau non-ASCII

## Menjalankan dari source

```shell
git clone git@github.com:yujeng000/GENVORA-AI.git
cd GENVORA-AI
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

Alternatif dengan [uv](https://docs.astral.sh/uv/): `uv sync --frozen`.

Jalankan WebUI dari folder utama proyek:

```shell
sh webui.sh        # Linux / macOS
.\webui.bat        # Windows
```

Buka http://127.0.0.1:8501. Agar perangkat lain di jaringan lokal bisa mengakses:
`MPT_WEBUI_HOST=0.0.0.0 sh webui.sh`.

Layanan API:

```shell
python main.py
```

Dokumentasi API ada di http://127.0.0.1:8080/docs. Mode CLI tersedia lewat `cli.py`.

## Docker

```shell
docker compose up
```

WebUI di http://127.0.0.1:8501 dan API di http://127.0.0.1:8080/docs.

## Konfigurasi

Saat pertama dijalankan, `config.toml` dibuat dari `config.example.toml`. Isi API
key (LLM, footage, TTS) di file itu atau lewat menu pengaturan WebUI.
`config.toml` sudah masuk `.gitignore`; jangan pernah meng-commit-nya.

## Lisensi

MIT. Lihat `LICENSE`.
