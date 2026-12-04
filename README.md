# Git Branching
[https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk](https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk)


# Pengenalan Branch
## Pengenalan Branch
- Saat ini, hampir semua VCS pasti memiliki fitur branching
- Branching artinya kita membuat timeline baru yang berbeda dari timeline utama
- Biasanya timeline utama, atau branch utama disebut dengan master atau main
- Saat kita membuat timeline branch baru, semua perubahan yang kita lakukan tidak akan merusak timeline branch utama
- Oleh karena itu fitur branching itu sangat cocok digunakan misal ketika akan menambah fitur di Repository, sehingga jika ternyata bermasalah, kita tinggal mudah pindah ke timeline utama
- Tidak ada batasan berapa banyak branch yang bisa kita buat di Git, kita bisa bebas membuat branch dari branch manapun

## Kapan Branch Digunakan?
- Dalam pengembanngan perangkat lunak, Branch biasanya dibuat ketika kita akan menambah fitur baru
- Fitur baru akan ditambahkan di branch baru, sehingga kita bisa bebas menambah fitur tanpa takut melakukan kesalahan di branch utama
- Ketika fitur sudah siap, kita bisa melakukan merge (menggabungkan) branch fitur baru tersebut ke branch utama


## Diagram Branch
[https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gddf89f6fce_0_5#slide=id.gddf89f6fce_0_5](https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gddf89f6fce_0_5#slide=id.gddf89f6fce_0_5)

# Branch
## Melihat Branch Saat Ini
- Secara default, Git pasti akan membuat branch utama, biasanya master atau main
- Untuk melihat nama branch saat ini, kita bisa gunakan perintah :
```git
git branch --show-current
```

## Membuat Branch
- Untuk membuat branch baru, caranya sangat mudah, kita bisa gunakan perintah :
```git
git branch namabranchbaru
```
- Saat kita buat branch baru, secara otomatis branch baru akan dimulai dari posisi branch kita saat ini, jika misal kita membuat branch baru ketika posisi kita sedang di branch master, maka branch baru tersebut akan dibuat dari branch master

## Diagram Membuat Branch Baru
[https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_10#slide=id.gef01bcb1a0_0_10](https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_10#slide=id.gef01bcb1a0_0_10)


## Melihat Semua Branch
Untuk melihat semua branch yang ada di Repository kita, kita bisa gunakan perintah :
```git
git branch --list
```
Atau lebih singkat :
```
git branch
```


## Pindah ke Branch Lain
Setelah kita membuat branch baru, kita tidak secara otomatis akan pindah branch
Untuk pindah ke branch lain, kita perlu lakukan secara manual
Caranya kita bisa gunakan perintah :
```
git switch namabranch
git checkout namabranch
```

## Mengubah Nama Branch
Jika kita melakukan kesalahan pembuatan nama branch, kita juga bisa lakukan perubahan nama branch
Namun untuk melakukannya, kita perlu pindah terlebih dahulu ke branch yang ingin kita ubah namanya
Setelah pindah, kita bisa gunakan perintah :
```
git branch -m namabranchbaru
```

## Menghapus Branch
Jika sebuah branch sudah tidak digunakan lagi, idealnya kita perlu menghapus branch tersebut
Untuk menghapus branch, kita perlu keluar terlebih dahulu dari branch tersebut
Lalu gunakan perintah :
```
git branch -d namabranch
git branch --delete namabranch
```

---

# Multiple Branch
## Multiple Branch
- Pada kenyataannya, saat membuat aplikasi, branch biasanya akan dibuat banyak sekali
- Git mendukung multiple branch, artinya sebanyak apapun branch yang kita buat, Git bisa menanganinya dengan baik

## Tugas
- Buatlah 4 branch: feature/1, feature/2, feature/3, feature/4

## Diagram Multiple Branch
[https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_27#slide=id.gef01bcb1a0_0_27](https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_27#slide=id.gef01bcb1a0_0_27)
>>>>>>> feature/1


## Tugas
- Lalu di tiap branch lakukan commit untuk perubahan file :
- feature/1 untuk file1.txt
- feature/2 untuk file2.txt
- feature/3 untuk file3.txt
- feature/4 untuk file4.txt

---

# Merge
## Merge
- Merge adalah proses dimana kita melakukan penggabungan dua buah branch
- Merge biasanya dilakukan setelah kita selesai membuat kode program di sebuah branch, dan ingin menggabungkan fitur tersebut ke branch lain, misal ke branch utama
- Saat kita melakukan merge, branch tidak akan dihapus, artinya kita masih tetap bisa melakukan commit di branch yang ada
- Jika kita ingin menghapus branch yang sudah di merge, kita perlu lakukan secara manual

## Melakukan Merge
- Untuk melakukan merge, pertama kita perlu pindah ke branch dimana kita lokasi merge akan dilakukan
- Selanjutnya gunakan perintah :
```
git merge namabranch
```
- Artinya branch dari namabranch akan di merge ke dalam branch saat ini kita berada

## Diagram Merge
[https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_56#slide=id.gef01bcb1a0_0_56](https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_56#slide=id.gef01bcb1a0_0_56)

## Tugas
- Merge branch feature/1, feature/2, feature/3 dan feature/4 ke branch master

## Diagram Merge
[https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_67#slide=id.gef01bcb1a0_0_67](https://docs.google.com/presentation/d/1bRS_nQh3oRvefwpoDJU8sfE70p2C9GTm5U4HANRX-Zk/edit?slide=id.gef01bcb1a0_0_67#slide=id.gef01bcb1a0_0_67)

contoh di file :
- []()


---