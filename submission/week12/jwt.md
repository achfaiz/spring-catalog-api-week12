# Nama : Achmad Faishol Alqomi
# NIM  : 2411501071

### Question 1: Mengapa JWT lebih baik daripada session-based authentication?

JWT menggunakan sistem stateless, yaitu server tidak perlu menyimpan data sesi login pengguna. Setiap request ke endpoint yang dilindungi membawa token melalui header Authorization dengan tipe Bearer. Server cukup memvalidasi token untuk mengetahui identitas pengguna. Pendekatan ini lebih praktis untuk API dan mempermudah pengembangan aplikasi yang menggunakan beberapa server.

### Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?

Secret key harus disimpan di environment variable agar nilainya tidak ditulis langsung di dalam file konfigurasi yang berpotensi masuk ke repository GitHub. Jika secret ikut terunggah, pihak lain dapat menggunakannya untuk membuat atau memalsukan token yang valid. File application.properties cukup menyimpan referensi `${JWT_SECRET}`, sedangkan nilai aslinya disimpan secara lokal di environment variable.

### Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?

JwtAuthenticationFilter harus berjalan lebih dahulu agar dapat membaca header Authorization, mengambil Bearer token, memvalidasi token, dan menyimpan identitas pengguna ke SecurityContext. Dengan begitu, ketika proses otorisasi Spring Security dilakukan, informasi autentikasi dari JWT sudah tersedia.

### Question 4: Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?

Endpoint `/api/auth/**` harus public karena pengguna perlu melakukan login terlebih dahulu untuk mendapatkan JWT. Jika endpoint login membutuhkan token, pengguna tidak akan bisa memperoleh token tersebut.

Sementara itu, endpoint `/api/products/**` harus authenticated agar hanya pengguna yang memiliki token JWT valid yang dapat mengakses data dan melakukan operasi produk seperti GET, POST, PUT, dan DELETE.

### Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?

Karena JWT pada praktik ini menggunakan sistem stateless. Saat logout, frontend hanya menghapus token dari Local Storage dan mengarahkan pengguna kembali ke halaman login. Backend tidak menyimpan sesi login maupun mencabut token tersebut. Oleh karena itu, token yang sudah disalin masih dapat digunakan sampai masa berlakunya habis, yaitu 24 jam, selama token belum kedaluwarsa dan masih valid.