# hapycby-skills

Koleksi skill untuk Muse dan Claude Code, versi hapycby. Dua kelompok skill:

1. **Skill animasi** (11 skill): bikin animasi untuk reels tanpa footage, dari grafik garis sampai voxel Minecraft. Diadaptasi dari [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) oleh Artem Novitckii (MIT).
2. **Skill hapycby** (6 skill): playbook kerja affiliate dan produk digital hapycby (Shopee Affiliate, Benable, ebook, SoundOn, Trakteer, Google Play Books).

## Skill animasi

| Skill | Hasil |
|---|---|
| `graph` | Grafik garis minimal, satu angka besar menghitung naik mengikuti ujung garis |
| `minimalistic-graphics` | Line art hitam-putih, satu titik naik tangga lalu mengorbit |
| `map-route` | Rute 3D di peta kota, kamera mengikuti, pin drop, ETA menghitung mundur |
| `breakdown` | Exploded view 3D, tiap bagian berlabel |
| `dan-koe` | Line art hitam-putih, satu titik tumbuh jadi pohon bercabang |
| `kurzgesagt` | Vektor datar ala Kurzgesagt, planet-planet tersusun rapi |
| `low-poly` | 3D low-poly gaya PS1, piksel chunky dan caption kuning |
| `minecraft` | Voxel blocky, bangunan tersusun blok demi blok |
| `stick-figure` | Reel explainer stick figure, lengkap dengan voiceover dan caption |
| `zach-d-films` | Reel explainer kartun 3D ala Zach D. Films |
| `zach-3d-films` | Sama seperti `zach-d-films`, nama dari reel-nya |

## Skill hapycby

| Skill | Hasil |
|---|---|
| `shopee_affiliate_ugc` | Riset penawaran Shopee Affiliate, video UGC, deskripsi 150 karakter, link affiliate asli |
| `benable_lists` | Bangun list affiliate Benable dengan foto produk asli |
| `ebook-affiliate-shopee-sales` | Playbook penjualan ebook dan affiliate Shopee |
| `soundon-nanomusic` | Paket 6 track SoundOn x nanoMUSIC |
| `trakteer_ebook_batch_upload` | Upload banyak ebook ke Trakteer dalam batch terverifikasi |
| `google_play_books_manual_entry` | Entri manual banyak buku ke Google Play Books |

## Instalasi

Butuh Linux atau macOS dengan **ffmpeg**, **Node.js 18+**, dan **Python 3.9+**.

```bash
git clone https://github.com/yogasfarhan/hapycby-skills.git ~/hapycby-skills
cd ~/hapycby-skills && bash kit/setup.sh
```

### Di Muse

Salin atau symlink folder skill yang dibutuhkan ke `~/workspace/custom-skills/`:

```bash
ln -s ~/hapycby-skills/skills/graph ~/workspace/custom-skills/graph
```

Lalu panggil lewat `muse.skill_search`, misal cari "line graph animation".

### Di Claude Code

```bash
./install.sh
```

Skill langsung muncul sebagai `/graph`, `/map-route`, dan seterusnya.

Voiceover gratis (Kokoro + Parakeet, sekitar 1 GB model) untuk `stick-figure` dan `zach-d-films`:

```bash
bash kit/setup.sh --voice
```

## Pakai

```bash
# Contoh cepat, dari folder kerja kamu:
/graph 0 to 100K followers in 9 months
/map-route home to the gym, 2.8 km, 9 minutes
/minecraft build a tiny cottage block by block
```

Skill cepat (`graph`, `minimalistic-graphics`, `map-route`, `breakdown`, `dan-koe`, `kurzgesagt`, `low-poly`, `minecraft`) bekerja dari satu file JSON spec, lalu `build.py` me-render MP4 1080x1920 30 fps plus contact sheet dengan safe area Instagram.

## Atribusi

- Skill animasi dan `kit/` oleh [Artem Novitckii](https://novitckii.com), lisensi MIT. Lihat `LICENSE`.
- Skill hapycby oleh Yogas Mohammad Farhan (hapycby), lisensi MIT.
- Kredit teknologi: [HyperFrames](https://github.com/heygen-com/hyperframes) (render), [three.js](https://threejs.org) (3D), [GSAP](https://gsap.com) (animasi 2D), [Playwright](https://playwright.dev) (headless Chrome). Voice gratis dari [Kokoro](https://github.com/thewh1teagle/kokoro-onnx) dan word timings dari [Parakeet](https://github.com/k2-fsa/sherpa-onnx).

## Catatan (versi hapycby)

- `kit/anim.py` memakai HyperFrames **0.10.10** (bukan 0.8.34 bawaan upstream yang gagal di VM ini), dan otomatis mengarahkan temp render ke `.hf-tmp` di root repo plus cache browser ke `/opt/hyperframes-cache`.
- Simpan file spec di dalam repo atau home, **bukan di `/tmp`** (di VM ini `/tmp` hanya tmpfs 512 MB dan HyperFrames menolak render di sana).
- Cache browser di `/opt` hilang bila VM diganti; sesudah itu jalankan sekali `hyperframes browser ensure` sebelum render pertama.
