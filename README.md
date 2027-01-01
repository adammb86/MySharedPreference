# MySharedPreference

Demo SharedPreferences di Android (Java): menyimpan dan menampilkan data profil pengguna.

## Yang bisa dicoba

- Isi nama, email, nomor telepon, umur, dan pilihan Harry Potter, lalu simpan.
- Kembali ke halaman utama untuk melihat data yang tersimpan, lalu ubah lagi kalau perlu.
- Coba email yang salah atau kolom kosong untuk melihat pesan kesalahan.

## Isi proyek

- `MainActivity.java`: menampilkan data yang tersimpan
- `FormUserPreferenceActivity.java`: form isian dan pemeriksaan data
- `UserPreference.java`: membaca dan menulis SharedPreferences

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 4.0.3 (API 15) ke atas

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/MySharedPreference.git
   ```

2. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
3. Tunggu sinkronisasi Gradle selesai, pilih emulator atau ponsel, lalu tekan **Run**.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd MySharedPreference
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.3. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.
