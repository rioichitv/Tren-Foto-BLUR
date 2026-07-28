# 🤚 Tren Foto BLUR - Hand Gesture Detection App

Aplikasi deteksi gesture tangan real-time menggunakan OpenCV dan MediaPipe dengan efek visual interaktif dan audio.

## ✨ Fitur

Aplikasi ini mendeteksi 3 gesture tangan dan memberikan efek visual + audio yang berbeda:

### 1. 🤘 V Sign (Peace)
- **Efek**: Blur Gaussian pada kamera
- **Teks**: "Foto kita blur" (animasi typewriter)
- **Audio**: Lagu "Foto Kita Blur - Sal Priadi"

### 2. 👍 Thumbs Up
- **Efek**: Edge detection berwarna
- **Teks**: "Mantap!" (animasi fade-in)
- **Audio**: Tidak ada

### 3. ✊ Fist (Kepalan)
- **Efek**: Overlay merah
- **Teks**: "Hidup Jokowi!!!" (animasi bounce)
- **Audio**: Sound effect meme

## 🚀 Instalasi

### Prasyarat
- Python 3.8 atau lebih tinggi
- Webcam/Kamera
- Windows/Linux/MacOS

### Langkah Instalasi

1. **Clone repository**
```bash
git clone https://github.com/rioichitv/Tren-Foto-BLUR.git
cd Tren-Foto-BLUR
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Download model MediaPipe**
   
   Download file `hand_landmarker.task` dari:
   https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
   
   Letakkan di folder yang sama dengan script.

4. **Siapkan file audio** (opsional)
   - `FOTO KITA BLUR - SAL PRIADI (mp3cut.net).mp3` - untuk V Sign gesture
   - `Hidup jokowi  sound meme.mp3` - untuk Fist gesture
   
   Jika tidak ada file audio, aplikasi tetap berjalan tanpa suara.

## 📖 Cara Menggunakan

Jalankan aplikasi:
```bash
python hand_gesture_app_fixed.py
```

### Kontrol
- **Q / ESC**: Keluar dari aplikasi
- Tunjukkan gesture di depan kamera untuk mengaktifkan efek

### Gesture yang Didukung
| Gesture | Deskripsi | Efek |
|---------|-----------|------|
| ✌️ V Sign | Jari telunjuk dan tengah terangkat | Blur + Teks typewriter + Musik |
| 👍 Thumbs Up | Jempol terangkat, jari lain tertutup | Edge detection + Teks "Mantap!" |
| ✊ Fist | Semua jari tertutup (kepalan) | Overlay merah + Teks + Musik |

## 🛠️ Teknologi

- **OpenCV** - Computer vision dan image processing
- **MediaPipe** - Hand landmark detection
- **NumPy** - Array operations
- **Pygame** - Audio playback

## 📋 Requirements

```
opencv-python>=4.8.0
mediapipe>=0.10.0
numpy>=1.24.0
pygame>=2.5.0
```

## 🎯 Struktur Project

```
Tren-Foto-BLUR/
├── hand_gesture_app_fixed.py      # Aplikasi utama
├── requirements.txt                # Dependencies Python
├── hand_landmarker.task            # Model MediaPipe (download terpisah)
├── FOTO KITA BLUR - SAL PRIADI (mp3cut.net).mp3  # Audio V Sign
├── Hidup jokowi  sound meme.mp3   # Audio Fist
└── README.md                       # Dokumentasi
```

## ⚙️ Konfigurasi

Anda dapat mengubah parameter di dalam `hand_gesture_app_fixed.py`:

```python
BLUR_KERNEL_SIZE = 25              # Ukuran blur
EDGE_CANNY_LOW = 50                # Threshold edge detection (low)
EDGE_CANNY_HIGH = 150              # Threshold edge detection (high)
MIN_DETECTION_CONFIDENCE = 0.7     # Confidence detection tangan
FONT_SCALE_MAIN = 2.0              # Ukuran font teks utama
```

## 🐛 Troubleshooting

### Kamera tidak terdeteksi
- Pastikan kamera tidak digunakan aplikasi lain
- Coba ubah camera index di code (default: 0)

### Audio tidak keluar
- Install pygame: `pip install pygame`
- Pastikan file MP3 ada di folder yang sama

### Gesture tidak terdeteksi
- Pastikan pencahayaan cukup
- Posisikan tangan di depan kamera dengan jelas
- Turunkan nilai `MIN_DETECTION_CONFIDENCE`

## 📝 Lisensi

Project ini dibuat untuk tujuan edukasi dan hiburan.

## 👨‍💻 Author

**rioichitv**
- GitHub: [@rioichitv](https://github.com/rioichitv)

## 🙏 Acknowledgments

- MediaPipe by Google
- Sal Priadi untuk lagu "Foto Kita Blur"
- OpenCV community

---

⭐ **Jangan lupa star repository ini jika bermanfaat!**
