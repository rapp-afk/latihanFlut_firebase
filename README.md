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
    <td align="center"><b>2. Profile Dan Notifikasi</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshots/1.jpeg" width="260" alt="Login dan FCM Token"></td>
    <td align="center"><img src="screenshots/2.jpeg" width="260" alt="Kirim Notifikasi via Web PHP"></td>
  </tr>
</table>