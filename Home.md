Membuat Aplikasi Buku Alamat

1. Pertama pastikan laptop/komputer anda sudah di install aplikasi node.js atau yang pada pertemuan sebelumnya.

2. Kemudian buka CMD dan tuliskan "ng new buku-alamat", jika sudah maka akan muncul tulisan "Would you like to add Angular routing? (y/N)" maka pilihlah "y". kemudian pilih lagi "CSS". 
![79317523-fe02ac80-7f2f-11ea-847c-043af7835e72](https://user-images.githubusercontent.com/62319906/80219674-031cd580-866d-11ea-981b-e086e3372cef.png)


3. Jika sudah kemudian tuliskan "ng s" 
![79317908-808b6c00-7f30-11ea-9714-edbe3b1d3f04](https://user-images.githubusercontent.com/62319906/80219829-38292800-866d-11ea-9442-c4976832abb6.jpg)

4. Kemudian buka browser anda dan tuliskan "localhost:4200"

5. Setelah itu buka SublimeText untuk membuka semua folder yang telah di buat di angular 
![79318262-f0015b80-7f30-11ea-93b9-56db7790f133](https://user-images.githubusercontent.com/62319906/80219826-36f7fb00-866d-11ea-955c-0f0f407ded45.png)

6. Kemudian memasangkan template, dengan menuliskan di CMD : "ng add @angular/material", kemudian pilihlah tema nya 
![79318858-c39a0f00-7f31-11ea-8842-057048a774eb](https://user-images.githubusercontent.com/62319906/80219824-365f6480-866d-11ea-8174-835baa02bb3e.png)

7. memasang beberapa komponen UI kedalam aplikasi. Dengan Memasukkan modul komponen Material Desain kedalam modul "app.module.ts" Buka file "app.module.ts" dan import modul maerial desain seperti pada kode program berikut: 
![79319264-49b65580-7f32-11ea-9423-38f56dbcc8b4](https://user-images.githubusercontent.com/62319906/80219815-33fd0a80-866d-11ea-8fe9-5517382d84c4.png)

8. Kemudian Memasukkan komponen desain pada app.component.html
![79319445-871ae300-7f32-11ea-9484-0635d85bed1f](https://user-images.githubusercontent.com/62319906/80219841-3a8b8200-866d-11ea-8cf9-7833d003c475.png)

9.Tambahkan CSS pada file app.component.css dengan kode berikut ini: 
![79319614-bf222600-7f32-11ea-8246-3d167ba0c5fb](https://user-images.githubusercontent.com/62319906/80219838-39f2eb80-866d-11ea-8011-110943ded854.png)

10. Menambahkan modul komponen Button pada app.module.ts 
![79319869-1a541880-7f33-11ea-861b-55e55aa4ac07](https://user-images.githubusercontent.com/62319906/80219831-38c1be80-866d-11ea-8c47-90ea9dae4e58.png)

11. Tambahkan button pada app.component.html didalam Toolbar 
![79320120-74ed7480-7f33-11ea-9af5-5df776fb5e14](https://user-images.githubusercontent.com/62319906/80220589-43c91e80-866e-11ea-9a64-ffe31df26c55.png)

12. Memasukkan komponen Card, List, dan Icon kedalam app.module.ts 
![79320252-b9791000-7f33-11ea-97e7-de2a00d1b33a](https://user-images.githubusercontent.com/62319906/80220586-43308800-866e-11ea-91a7-c0c7f5f4fccc.png)

13. Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat. 
![79320352-e75e5480-7f33-11ea-875f-228a6614574b](https://user-images.githubusercontent.com/62319906/80220582-41ff5b00-866e-11ea-9196-08cba91737cc.png)

14. Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah. 
![79320405-fe04ab80-7f33-11ea-8572-7c3feed35432](https://user-images.githubusercontent.com/62319906/80220576-40359780-866e-11ea-9dc4-ab16ba3cd926.png)

15. Kemudian membuat list menu. Tambahkan kode pada bagian berikut ini Pada app.module.ts. 
![79320615-48862800-7f34-11ea-9916-deecfb25ec8b](https://user-images.githubusercontent.com/62319906/80220603-462b7880-866e-11ea-9ad1-0cc8937c17ec.png)


16. Tuliskan juga pada app.component.html 
![79320697-6a7faa80-7f34-11ea-9b36-9f13354556cc](https://user-images.githubusercontent.com/62319906/80220600-4592e200-866e-11ea-99db-935736a1178e.png)

17. Kemudian menambahkan dialog. Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts 
![79320857-a74ba180-7f34-11ea-9299-5ed622078b83](https://user-images.githubusercontent.com/62319906/80221171-1af55900-866f-11ea-98a5-e3a94855678e.png)

18. Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut. " ng generate component tambah-alamat"

19. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah: 
![79321394-7cae1880-7f35-11ea-8050-8fae98c65e80](https://user-images.githubusercontent.com/62319906/80221166-19c42c00-866f-11ea-86b6-45c5eecf77a0.png)

20. Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
![79321522-b4b55b80-7f35-11ea-82f1-95ca01906d5d](https://user-images.githubusercontent.com/62319906/80221161-192b9580-866f-11ea-952c-00345e7a67d1.png)

21. Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut: 
![79321754-05c54f80-7f36-11ea-8c51-8a2b59ea2ba5](https://user-images.githubusercontent.com/62319906/80221149-16c93b80-866f-11ea-8212-b81ee6ed2083.png)

22. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts. 
![79321909-3f965600-7f36-11ea-80d1-a9473a69b863](https://user-images.githubusercontent.com/62319906/80221183-1d57b300-866f-11ea-9a07-11a1f6094774.png)

23. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html. 
![79322109-90a64a00-7f36-11ea-8f90-55a1edc59a45](https://user-images.githubusercontent.com/62319906/80221180-1cbf1c80-866f-11ea-954c-69f7945b911e.png)

24. Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal : ng generate component detail-alamat

25. Tambahkan kode HTML berikut ini pada detail-alamat.component.html: 
![79328346-14186900-7f40-11ea-894a-c265df47c63e](https://user-images.githubusercontent.com/62319906/80221178-1b8def80-866f-11ea-83b3-480f7ad95c58.png)

26. Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog. 
![79328519-5f327c00-7f40-11ea-8f9f-74a11b8c3146](https://user-images.githubusercontent.com/62319906/80222662-614bb780-8671-11ea-960f-1ddd09765cb6.png)

27. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu. 
![79328644-96089200-7f40-11ea-8e08-f3dd249b5805](https://user-images.githubusercontent.com/62319906/80222658-60b32100-8671-11ea-8458-61ea5df5b82a.png)

28. membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular. ng g c dialog-konfirmasi

29. Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog. 
![79328861-eb44a380-7f40-11ea-9496-2e1165a47194](https://user-images.githubusercontent.com/62319906/80222655-5f81f400-8671-11ea-947b-af985caff883.png)

30. tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
![79328909-04e5eb00-7f41-11ea-89d0-cd14be6e7856](https://user-images.githubusercontent.com/62319906/80222644-5ee95d80-8671-11ea-9c5f-a4fac8cddb6a.png)

31. menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!. 
![79329017-352d8980-7f41-11ea-99ff-30bcbd73e649](https://user-images.githubusercontent.com/62319906/80222641-5db83080-8671-11ea-9482-1aa30fd825ee.png)

32. Mengunduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api. 

33. memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut: 
![79332281-c2271180-7f46-11ea-821f-c474031d0a77](https://user-images.githubusercontent.com/62319906/80222639-5c870380-8671-11ea-916e-4f7b9a2f68c0.png)

34. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal. " ng g service api"

35. Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts. 
![79332499-1f22c780-7f47-11ea-829f-af7aa9ed7fe6](https://user-images.githubusercontent.com/62319906/80222631-5abd4000-8671-11ea-935b-815d2f40ce65.png)

35. Selanjutnya adalah membuat fungsi pada api.service.ts. Perhatikan kode berikut: 
![79332630-601adc00-7f47-11ea-9685-b7df6840e41e](https://user-images.githubusercontent.com/62319906/80222666-63157b00-8671-11ea-8ac8-263d8de203ee.png)

37. Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts. 
![79332822-ac661c00-7f47-11ea-8a6d-c091807ee71a](https://user-images.githubusercontent.com/62319906/80223796-f602e500-8672-11ea-999e-cfbc339e376f.png)

38. Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut: 
![79332908-d6b7d980-7f47-11ea-9b08-487856427e3b](https://user-images.githubusercontent.com/62319906/80223793-f4d1b800-8672-11ea-8daf-f19dc57d51b1.png)

39. Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat. 
![79333003-00710080-7f48-11ea-9ad3-9816b75d37c7](https://user-images.githubusercontent.com/62319906/80223788-f4392180-8672-11ea-9631-8b77e304a842.png)

40. Buatlah data sample dengan mengeksekusi kode sql berikut ini:
![79333162-3b733400-7f48-11ea-82da-de30c2451387](https://user-images.githubusercontent.com/62319906/80223784-f307f480-8672-11ea-9972-37553e89bacd.png) 

41. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama. 
![79333236-5e9de380-7f48-11ea-9273-a0ad9026a713](https://user-images.githubusercontent.com/62319906/80223773-f13e3100-8672-11ea-9e5f-8a42a463bfc3.png)

42. Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
![79333288-79705800-7f48-11ea-9fb7-b55852aa17a6](https://user-images.githubusercontent.com/62319906/80223805-f8653f00-8672-11ea-89c8-f9fb869863e4.png)

43. Kemudian coba menggunakan link ini "http://localhost/rest-api/index.php/api/data " 
![79333381-a0c72500-7f48-11ea-8316-2cebe7b76e4d](https://user-images.githubusercontent.com/62319906/80223803-f7cca880-8672-11ea-9442-db1103622e11.png)

44. update file api.service.ts sehingga menjadi seperti kode berikut: 
![79333547-f00d5580-7f48-11ea-8052-6bfb58190842](https://user-images.githubusercontent.com/62319906/80223798-f69b7b80-8672-11ea-8cf1-53cb2fd648d0.png)

45. Update file app.component.ts. 
![79333694-2d71e300-7f49-11ea-9783-85bfd14c682a](https://user-images.githubusercontent.com/62319906/80224589-1d0de680-8674-11ea-8887-12c0438e0fcd.png)

46. update file app.component.html sehingga seperti pada kode berikut:
![79333860-72961500-7f49-11ea-9d2b-1e7d2d773f5a](https://user-images.githubusercontent.com/62319906/80224588-1c755000-8674-11ea-9d50-9d4ceed6e660.png)

47. buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini: 
![79333952-a1ac8680-7f49-11ea-9b71-6a46ee63db2b](https://user-images.githubusercontent.com/62319906/80224586-1bdcb980-8674-11ea-992c-08d4d97dbbc2.png)

48. buka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
![79334095-e0424100-7f49-11ea-87f6-c514592792b5](https://user-images.githubusercontent.com/62319906/80224585-1aab8c80-8674-11ea-97fa-88416217efa2.png)

49. buka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini: 
![79334163-fbad4c00-7f49-11ea-864c-f9d6d54646e7](https://user-images.githubusercontent.com/62319906/80224583-1a12f600-8674-11ea-8d92-c03aebfdef3b.png)

50. tambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut: 
![79334277-2d261780-7f4a-11ea-9199-ce3466475efb](https://user-images.githubusercontent.com/62319906/80224576-17b09c00-8674-11ea-9ad0-1955d1110b53.png)

51. buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini: 
![79334380-62cb0080-7f4a-11ea-9e67-b322052eeed7](https://user-images.githubusercontent.com/62319906/80224597-1ed7aa00-8674-11ea-9b16-f64176e08c12.png)

52. sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html. 
![79334484-9443cc00-7f4a-11ea-9773-ad3d345afd49](https://user-images.githubusercontent.com/62319906/80224592-1e3f1380-8674-11ea-8ddd-fe8661820a2f.png)

53. buka file app.component.ts dan sesuaikan kode dengan kode berikut: 
![79334579-be958980-7f4a-11ea-918e-56d88c7e9545](https://user-images.githubusercontent.com/62319906/80226159-36b02d80-8676-11ea-975f-8f69d3d44add.png)

54. buka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut: 
![79334628-d705a400-7f4a-11ea-8b64-b83410681438](https://user-images.githubusercontent.com/62319906/80226153-36179700-8676-11ea-9bc4-3053328ad3fe.png)

55. buka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini: 
![79334683-f0a6eb80-7f4a-11ea-9195-a57b6a0da367](https://user-images.githubusercontent.com/62319906/80226151-357f0080-8676-11ea-8eed-d34ec2f4abc9.png)

56. buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)). 
![79334761-19c77c00-7f4b-11ea-8310-b165ccf3dca4](https://user-images.githubusercontent.com/62319906/80226144-331ca680-8676-11ea-8845-56bbf32f0560.png)

57. sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut: 
![79334866-41b6df80-7f4b-11ea-9643-b100d44d2446](https://user-images.githubusercontent.com/62319906/80226183-3adc4b00-8676-11ea-9a02-cb2b01043289.png)

58. sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini: 
![79334941-614e0800-7f4b-11ea-861c-46acbce3876a](https://user-images.githubusercontent.com/62319906/80226175-3a43b480-8676-11ea-901c-942c0928b6f0.png)

59. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada. Sesuaikan kode pada app.component.ts menjadi seperti berikut ini: 
![79335051-95292d80-7f4b-11ea-80d7-2a3f31275cb2](https://user-images.githubusercontent.com/62319906/80226172-39ab1e00-8676-11ea-87b2-cfc723d98d87.png)

60. Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut: 
![79335138-b558ec80-7f4b-11ea-89a9-a58bbd17ae66](https://user-images.githubusercontent.com/62319906/80226163-37e15a80-8676-11ea-8a91-8970350afa5a.png)

61. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data. 
![79335216-d4f01500-7f4b-11ea-9d8f-9122ddea0fce](https://user-images.githubusercontent.com/62319906/80226674-dcfc3300-8676-11ea-9600-d8d142aebe37.png)

62. Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini: 
![79335343-0d8fee80-7f4c-11ea-8d8d-cd897a765750](https://user-images.githubusercontent.com/62319906/80226667-db326f80-8676-11ea-8ead-28d648e9a4fa.png)

63. File-file di atas merupakan file hasil deployment Angular yang dapat dijalankan di berbagai lingkungan misalnya web, ekstensi Chrome, aplikasi desktop, maupun aplikasi mobile. Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web. 
![79335405-2ef0da80-7f4c-11ea-9326-1fab95874ae6](https://user-images.githubusercontent.com/62319906/80226681-de2d6000-8676-11ea-8d7d-be2152b637a5.png)

64. HASIL AKHIR: 
![79335545-63fd2d00-7f4c-11ea-9e68-3ceec50f4ed4](https://user-images.githubusercontent.com/62319906/80226678-dd94c980-8676-11ea-99bd-d60ff459741f.png)

Kesulitan dalam mengerjakan tugas ini adalah materi yang banyak, tetapi dengan pemahaman yang masih minim dikarenakan kuliah online. Kemudian dalam mengerjakan tugas ini harus teliti, karena jika ada kesalahan walaupun itu kecil maka tidak akan berhasil.
