# MODUL PRAKTIKUM 11

## Pemodelan Graf (Adjacency Matrix & List) dan Algoritma Traversal (BFS & DFS)

### Identitas Mahasiswa

- **Nama:** Fandi Eka Pratama
- **NIM:** 250403010024
- **Kelas:** B
- **Mata Kuliah:** INF105 – Struktur Data

---

## Tugas 1 – Implementasi GraphMatrix

Implementasi graf menggunakan Adjacency Matrix dengan 5 simpul (0–4) dan sisi (0,1), (0,2), (1,3), (2,3), dan (3,4).

### Hasil Eksekusi

![Hasil GraphMatrix](screenshots/graph-matrix.png)

### Analisis 1

Pada graf tak berarah (`directed=False`), matriks memiliki pola simetris terhadap diagonal utama. Artinya, nilai matriks pada posisi `[i][j]` sama dengan `[j][i]`. Hal ini terjadi karena setiap sisi yang menghubungkan dua simpul berlaku dua arah.

Jika `directed=True` diaktifkan, pola simetri tersebut tidak berlaku karena hubungan antar simpul hanya memiliki satu arah. Contohnya, simpul 0 dapat terhubung ke simpul 1, tetapi belum tentu simpul 1 terhubung ke simpul 0.

---

## Tugas 2 – Implementasi GraphList, BFS, dan DFS

Membangun jaringan rute antarkota di Jawa Timur menggunakan Adjacency List dengan graf tak berarah.

Sisi yang digunakan:

- Malang – Surabaya
- Malang – Blitar
- Surabaya – Gresik
- Surabaya – Mojokerto
- Blitar – Kediri
- Mojokerto – Kediri

### Hasil Eksekusi

![Hasil BFS dan DFS](screenshots/bfs-dfs.png)

### Analisis 2

Perintah `visited.add(neighbor)` wajib dijalankan saat simpul dimasukkan ke dalam queue (enqueue) agar simpul tersebut langsung ditandai sebagai sudah dikunjungi.

Jika penandaan dilakukan saat dequeue, simpul yang sama dapat dimasukkan berkali-kali ke dalam queue oleh tetangga yang berbeda sebelum sempat dikeluarkan. Hal ini menyebabkan pemrosesan berulang dan penggunaan memori yang tidak efisien.

Dengan menandai simpul saat enqueue, setiap simpul hanya dimasukkan satu kali sehingga proses BFS berjalan lebih efisien dan terhindar dari pengulangan yang tidak diperlukan.

---

## Tugas 3 – Cycle Detection dan Shortest Path

Implementasi metode `has_cycle_undirected()` untuk mendeteksi siklus menggunakan DFS dan `shortest_path_bfs()` untuk mencari jalur terpendek berdasarkan jumlah sisi.

### Hasil Eksekusi

![Hasil Cycle Detection dan Shortest Path](screenshots/cycle-shortest-path.png)

Hasil deteksi siklus menunjukkan `True`, karena terdapat jalur memutar:

Malang – Surabaya – Mojokerto – Kediri – Blitar – Malang.

Jalur terpendek dari Malang menuju Kediri adalah:

Malang – Blitar – Kediri.

### Analisis 3

BFS selalu menjamin ditemukannya jalur terpendek berdasarkan jumlah sisi karena BFS mengunjungi simpul secara bertingkat, dimulai dari simpul awal. Dengan demikian, simpul yang pertama kali ditemukan melalui BFS memiliki jumlah langkah paling sedikit.

Sedangkan DFS menelusuri satu jalur sedalam mungkin sebelum kembali ke simpul sebelumnya. Oleh karena itu, DFS dapat menemukan jalur yang lebih panjang terlebih dahulu dan tidak menjamin jalur dengan jumlah sisi paling sedikit.

---

## Tugas 4 – Pengujian Otomatis (Unittest)

Pengujian dilakukan menggunakan modul `unittest` Python untuk memastikan seluruh fitur GraphMatrix dan GraphList berjalan dengan benar.

### Perintah Pengujian

```bash
py -m unittest test_praktikum_11.py
```

### Hasil Pengujian

![Hasil Unittest](screenshots/unittest.png)

Seluruh pengujian berhasil dijalankan dengan status **OK**, meliputi:

1. Pengujian Adjacency Matrix graf tak berarah.
2. Pengujian BFS dan DFS.
3. Pengujian Cycle Detection dan Shortest Path.

---

## Kesimpulan

Pada praktikum ini telah berhasil dibuat representasi graf menggunakan Adjacency Matrix dan Adjacency List. Selain itu, berhasil diimplementasikan algoritma BFS dan DFS, pendeteksi siklus, serta pencarian jalur terpendek menggunakan BFS.

Seluruh fitur telah diuji menggunakan `unittest` dan berhasil berjalan sesuai dengan hasil yang diharapkan.