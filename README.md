# Implementasi dan Evaluasi Sistem Penyiraman Tanaman Otomatis Berbasis IoT
## Studi Perbandingan Teknik Spray dan Hidroponik

**Nama**: Mochamad Iqbal Maulana  
**NIM**: 607062300143  
**Program Studi**: D3 Rekayasa Perangkat Lunak Aplikasi  
**Fakultas**: Ilmu Terapan — Telkom Universtiy

---

## Deskripsi Proyek
Sistem penyiraman tanaman otomatis berbasis IoT menggunakan ESP32
yang mendukung dua teknik penyiraman secara paralel: teknik spray
(dari atas) dan teknik hidroponik/sub-irigasi (dari bawah).
Sistem dimonitor secara real-time melalui aplikasi Android
yang terhubung ke Firebase Realtime Database.

---

## Teknologi yang Digunakan
- **Hardware**: ESP32 DevKit, Sensor Kelembaban Tanah,
  Water Level Sensor, DHT11, Relay 2 Channel, Pompa DC 5V
- **Backend/Cloud**: Firebase Realtime Database, Firebase Auth, Firebase FCM
- **Mobile**: Android (Java/Kotlin), Android Studio
- **Tools**: Arduino IDE, Fritzing, draw.io

---

## Fitur Utama
- Monitoring sensor real-time (kelembaban tanah, level air, suhu, kelembaban udara)
- Kontrol pompa manual (Spray & Hidroponik)
- Mode penyiraman otomatis berdasarkan threshold sensor
- Penjadwalan penyiraman
- Notifikasi push (Firebase FCM)
- Perbandingan data dua teknik penyiraman

---

## Struktur Repository
```
├── android-app/       # Source code aplikasi Android
├── esp32-firmware/    # Kode Arduino/ESP32
├── docs/              # Dokumentasi & diagram
└── README.md
```

---

## Pembimbing
- Dosen Pembimbing I: Hariandi Maulid, B.Eng, M.Sc
- Dosen Pembimbing II: Fat'hah Noor Prawita, S.T., M.T.