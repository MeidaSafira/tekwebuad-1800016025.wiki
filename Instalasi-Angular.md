# **Langkah-Langkah Instalasi Angular**

1. Pasang angular CLI dengan cara ketik  **npm install -g @angular/cli** di command promt<br>
![1](https://user-images.githubusercontent.com/62318532/78465618-6e385380-7722-11ea-9f3e-31278aaaf71a.jpg)<br><br>

2. Ketikkan melihat versi angular yang terinstal ketikkan perintah **ng --version**, maka akan muncul tampilan seperti berikut ini:<br>
![2](https://user-images.githubusercontent.com/62318532/78465692-08000080-7723-11ea-99e4-a3298f977446.jpg)<br><br>

3. Selajutnya jika ingin membuat project baru caranya adalah dengan mengetikkan perintah **ng new** contohnya : **ng new tekweb1800016025**<br>
![3](https://user-images.githubusercontent.com/62318532/78465753-b2782380-7723-11ea-8819-39ffe9697d18.jpg)<br><br>

4. Kita bisa melihat ada 3 folder yang di folder ada di project tekweb1800016025 yang kita buat tadi<br>
![7](https://user-images.githubusercontent.com/62318532/78465771-eeab8400-7723-11ea-95e9-f0cf5ce7ba13.PNG)
<br><br>

5. Jika ingin membuka folder yang kita buat di cmd ketikkan **cd tekweb1800016025** Lalu untuk menjalankan kita ketikkan perintah **ng serve** maka akan muncul tampilan seperti berikut ini:<br>
![4](https://user-images.githubusercontent.com/62318532/78465791-2f0b0200-7724-11ea-96d5-bc9a687cc089.PNG)<br><br>

6. Selanjutnya kita buat file **baru-utama.html** tersebut yang berisi Nama dan NIM yang disimpan di folder **tekweb1800016025 > app > src **<br>
![Halamanutama](https://user-images.githubusercontent.com/62318532/78465860-09322d00-7725-11ea-83ed-1aaa6fdca5cb.jpg)<br><br>

7. Lalu kita buka file **app.component.ts** lalu kita ganti pada bagian yang di kotak kuning dengan **file halaman-utama.html**<br>
![componentts](https://user-images.githubusercontent.com/62318532/78465892-5e6e3e80-7725-11ea-977d-ecfe7d637b20.jpg)<br><br>

8. Selanjutnya buka file halaman-utama.html di **http://localhost:4200/** yang kita dapat di cmd saat mengetikkan ng serve pada tekweb1800016025<br>
![9](https://user-images.githubusercontent.com/62318532/78465901-82ca1b00-7725-11ea-9c9d-bf6299bee53d.PNG)<br><br>

9. Tampilannya seperti berikut ini:<br>
![hasil](https://user-images.githubusercontent.com/62318532/78466492-cd4e9600-772b-11ea-8c38-cdd5a9f7fd36.JPG)<br><br>

11. Selanjutnya kita **upload project kita ke github**<br>

* **Langkah-langkah upload project ke github**<br>
* Pertama kita buka folder **tekweb1800016025** di  LocalDisck C kita, klik kanan lalu pilih **Git Bash Here**<br>
![Untitled](https://user-images.githubusercontent.com/62318532/78466052-2f58cc80-7727-11ea-8c04-1c0c34a6dedd.jpg)
<br><br>

* Selanjutnya kita ketikkan perintah **git init**<br>
![git init](https://user-images.githubusercontent.com/62318532/78466042-194b0c00-7727-11ea-9ca3-67b082436dcd.PNG)
<br><br>

* lalu **git status**<br>
![git status](https://user-images.githubusercontent.com/62318532/78466212-d4c07000-7728-11ea-9f35-f9175004a57e.jpg)<br><br>

* **git add** perintah untuk menambahkan semua file dalam project ke staging area. staging area maksudnya kurang lebih yaitu repo local yang berada di komputer kita<br>
![gitadd](https://user-images.githubusercontent.com/62318532/78466058-3e3f7f00-7727-11ea-9ccf-c626dbe68f4a.PNG)<br><br>

*  **git commit-m tekweb1800016025**. Bila anda baru pertama kali menggunakan software git, silahkan config user name anda, dengan mengetik **git config –global user.email meida1800016025@webmail.uad.ac.id**<br>
![namaemail](https://user-images.githubusercontent.com/62318532/78466144-fcfb9f00-7727-11ea-9bd5-6327d6b1007f.PNG)<br><br>

*  Lalu ketik **git push origin master**. Sampai disini, akan tampil jendela login keakun github, silahkan masukan username dan password anda.<br>
![git push](https://user-images.githubusercontent.com/62318532/78466235-0f2a0d00-7729-11ea-9150-f4bb6c2c48cd.PNG)<br>
![login](https://user-images.githubusercontent.com/62318532/78466226-f15ca800-7728-11ea-8df5-96fc02f1d238.PNG)<br><br>

*  Sesaat kemudian, proses upload pun berlangsung.<br>
*  Hasilnya pun bisa dilihat di **repository pada web github**.<br>
![repositorygithub](https://user-images.githubusercontent.com/62318532/78466233-089b9580-7729-11ea-8e54-b21d4168f6a4.PNG)
