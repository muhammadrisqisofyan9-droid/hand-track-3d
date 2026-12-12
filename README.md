# Hand Track 3D — Space Gesture Controller

Kontrol partikel 3D pakai gerakan tangan, tanpa mouse dan tanpa keyboard. Webcam dibaca lewat OpenCV + MediaPipe Hands, lalu posisi telapak tangan menggerakkan 1.500 partikel yang dirender dengan pygame + PyOpenGL. Proses kamera jalan di thread terpisah supaya render tetap 60 fps.

## Mode gestur

| Gesture | Mode |
| --- | --- |
| Tangan terbuka | Rotasi kosmos (partikel bebas) |
| Satu jari telunjuk | Saturnus 3D (bola inti + cincin) |
| Dua jari (peace) | Teks **VIBECODING** |
| Kepal tangan | Bentuk hati |

Selain memilih mode, posisi pergelangan tangan memandu arah objek, dan jarak pergelangan ke pangkal kelingking mengatur kedalaman (Z).

## Stack

- Python 3
- OpenCV (`opencv-python`)
- MediaPipe Hands
- pygame + PyOpenGL
- NumPy

## Menjalankan

```bash
pip install -r requirements.txt
python main.py
```

Butuh webcam aktif. Jendela `Hand Sensor Monitor` menampilkan hasil deteksi; tekan `q` untuk keluar.

## Struktur

```
main.py   # thread kamera, deteksi gestur, dan render OpenGL
```
