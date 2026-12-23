# autoclip

Web app untuk mengubah video panjang menjadi klip vertikal 9:16 bersubtitle, siap unggah ke platform video pendek.

Upload file video atau tempel link, autoclip membuat transkrip, memilih bagian-bagian terbaik, lalu me-render klip lengkap dengan subtitle yang terbakar di video (burned-in).

## Fitur

- Input dari upload file (MP4, MOV, MKV, WebM, M4V, AVI) atau URL video
- Transkrip otomatis dengan [faster-whisper](https://github.com/SYSTRAN/faster-whisper)
- Pemilihan klip otomatis berdasarkan isi transkrip (jumlah, durasi min/maks bisa diatur)
- Render klip 9:16 dengan subtitle via ffmpeg
- Antrean job satu per satu (transkrip + render itu berat), status job bisa dipantau dari UI
- Opsional: proteksi password untuk API dan file hasil
- File hasil dibersihkan otomatis setelah beberapa jam

## Tech stack

Python · Flask · faster-whisper · yt-dlp · ffmpeg · Gunicorn · Docker

## Menjalankan

Butuh Python 3 dan `ffmpeg` terpasang di sistem.

```bash
pip install -r requirements.txt
python app.py
```

Buka `http://localhost:8000`.

Atau dengan Docker:

```bash
docker build -t autoclip .
docker run -p 8000:8000 autoclip
```

## Konfigurasi (environment variable)

| Variabel | Default | Keterangan |
|---|---|---|
| `PORT` | `8000` | Port server |
| `APP_PASSWORD` | kosong | Jika diisi, API & file hasil butuh password ini |
| `WHISPER_MODEL` | `base` | Model faster-whisper yang dipakai |
| `MAX_UPLOAD_MB` | `500` | Batas ukuran upload |
| `DATA_DIR` | `/tmp/autoclip` | Folder kerja & hasil klip |
| `JOB_TTL_HOURS` | `6` | Umur file hasil sebelum dihapus |

Catatan: mengunduh dari link (mis. YouTube) bisa diblokir di server cloud; upload file langsung lebih andal.

## Lisensi

MIT
