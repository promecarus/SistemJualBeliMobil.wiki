# Requirement

1. Class:
   - Users
   - Jenis Mobil
   - Mobil
   - Pembeli
   - Buku Penjualan

1. Form:
   - Sign In
   - Sign Up
   - Dashboard
   - Jenis Mobil
   - Tambah Jenis Mobil
   - Edit Jenis Mobil
   - Hapus Jenis Mobil
   - Mobil
   - Tambah Mobil
   - Edit Mobil
   - Hapus Mobil
   - Pembeli
   - Tambah Pembeli
   - Edit Pembeli
   - Hapus Pembeli
   - Buku Penjualan
   - Tambah Buku Penjualan
   - Edit Buku Penjualan
   - Hapus Buku Penjualan
1. Fitur:
   - Sign in, sign up, dan sign out
   - Users merupakan admin yang mengurus penjualan mobil
   - Jenis mobil merupakan jenis mobil yang akan dijual, biasanya berisi sedan, van, suv, pick up, box, dan lain-lain
   - Form mobil merupakan katalog list mobil yang pernah dijual
   - Form pembeli merupakan informasi pribadi pembeli (nik, nama, alamat)
   - Buku penjualan tidak dapat diisi sebelum ada informasi pembeli
   - Buku penjualan merupakan info mobil apa yang dijual beserta pembeli dan harga terjual berdasarkan kesepakatan sales dengan pembeli

1. Table:
   - Users

Field | Type 
-- | --
id_user | int(11)
email |  varchar(30) 