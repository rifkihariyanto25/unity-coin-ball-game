# Game Bola Pengumpul Koin

Game 3D sederhana yang dibuat dengan Unity. Pemain menggerakkan bola untuk mengumpulkan koin sampai pesan kemenangan muncul.

## Fitur

- Pergerakan bola berbasis fisika Rigidbody
- Kamera yang mengikuti pemain
- Koin berputar dan skor yang bertambah saat koin diambil
- Pesan kemenangan setelah 28 koin terkumpul

## Teknologi

- Unity 5.6.7f1
- C#

## Struktur Proyek

| Lokasi | Isi |
|---|---|
| `Assets/Script/PlayerController.cs` | Gerakan bola, skor, dan kondisi menang |
| `Assets/Script/CameraController.cs` | Kamera pengikut |
| `Assets/Script/Rotator.cs` | Rotasi koin |

## Cara Menjalankan

1. Pasang Unity 5.6.7f1 atau versi yang kompatibel.
2. Buka folder repositori ini sebagai proyek Unity.
3. Buka scene `Assets/Scene/GamePTS.unity`, lalu tekan Play.
4. Gerakkan bola dengan tombol panah atau WASD.
