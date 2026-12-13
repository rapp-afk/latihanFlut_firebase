# Tugas 9 - Firebase Auth & FCM (PHP Backend)

Aplikasi Flutter (`latihan_flutfirebase_9`) yang menggunakan Firebase Authentication untuk login dan Firebase Cloud Messaging (FCM) untuk menerima notifikasi dari backend web PHP lokal

## Biodata
* **Nama:** Rafa Fathur Rohman
* **Kelas:** TI24 P SE3 
* **Program Studi:** Teknik Informatika - Software Engineering

## Penjelasan Singkat Tugas
1. **Login & FCM Token (Flutter):** User login lewat Firebase Auth, lalu aplikasi menampilkan informasi akun dan **FCM Token** perangkat
2. **Backend Notifikasi (PHP):** Server PHP lokal (`backend/php/index.php`) membaca `service-account.json` untuk membuat OAuth 2.0 Access Token dan mengirim notifikasi ke FCM HTTP v1 API
3. **Uji Kirim Notifikasi:** FCM Token dari aplikasi ditempel ke form `http://localhost:8000` dan notifikasi berhasil terkirim dengan respons `Status: 200`

## Screenshot
<table>
  <tr>
    <td align="center"><b>1. Web Backend Notifikasi PHP</b></td>
    <td align="center"><b>2. Profile </b></td>
    <td align="center"><b>3. Notifikasi Terbaca Oleh Masing masing device</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/1.jpeg" width="260" alt=""></td>
    <td align="center"><img src="screenshots/1.1.jpeg" width="260" alt=""></td>
    <td align="center"><img src="screenshots/3.jpeg" width="260" alt=""></td>
  </tr>
</table>
