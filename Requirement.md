# Class

- Users
- Jenis Mobil
- Mobil
- Pembeli
- Buku Penjualan

# Form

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

# Fitur

- Sign in, sign up, dan sign out
- Users merupakan admin yang mengurus penjualan mobil
- Jenis mobil merupakan jenis mobil yang akan dijual, biasanya berisi sedan, van, suv, pick up, box, dan lain-lain
- Form mobil merupakan katalog list mobil yang pernah dijual
- Form pembeli merupakan informasi pribadi pembeli (nik, nama, alamat)
- Buku penjualan tidak dapat diisi sebelum ada informasi pembeli
- Buku penjualan merupakan info mobil apa yang dijual beserta pembeli dan harga terjual berdasarkan kesepakatan sales dengan pembeli

# Table

<div align="center">
<h2>Users</h2>

Field               | Type          | Null  | Key   | Default   | Extra
--                  | --            | --    | --    | --        | --
id_user             | int(11)       | NO    | PRI   | [NULL]    | auto_increment
username            | varchar(30)   | YES   | UNI   | [NULL]
email               | varchar(100)  | YES   | UNI   | [NULL]
password            | varchar(50)   | YES   |       | [NULL]
</div>

```sql
CREATE TABLE users(
	id_user INT(11) PRIMARY KEY AUTO_INCREMENT,
	username VARCHAR(30) UNIQUE,
	email VARCHAR(100) UNIQUE,
	password VARCHAR(50)
);
```

<div align="center">
<h2>Jenis Mobil</h2>

Field               | Type          | Null  | Key   | Default   | Extra
--                  | --            | --    | --    | --        | --
id_jenis            | int(11)       | NO    | PRI   | [NULL]    | auto_increment
jenis               | varchar(100)  | YES   | UNI   | [NULL]
</div>

```sql
CREATE TABLE jenis_mobil(
	id_jenis INT(11) PRIMARY KEY AUTO_INCREMENT,
	jenis VARCHAR(100) UNIQUE
);
```

<div align="center">
<h2>Mobil</h2>

Field               | Type          | Null  | Key   | Default   | Extra
--                  | --            | --    | --    | --        | --
id                  | int(11)       | NO    | PRI   | [NULL]    | auto_increment
id_jenis_mobil      | int(11)       | YES   | MUL   | [NULL]
tipe_mobil          | varchar(100)  | YES   |       | [NULL]
tahun_pembuatan     | year(4)       | YES   |       | [NULL]
kondisi             | varchar(100)  | YES   |       | [NULL]
harga               | int(12)       | YES   |       | [NULL]
garansi             | int(5)        | YES   |       | [NULL]
status_terjual      | tinyint(1)    | YES   |       | 0
harga_default       | int(12)       | YES   |       | [NULL]
</div>

```sql
CREATE TABLE mobil(
	id INT(11) PRIMARY KEY AUTO_INCREMENT,
	id_jenis_mobil INT(11),
	FOREIGN KEY (id_jenis_mobil) REFERENCES jenis_mobil(id_jenis) ON DELETE CASCADE,
	tipe_mobil VARCHAR(100),
	tahun_pembuatan YEAR,
	kondisi VARCHAR(100),
	harga INT(12),
	garansi INT(5),
	status_terjual BOOLEAN DEFAULT FALSE,
	harga_default INT(12)
);
```

<div align="center">
<h2>Pembeli</h2>

Field               | Type          | Null  | Key   | Default   | Extra
--                  | --            | --    | --    | --        | --
id_pembeli          | int(11)       | NO    | PRI   | [NULL]    | auto_increment
nik                 | varchar(16)   | YES   | UNI   | [NULL]
nama                | varchar(100)  | YES   |       | [NULL]
alamat              | varchar(100)  | YES   |       | [NULL]
</div>

```sql
CREATE TABLE pembeli(
	id_pembeli INT(11) PRIMARY KEY AUTO_INCREMENT,
	nik VARCHAR(16) UNIQUE,
	nama VARCHAR(100),
	alamat VARCHAR(100)
);
```

<div align="center">
<h2>Buku Penjualan</h2>

Field               | Type          | Null  | Key   | Default   | Extra
--                  | --            | --    | --    | --        | --
id_penjualan        | int(11)       | NO    | PRI   | [NULL]    | auto_increment
id_mobil            | int(11)       | YES   | MUL   | [NULL]
id_pembeli          | int(11)       | YES   | MUL   | [NULL]
harga_terjual       | int(12)       | YES   |       | [NULL]
tanggal_penjualan   | date          | YES   |       | [NULL]
</div>

```sql
CREATE TABLE buku_penjualan(
	id_penjualan INT(11) PRIMARY KEY AUTO_INCREMENT,
	id_mobil INT(11),
	FOREIGN KEY (id_mobil) REFERENCES mobil(id) ON DELETE CASCADE,
	id_pembeli INT(11),
	FOREIGN KEY (id_pembeli) REFERENCES pembeli(id_pembeli) ON DELETE CASCADE,
	harga_terjual INT(12),
	tanggal_penjualan DATE
);
```
