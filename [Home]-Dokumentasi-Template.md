# Table of Contents
- 📥 [Installation Guide](#installation-guide)
- ▶️ [How to Use the App](#how-to-use-the-app)
- 🛠 [Build Instructions (PyInstaller)](#build-instructions)


## Installation Guide
- Selalu gunakan `Python Environment` sebelum menggunakan template ini. 
- Rentang python yang disarankan adalah python `3.10 - 3.11`
- Versi package dari `requirements.txt` sudah cukup stabil untuk saat ini.

## How to Use the App
- Berikut merupakan struktur dari projek
```
Kivy-App/
├── app/                  # Entry point App (saran untuk jangan di ubah)
├── assets/               # Assets fonts, icons, gambar
├── models/               # Models mediapipe
├── utils/                # Utils
├── views/                # Tempat untuk menaruh widget lain jika template ini ingin dikembangkan lebih lanjut
└── widgets/
    ├── phys-box/         # Bagian yang bisa di edit.
           ├── hr.py      # Widget untuk menghitung dan menampilkan Hr
           ├── hrv.py     # Widget untuk menghitung dan menampilkan Hrv
           ├── spo2.py    # Widget untuk menghitung dan menampilkan spo2
           ├── resp.py    # Widget untuk menghitung dan menampilkan sinyal respirasi
    ├── buttons.py
    ├── camera.py
    ├── containers.py
    ├── inputs.py
    └── utils.py
```
- Untuk menjalankan template ini, cukup dengan menjalankan `python main.py` pada folder `Kivy-App`

## Build Instructions
Jika ingin mengeksport aplikasi ini menjadi `.exe`, silahkan gunakan pyinstaller dengan perintah berikut pada folder `Kivy-Export`
```
pyinstaller --clean .\Kivy.spec
```