# CART3R SATELLITE CONNECT V5.0

Aplikasi Android native ringkas untuk OPPO CPH2269 / Android 11.

## Apa yang dibuat
- Paparan status rangkaian dan jenis sambungan (Wi-Fi/data mudah alih).
- Semakan internet melalui endpoint HTTPS `generate_204`.
- Masa respons HTTPS (bukan ukuran kelajuan Mbps atau ping ICMP).
- Bacaan SSID/RSSI Wi-Fi apabila Android membenarkan.
- Lokasi GPS/Network Location serta anggaran ketepatan yang dilaporkan Android.
- Pemantauan berkala setiap 5 saat semasa aplikasi terbuka.
- Log perubahan sambungan dan perkongsian laporan teks.

## Had penting
Aplikasi ini BUKAN modem atau penerima internet satelit. Ia tidak boleh menyambungkan OPPO CPH2269 terus ke satelit internet. Ia hanya memantau sambungan Wi-Fi/data mudah alih sedia ada dan menggunakan lokasi GNSS/GPS telefon. Lokasi GPS tidak membawa trafik internet.
Android/ColorOS boleh mengehadkan SSID/RSSI atau lokasi berdasarkan permission, tetapan lokasi, dan versi sistem. Pemantauan berkala berhenti apabila aplikasi ditutup; Android juga boleh mengehadkan aktiviti latar belakang.

## Cara bina APK dengan Android Studio (komputer diperlukan)
1. Pasang Android Studio semasa dan Android SDK Platform 35.
2. Extract ZIP ini.
3. Android Studio > Open > pilih folder `CART3R_SATELLITE_CONNECT_V5`.
4. Pastikan JDK 17 dipilih (Settings > Build Tools > Gradle > Gradle JDK).
5. Tunggu Gradle Sync, kemudian Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug berada di `app/build/outputs/apk/debug/app-debug.apk`.
7. Pindahkan APK ke OPPO dan pasang. Benarkan pemasangan daripada sumber yang digunakan jika Android meminta.

## Cara bina tanpa komputer: GitHub Actions
Perlu akaun GitHub dan internet; binaan dibuat pada pelayan GitHub, bukan di telefon.
1. Cipta repository GitHub baharu.
2. Muat naik semua kandungan folder projek ini ke root repository (pastikan `.github/workflows/build-apk.yml` turut dimuat naik).
3. Buka tab Actions dan pilih `Build CART3R APK`.
4. Tekan `Run workflow`. Tunggu sehingga job selesai.
5. Buka run yang berjaya > Artifacts > muat turun `CART3R-SATELLITE-CONNECT-V5-debug`.
6. Extract ZIP artifact, kemudian pasang `app-debug.apk` pada OPPO.
7. Jika perlu, aktifkan kebenaran “Install unknown apps” untuk aplikasi yang digunakan memuat turun APK.

## Kebenaran aplikasi
- Internet / network state: semak sambungan.
- Wi-Fi state: baca maklumat Wi-Fi yang dibenarkan Android.
- Fine/coarse location: baca lokasi telefon dan membolehkan Android mendedahkan butiran Wi-Fi tertentu.

## Troubleshooting
- Lokasi tiada: hidupkan Location, benarkan lokasi semasa penggunaan, cuba di luar bangunan.
- SSID `<unknown ssid>`: semak permission lokasi dan tetapan Location; sesetengah versi ColorOS tetap menyembunyikannya.
- HTTPS check gagal: cuba rangkaian lain; mungkin endpoint disekat atau internet tiada.
- APK tidak boleh dipasang: pastikan muat turun lengkap dan Android membenarkan pemasangan daripada sumber tersebut.

Versi: 5.0 | Package: `com.cart3r.satellite` | Min Android: 8.0 (API 26) | Target: API 30
