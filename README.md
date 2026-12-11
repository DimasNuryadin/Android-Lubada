# Lubada (Luas Bangun Datar)

Aplikasi Android sederhana berbasis Java untuk menghitung luas berbagai bangun datar.

## Fitur

- **Splash Screen**: Halaman pembuka otomatis selama 3 detik sebelum masuk ke menu utama.
- **Kalkulator Luas 8 Bangun Datar**:
  | Bangun Datar | Input | Rumus |
  | --- | --- | --- |
  | Persegi | Sisi | `sisi × sisi` |
  | Persegi Panjang | Panjang, Lebar | `panjang × lebar` |
  | Segitiga | Alas, Tinggi | `0.5 × alas × tinggi` |
  | Jajar Genjang | Sisi Alas, Tinggi | `alas × tinggi` |
  | Belah Ketupat | Diagonal 1, Diagonal 2 | `0.5 × d1 × d2` |
  | Layang-Layang | Diagonal 1, Diagonal 2 | `0.5 × d1 × d2` |
  | Trapesium | Sisi A, Sisi B, Tinggi | `0.5 × (sisiA + sisiB) × tinggi` |
  | Lingkaran | Jari-jari | `3.14 × r × r` |
- **Validasi Input**: Menampilkan pesan `Toast` apabila terdapat kolom input yang kosong.
- **Reset Hasil**: Tombol hapus/reset untuk mengembalikan nilai hasil perhitungan ke `0`.

## Spesifikasi Teknis

- **Bahasa**: Java (Java 8)
- **Application ID**: `com.example.lubada`
- **Minimum SDK**: API 21 (Android 5.0 Lollipop)
- **Target & Compile SDK**: API 30 (Android 11)
- **Build Tools**: `30.0.2`
- **Android Gradle Plugin**: `4.1.1`
- **Gradle Wrapper**: `6.5`
- **Dependensi Utama**:
  - `androidx.appcompat:appcompat:1.2.0`
  - `com.google.android.material:material:1.2.1`
  - `androidx.constraintlayout:constraintlayout:2.0.4`

## Struktur Proyek

```text
app/src/main/
├── AndroidManifest.xml
├── java/com/example/lubada/
│   ├── SplashScreen.java
│   ├── MainActivity.java
│   ├── ActivityPersegi.java
│   ├── ActivityPersegiPanjang.java
│   ├── ActivitySegitiga.java
│   ├── ActivityJajarGenjang.java
│   ├── ActivityBelahKetupat.java
│   ├── ActivityLayang2.java
│   ├── ActivityTrapesium.java
│   └── ActivityLingkaran.java
└── res/
    ├── drawable*/          # Aset gambar bangun datar & background tombol
    ├── layout/             # Layout XML untuk setiap Activity
    └── values/             # Konfigurasi warna, string, dan tema
```

## Cara Menjalankan

1. Clone atau buka repositori ini menggunakan **Android Studio**.
2. Tunggu proses sinkronisasi Gradle selesai.
3. Hubungkan perangkat Android atau jalankan Emulator (minimal Android 5.0 / API 21).
4. Klik **Run** (`Shift + F10`) atau jalankan melalui Gradle wrapper:
   ```bash
   ./gradlew assembleDebug
   ```
