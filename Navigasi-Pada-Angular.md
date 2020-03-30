## 1. Persiapan :
1. Edit file halaman-utama.html dengan memberi link tambahan home,student, dan teacher
![10](https://user-images.githubusercontent.com/62319882/77916093-ba1e6f00-72c2-11ea-8cc4-96b632a74a6d.jpg)
2. Pastikan Angular telah terinstal pada NodeJS, kemudian masuk ke project yang telah dibuat yaitu tekweb1800016009 dengan masukkan perintah cd tekweb1800016009, jika sudah masuk ke folder dengan perintah ng serve
![8](https://user-images.githubusercontent.com/62319882/77915841-598f3200-72c2-11ea-97a3-9acc51d9e5ff.jpg)
## 2. Pembuatan Navigasi
a. Pada tekweb1800016009 masuk ke git bash dengan klik kanan git bash here.
Masukkan perintah ng generate component pages/home untuk halaman Home, ng generate component pages/student untuk halaman Student, ng generate component pages/teacher untuk halaman Teacher

![1](https://user-images.githubusercontent.com/62319882/77916375-2ac58b80-72c3-11ea-82c3-9b63eab2c54a.jpg)

Pastikan telah ada file seperti ini :

![16](https://user-images.githubusercontent.com/62319882/77917810-344ff300-72c5-11ea-8db6-0847c0d15ed4.jpg)


b. Pada local project>tekweb1800016009>src>app> edit app.component menggantinya dengan halaman-utama.html

![11](https://user-images.githubusercontent.com/62319882/77916653-960f5d80-72c3-11ea-8960-05fd017119ee.jpg)

c. Pada local project>tekweb1800016009>src>app> edit app.module , seperti ini:
![12](https://user-images.githubusercontent.com/62319882/77916896-0322f300-72c4-11ea-9b90-c28b4ef5836b.jpg)

d. kemudian edit juga pada bagian app-routing.module.ts untuk memberikan link pada tiap-tiap halaman

![13](https://user-images.githubusercontent.com/62319882/77917137-5ac15e80-72c4-11ea-9247-c188f85ee132.jpg)

e. Lalu liat hasilnya pada localhost:4200/home

![9](https://user-images.githubusercontent.com/62319882/77917309-9e1bcd00-72c4-11ea-8f9e-e39d9f855e61.jpg)

![14](https://user-images.githubusercontent.com/62319882/77917462-cb687b00-72c4-11ea-8782-4e7b59d5d28d.jpg)

![15](https://user-images.githubusercontent.com/62319882/77917516-dae7c400-72c4-11ea-892a-fdc6a15823f2.jpg)

## 3. Jika sudah jangan lupa up project ke github
![18](https://user-images.githubusercontent.com/62319882/77931738-c8768600-72d6-11ea-98da-ef210ba342aa.jpg)



