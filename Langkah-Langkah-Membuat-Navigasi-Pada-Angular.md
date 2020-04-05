# CARA MEMBUAT NAVIGASI PADA ANGULAR

1. Pertama, kita buka <b>cmd</b> lalu masuk ke tekweb1800016025 dengan mengetikkan <b>cd tekweb1800016025</b>, dan untuk kita menjalankannya lita ketikkan perintah <b>ng serve</b>. Dapat dilihat seperti tampilan di bawah ini: <br>
![tmbh](https://user-images.githubusercontent.com/62318532/77939202-ffea3000-72e0-11ea-824f-b122792dae29.png)<br><br>

2. Kedua,kita edit dulu <b>halaman-utama.html</b> yang sudah dibuat pada praktikum sebelumnya. kita buat dulu navigasinya yang terdiri dari home, student. dapat dilihat seperti tampilan dibawah ini<br>
![1](https://user-images.githubusercontent.com/62318532/77952543-0c2cb800-72f6-11ea-90bf-39727b76e027.PNG)<br><br>

3. Ketiga, kita buat folder untuk home dengan <b>cmd git</b>. caranya adalah <b>klik kanan </b> lalu pilih  <b>git bash here </b><br>
![31](https://user-images.githubusercontent.com/62318532/77952650-33838500-72f6-11ea-8142-4449137356c2.png)<br><br>

4. Selanjutnya akan muncul tampilan cmd git seperti dibawah ini, ketikkan tampilan <b>ng generate component pages/home</b><br>
![3](https://user-images.githubusercontent.com/62318532/77952726-4ac27280-72f6-11ea-9629-6852ff232758.PNG)<br><br>

5. Maka jika kita membuka <b>tekweb1800016025 > src > app> pages</b> maka akan menemukan file dari <b>home</b>
![home](https://user-images.githubusercontent.com/62318532/77952896-92e19500-72f6-11ea-9c31-8343b33c2673.PNG)<br><br>

6. Tambahkan tulisan <b>import {HomeComponent} from’./pages/home/home.component';</b> dari <b>app.moduls.ts</b> dan juga tambahkan atau ketikkan  <b>{path:'home', component:HomeComponent },</b> pada <b>app-routing.modules.ts</b><br>
![6](https://user-images.githubusercontent.com/62318532/77952938-a987ec00-72f6-11ea-839b-842fb0fb7e25.PNG)
<br><br>

7. Kelima, kita tulis apa yang akan muncul ketika kita klik home di <b>file home.component.html</b>, seprti tampilan di bawah ini: <br>
![8](https://user-images.githubusercontent.com/62318532/77952995-c0c6d980-72f6-11ea-89dc-062159c285e4.PNG)<br><br>

8. Untuk mencoba melihat hasilnya kita bisa lihat di<b> http://localhost:4200</b>, alamat ini dapat kita lihat di <b>ng serve di cmd </b>pada langkah sebelumnya<br>
![aaa](https://user-images.githubusercontent.com/62318532/77953058-dc31e480-72f6-11ea-9762-c75f19772f92.png)<br><br>

9. Berikut adalah tampilan navigasi home yang tadi kita buat, saat di <b>klik home</b> maka akan muncul tampilan seprti gambar dibawah ini, terdapat tulisan <b>"Tampilan Untuk Home"</b>: <br>
![9](https://user-images.githubusercontent.com/62318532/77953125-f53a9580-72f6-11ea-9fa7-25842d6393e1.PNG)<br><br>

Keterangan</b>, kenapa Tampilan untuk home muncul disitu karena<b> <router-outlet></router-outlet> </b> saya taruh di bawah tulisan home dan student pada file <b>halaman-utma.html</b> tadi pada langkah sebelumnya.<br><br>

10. Langkah berikutnya kita coba buat folder student<b> secara manual</b>, caranya <b>pilih new folder</b> lalu ketikkan <b>student</b> seperti tampilan dibawah ini<br>
![11](https://user-images.githubusercontent.com/62318532/77953213-1bf8cc00-72f7-11ea-8537-3555b4f82390.png)<br><br>

11. Ubah atau rename filenya dengan <b>manual yaitu klik kanan lalu pilih rename</b>, semuanya diganti <b>student</b><br>
![12](https://user-images.githubusercontent.com/62318532/77953257-2fa43280-72f7-11ea-9f00-60a4b06e8930.PNG)
<br><br>

12. Ubah juga nama pada <b>student.component.ts </b> seperti tampilan dibawah ini:<br>
![13](https://user-images.githubusercontent.com/62318532/77953299-42b70280-72f7-11ea-8675-aa301165cfa4.PNG)<br><br>

13. Tambahkan tulisan: <b>import {studentComponent} from './pages/student/student.component'<b>; dari <b>app.moduls.ts</b>  dan juga tambahkan atau ketikkan  pada pada<b> app-routing.modules.ts  { path:'student',  component:studentComponent }</b><br>
![15](https://user-images.githubusercontent.com/62318532/77953357-5b271d00-72f7-11ea-8c27-d44cce236dba.PNG)<br><br>

14. Tampilan Student:<br>
![16](https://user-images.githubusercontent.com/62318532/77953396-6b3efc80-72f7-11ea-907d-b3533e23e4ff.PNG) <br><br>

15. Edit kembali <b>halaman-utama.html</b> untuk menambahkan navigasi <b>teacher</b> <br>
![16](https://user-images.githubusercontent.com/62318532/77953396-6b3efc80-72f7-11ea-907d-b3533e23e4ff.PNG)<br><br>


16. Tambahkan tulisan: <b>import { teacherComponent } from './pages/teacher/teacher.component'</b>; dari <b>app.moduls.ts</b> dan juga tambahkan atau ketikkan: <b>{ path:'teacher', component:teacherComponent }, pada app-routing.modules.ts</b><br>
![teacher](https://user-images.githubusercontent.com/62318532/77953497-988baa80-72f7-11ea-88df-8c6237faca7f.png) <br><br>


17. Ini adalah tampilannya, dan saya ubah dengan menambahi tulisan <b>SISTEM INFORMASI UAD</b> dan <b>foto atau logo Angular yang saya letakkan pada pojok kanan atas</b>, dibawah ini adalah kodingan <b>halaman-utama.htm</b> yang saya tambahi.<br>
Dan untuk mengatur agar kita tidak perlu <b>manual mengarahkan url nya</b> maka kita tambahkan <b>RouterLink</b> dapat dilihat pada tampilan dibawah ini:<br>
![26](https://user-images.githubusercontent.com/62318532/77953745-c5d85880-72f7-11ea-9660-e2aef931469c.PNG)<br><br>
![27](https://user-images.githubusercontent.com/62318532/77953763-cbce3980-72f7-11ea-91d9-117b21269cd7.PNG)<br><br>

Tampilan untuk <b>Home</b>:<br>
![28](https://user-images.githubusercontent.com/62318532/77953836-e99b9e80-72f7-11ea-8738-2f32d5361555.PNG)
<br><br>
Tampilan untuk <b>Student</b>:<br>
![29](https://user-images.githubusercontent.com/62318532/77953891-0041f580-72f8-11ea-9830-bbdf9d04d137.PNG)<br><br>

Tampilan untuk <b>Teacher</b>:<br>
![30](https://user-images.githubusercontent.com/62318532/77953921-0cc64e00-72f8-11ea-8ec8-1d8e43a6bb6b.PNG)<br><br>

Tampilan diatas adalah modifikasi dari tugas praktikum sebelumnya yaitu file<b> halaman-utama.html</b> dan ini ditambahi dengan <b>navigasi</b> yaitu materi pada praktikum sekarang ini.<br>

18. Langkah untuk push atau update dengan git yaitu<br>

* ketik <b>init</b><br>
![init](https://user-images.githubusercontent.com/62318532/77954927-96c2e680-72f9-11ea-80dd-d83b7bc9a710.PNG)<br><br>

* <b>git add .</b> adalah perintah untuk menambahkan file ke index.<br>
![git add](https://user-images.githubusercontent.com/62318532/77954021-37b0a200-72f8-11ea-9ecf-394dcea1294b.png)<br><br>

* <b>git status</b> digunakan untuk menampilkan daftar file yang berubah Bersama dengan file yang ingin ditambahkan atau di comit.<br>
![gitstatus](https://user-images.githubusercontent.com/62318532/77954105-5747ca80-72f8-11ea-899f-f78ab4469d74.png)
<br><br>

* <b>git comit -m “tekweb1800025”</b> digunakan untuk melakukan comit pada perubahan ke head<br>
![34,1](https://user-images.githubusercontent.com/62318532/77954240-8b22f000-72f8-11ea-92bb-8c6f60fa1851.PNG)<br><br>

* <b>git push -u origin master </b>: push akan mengirimkn perubahan kemaster branch dari remote repository yang berhubungan dengan direktori kerja anda.<br>
![34 - Copy](https://user-images.githubusercontent.com/62318532/77954327-adb50900-72f8-11ea-8b8e-580cd7dd84c8.PNG)<br><br>

* <b>git clone https://github.com/meidasafira/tekwebuad-1800016025.wiki.git</b> digunakan untuk checkout repository<br>
![clon](https://user-images.githubusercontent.com/62318532/77954377-bad1f800-72f8-11ea-8dd8-96c640985c54.PNG)<br><br>

* <b>git push --force origin master</b><br>
![force](https://user-images.githubusercontent.com/62318532/77955800-084f6480-72fb-11ea-9f17-262adb08ee06.PNG)
