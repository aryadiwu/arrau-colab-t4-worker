# Arrau Colab T4 GPU Worker

Worker GPU on-demand Google Colab (Tesla T4 15 GB VRAM) untuk generate gambar (`SDXL`, `SDXL-Turbo`, `FLUX.1-schnell`) dan video (`Wan 2.1 1.3B`, `LTX-Video` T2V/I2V) bagi asisten Arrau (BPVP Belitung).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aryadiwu/arrau-colab-t4-worker/blob/main/Arrau_Colab_T4_GPU_Worker.ipynb)

## Cara Pakai Cepat
1. Klik **Open in Colab** dengan akun Google mana saja (tidak perlu akun yang sama dengan VPS Arrau).
2. Pastikan **Runtime -> Change runtime type -> T4 GPU**.
3. Jalankan Cell 1 dan Cell 2.
4. Kirim pesan `Hubungkan Colab GPU T4: URL=... TOKEN=...` ke Arrau (Web Chat / Telegram).
