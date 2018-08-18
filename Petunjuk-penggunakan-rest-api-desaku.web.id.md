1. Clone / download rest api
2. Upload folder api ke hosting opensid yang sudah ada
3. Ubah {urlopensid} dengan url domain opensid anda
4. Setting koneksi database samakan dengan opensid anda
> $config["host"] 		= "localhost" ; 		//host

> $config["user"] 		= "username mysql" ; 		//Username SQL

> $config["pass"] 		= "passwordmysql" ; 		//Password SQL

> $config["dbase"] 		= "namadatabsemysql" ; 		//Database

5. Sesuaikan dengan id halaman dan kategori yang ada pada opensid anda
>$set['kategori_berita']=1;

> $set['kategori_agenda']=4;

> $set['kategori_peraturan']=5;

> $set['halaman_sejarah']=99;

> $set['halaman_pemerintah']=92;

> $set['halaman_visimisi']=93;