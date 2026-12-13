# Sistem Manajemen Penanggulangan Bencana dan Distribusi Bantuan

Proyek UAS Struktur Data, Kasus 7, Kelompok 7. Aplikasi CLI berbahasa Python
untuk mengelola penerima bantuan, jenis bantuan, distribusi, relawan, dan posko.
Ketujuh struktur data wajib (Array/List, Linked List, Stack, Queue, BST, Hash
Table, Graph) diimplementasikan sendiri; list/dict bawaan Python hanya dipakai
sebagai blok penyimpanan dasar (array mentah pada `ArrayList`, bucket pada Hash
Table, kamus simpul pada Graph). Seluruh data yang dipakai adalah **data simulasi**.

| Komponen | Isian |
|---|---|
| Nomor kelompok | 7 |
| Anggota | M Rafli Aswiansyah (12550111263), M. Raihan Gunawan (12550111507), NurFazrina (12550121131) |
| Link GitHub | _(https://github.com/rafliaswiansyah27/UAS-STRUKTUR-DATA.git)_ |

## 1. Cara menjalankan

Kebutuhan: **Python 3** (diuji pada Python 3.12). Tidak ada pustaka eksternal.

```bash
python main.py                                        # aplikasi CLI interaktif
python -m unittest discover -s tests -t . -v          # 60 unit test
python benchmark.py                                   # pengukuran waktu penuh (+/- 3 detik)
python demo_otomatis.py > contoh_output.txt           # rekam sesi demo otomatis
```

Saat dijalankan, aplikasi langsung memuat data simulasi (120 penerima, 10 jenis
bantuan, 6 posko, 15 relawan). **ID penerima dibuat otomatis** oleh sistem
(P001, P002, P003, ...), jadi petugas hanya mengisi nama, jumlah anggota, dan lokasi.

## 2. Struktur proyek

```
main.py              titik masuk program
cli.py               menu dan validasi input CLI
service.py           kelas AplikasiBantuanBencana (logika + integrasi struktur data)
models.py            kelas entitas: Penerima, Bantuan, Distribusi, Relawan, Posko
data_simulasi.py     pembuat data simulasi dan 4 contoh variasi graph
struktur_data/
  linear.py          ArrayList, LinkedList, Stack, Queue
  bst.py             Binary Search Tree
  hash_table.py      Hash Table (chaining + resizing) dan demo collision
  graph.py           Graph adjacency list, BFS, DFS
benchmark.py         pengukuran waktu insert/search/delete
demo_otomatis.py     sesi demo otomatis (juga dipakai unit test)
tests/               unit test
hasil_benchmark.txt  hasil pengukuran waktu
contoh_output.txt    contoh output sesi demo CLI
```

## 3. Analisis kebutuhan dan pemetaan struktur data

Petugas membutuhkan pencarian data yang cepat, pencatatan riwayat penyaluran,
pengelolaan antrean, dan penelusuran hubungan antarposko. Setiap struktur data
dipakai pada fitur nyata, bukan sekadar dibuat.

| Struktur data | Dipakai untuk | Operasi yang dipakai aplikasi |
|---|---|---|
| Array/List | Data Penerima dan Bantuan (juga Relawan, Posko) | append (tambah), traversal (tampil), ubah, delete (hapus), linear search (cari berdasarkan nama/jenis, relawan, posko) |
| BST | Data Penerima, kunci `ID Penerima` | insert, search (validasi penerima), delete, preorder/inorder/postorder, gambar tree |
| Hash Table | Pencarian Bantuan, kunci `ID Bantuan` | insert, search (validasi stok), delete, load factor, resizing |
| Linked List | Riwayat distribusi | insert akhir, search per ID, delete (bersihkan catatan batal), traversal |
| Stack | Riwayat koreksi/pembatalan distribusi | push saat distribusi, pop saat dibatalkan, peek, tampil |
| Queue | Antrean penerima | enqueue, dequeue (saat dilayani), front, tampil |
| Graph | Keterhubungan antarposko | tambah/hapus simpul dan sisi, BFS, DFS, jalur terpendek |

Contoh alur terpadu: penerima masuk **Queue** → petugas melayani antrean →
penerima divalidasi lewat **BST**, bantuan dicari lewat **Hash Table** → stok
berkurang dan catatan masuk **Linked List** + **Stack** → bila salah, `pop`
Stack membatalkan distribusi dan memulihkan stok.

### Rancangan kelas (ADT)

| Kelas | Atribut | Tanggung jawab / method utama |
|---|---|---|
| `Penerima` | id_penerima (otomatis: P001, P002, ...), nama, jumlah_anggota, lokasi | menyimpan data penerima, `__str__` |
| `Bantuan` | id_bantuan, jenis, jumlah (stok), satuan | menyimpan data bantuan, `__str__` |
| `Distribusi` | id_distribusi, id_penerima, id_bantuan, tanggal, status, **jumlah**\* | menyimpan satu transaksi, `__str__` |
| `Relawan` | id_relawan, nama, id_posko | menyimpan data relawan, `__str__` |
| `Posko` | id_posko, nama, lokasi | menyimpan data posko, `__str__` |
| `AplikasiBantuanBencana` | seluruh list dan struktur data di atas | tambah/ubah/hapus/cari tiap entitas, `cari_penerima_nama`, `cari_bantuan_jenis` (ID penerima dibuat otomatis; `tambah_penerima_massal` untuk impor banyak data), `buat_distribusi`, `batalkan_distribusi_terakhir`, `masuk_antrean`, `proses_antrean`, `hubungkan_posko`, `bfs_posko`, `dfs_posko`, dll. |

\* `jumlah` adalah atribut tambahan agar riwayat dan pembatalan tahu berapa stok
yang harus dipulihkan. Lima atribut lain sesuai lembar aktivitas.

Operasi CRUD setiap entitas berada di kelas `AplikasiBantuanBencana`; kelas
entitas hanya menyimpan data.

## 4. Penjelasan struktur data

### Array/List
`ArrayList` adalah array dinamis buatan sendiri: elemen disimpan pada array
berkapasitas tetap yang **digandakan** (lalu disalin) ketika penuh. Operasi:
`append` O(1) teramortisasi, `insert` di indeks tertentu O(n) (geser kanan),
`get`/`set` O(1), `delete_at` dan `delete` berdasarkan kunci O(n) (geser kiri),
`index_of`/`search` linear O(n), serta traversal. Dipakai untuk **data Penerima dan
Bantuan** (sesuai arahan), juga Relawan dan Posko. Pada fitur: tampil data, ubah,
hapus, dan **pencarian berdasarkan nama/jenis** (linear search; pencarian berdasarkan
ID memakai BST/Hash Table). Operasi insert di indeks, resizing kapasitas, dan
delete diuji pada `tests/test_struktur_data.py` (kelas `TestArrayList`).

### Linked List
Singly linked list dengan pointer `head` dan `tail`, sehingga `insert_akhir` O(1).
Riwayat distribusi **tidak dihapus** saat dibatalkan, hanya diberi status
`Dibatalkan`, supaya jejak audit tetap ada. Menu "Hapus catatan berstatus
Dibatalkan" memakai operasi `delete` Linked List untuk membersihkannya.

### Stack dan Queue
Stack (LIFO) dibangun di atas `ArrayList` dan menyimpan distribusi yang baru
dicatat; `pop` selalu membatalkan distribusi **terakhir**. Queue (FIFO) berbasis
linked list dengan `head` dan `tail` sehingga `enqueue` dan `dequeue` sama-sama
O(1). Aplikasi menolak penerima yang sudah ada di antrean lewat `contains` (O(n)).

### BST
Kunci: `ID Penerima` (perbandingan string). `insert`, `search`, dan `delete`
(3 kasus: daun, satu anak, dua anak dengan successor inorder) ditulis iteratif.
Traversal preorder, inorder, dan postorder tersedia, dan menu **Tree BST** dapat
**menggambar bentuk tree** dari data simulasi maupun data uji kecil
(9 node, termasuk demo delete).

Catatan penting: BST ini tidak menyeimbangkan diri, padahal ID otomatis selalu
menaik (P001, P002, ...). Jika kunci terurut dimasukkan satu per satu, pohon
berubah menjadi rantai setinggi n dan operasinya O(n) (terbukti pada
pengukuran di bagian 6). Karena itu:

- **Data simulasi** dimuat lewat `tambah_penerima_massal`, yang memasukkan ID ke
  BST dengan urutan *median dulu* sehingga pohon 120 node hanya **7 level**
  (rantai akan setinggi 120).
- **Penambahan manual lewat menu** memasukkan ID satu per satu di sisi kanan
  pohon, sehingga tinggi pohon bertambah 1 level untuk setiap penerima baru
  (diuji: 3 penerima baru → tinggi 10). Untuk puluhan sampai ratusan penambahan
  manual, pohon yang menyeimbangkan diri (AVL) akan lebih tepat.

### Hash Table
- **Fungsi hash**: polynomial hash `h = h*31 + kode_karakter`, lalu `h mod kapasitas`.
- **Collision handling**: *separate chaining* (setiap bucket berupa list).
- **Load factor** = jumlah elemen / kapasitas. Jika > 0,75, kapasitas
  digandakan dan semua data di-*rehash* (resizing).
- **Demo collision**: menu *Hash Table Bantuan → Demo* memasukkan B001, B002,
  B003, B005 ke tabel berkapasitas 4. B001 dan B005 jatuh ke bucket 3 yang sama
  (tabrakan, di-chaining), lalu load factor 1,00 memicu resize 4 → 8, dan resize
  8 → 16 pada penambahan berikutnya. Seluruh langkah dicetak (lihat `contoh_output.txt`).

### Graph
Adjacency list dengan `Graph(berarah, berbobot)`. BFS memakai Queue buatan
sendiri dan DFS memakai Stack buatan sendiri.

**Graph utama aplikasi: tidak berarah dan tidak berbobot.** Alasannya, hubungan
dua posko bersifat timbal balik (jalur dapat dilalui dua arah) dan fitur yang
dibutuhkan hanya mengetahui posko mana yang terhubung/terjangkau, bukan jarak.

Menu *Graph → Contoh variasi graph* menampilkan empat konfigurasi pada posko
yang sama, lengkap dengan adjacency list dan BFS-nya:

| Jenis | Contoh pada domain | Representasi |
|---|---|---|
| Tidak berarah, tidak berbobot (utama) | jalur dua arah antarposko | `POS01 -- [POS02, POS03]` |
| Tidak berarah, berbobot | jarak (km) antarposko | `POS01 -- [POS02(12), POS03(8)]` |
| Berarah, tidak berbobot | arah aliran pasokan satu arah | `POS01 -> [POS02, POS03]` |
| Berarah, berbobot | waktu tempuh (menit) berbeda tiap arah | `POS01 -> [POS02(30)]`, `POS02 -> [POS01(45)]` |

Pada graph berarah, BFS dari POS06 hanya menjangkau POS06 sendiri, sedangkan pada
graph tidak berarah seluruh posko terjangkau. Itulah perbedaan utamanya.

## 5. Aturan integritas data

- ID penerima dibuat otomatis berurutan (P001, P002, ...) dan **tidak dipakai ulang** walau penerimanya dihapus, sehingga riwayat distribusi tidak ambigu. ID jenis lain (bantuan, posko, relawan) diketik petugas, dinormalisasi menjadi huruf besar, dan ID ganda ditolak.
- Penerima **tidak dapat dihapus** jika masih ada di antrean atau memiliki riwayat distribusi.
- Bantuan **tidak dapat dihapus** jika tercatat pada riwayat distribusi.
- Posko tidak dapat dihapus selama masih punya relawan; menghapus posko juga menghapus simpulnya di graph.
- Distribusi ditolak jika penerima/bantuan tidak ada, jumlah ≤ 0, atau stok kurang.
- `proses_antrean`: jika distribusi gagal (mis. stok kurang), penerima **tetap di antrean**.
- Semua input CLI divalidasi (kosong, bukan angka, di bawah minimum) dan diulang sampai benar.

## 6. Analisis kompleksitas dan pengukuran waktu

### Teori (n = jumlah data)

| Struktur | Insert | Search | Delete | Keterangan |
|---|---|---|---|---|
| Array/List | O(1) teramortisasi (append); O(n) di indeks | O(n) | O(n) | search linear; delete perlu mencari dan menggeser |
| Linked List | O(1) (ada tail) | O(n) | O(n) | delete perlu mencari node dulu |
| Stack | O(1) push | – | O(1) pop | |
| Queue | O(1) enqueue | – (`contains` O(n)) | O(1) dequeue | |
| BST | O(log n) rata-rata, O(n) terburuk | idem | idem | terburuk bila input terurut |
| Hash Table | O(1) rata-rata, O(n) terburuk | idem | idem | terburuk bila semua kunci satu bucket; resize O(n) tetapi teramortisasi |
| Graph (BFS/DFS) | – | O(V+E) | – | V = simpul, E = sisi |

### Hasil pengukuran

`benchmark.py` mengukur waktu rata-rata per operasi (mikrodetik) untuk
n = 100, 500, 1000, 2000, 5000, dan 10000 (200 query acak per ukuran,
diambil waktu terbaik dari 3 pengulangan setelah pemanasan). Tabel lengkap ada
di `hasil_benchmark.txt`. Berikut perbandingan pertumbuhan waktu dari n terkecil ke
terbesar dibanding teori (hasil satu kali jalan pada penyusunan README ini):

| Struktur / operasi | n | Rasio ukur | Rasio teori | Big-O |
|---|---|---:|---:|---|
| Array/List / insert | 100→10000 | 1,2 | 1,0 | O(1) |
| Array/List / search | 100→10000 | 109,1 | 100 | O(n) |
| Array/List / delete | 100→10000 | 211,6 | 100 | O(n) |
| Linked List / insert | 100→10000 | 1,3 | 1,0 | O(1) |
| Linked List / search | 100→10000 | 95,1 | 100 | O(n) |
| Linked List / delete | 100→10000 | 155,3 | 100 | O(n) |
| Stack push / pop | 100→10000 | 1,1 / 1,2 | 1,0 | O(1) |
| Queue enqueue / dequeue | 100→10000 | 1,4 / 1,1 | 1,0 | O(1) |
| BST (input acak) / insert, search, delete | 100→10000 | 1,9 / 2,1 / 2,1 | 2,0 | O(log n) |
| BST (input terurut) / insert | 100→5000 | 47,5 | 50 | O(n) |
| BST (input terurut) / search | 100→5000 | 50,8 | 50 | O(n) |
| BST (input terurut) / delete | 100→5000 | 86,4 | 50 | O(n) |
| Hash Table / insert, search, delete | 100→10000 | 0,8 / 1,0 / 1,1 | 1,0 | O(1) |

**Interpretasi**

- Operasi **O(1)** (push/pop, enqueue/dequeue, insert Linked List dan Array/List, seluruh
  operasi Hash Table) hampir tidak berubah ketika n naik 100 kali (rasio sekitar 1).
- Operasi **O(n)** (search Array/List dan Linked List) naik hampir sebanding n
  (rasio 95 sampai 109 untuk n naik 100 kali). Pada n = 10000, search Hash Table
  (~0,47 µs) sekitar 450 kali lebih cepat daripada search Array/List (~212 µs).
- **BST input acak** tumbuh sangat pelan (rasio 1,9 sampai 2,1 vs teori log₂(10000)/log₂(100) = 2,0),
  sesuai O(log n). **BST input terurut** tumbuh linear seperti linked list: pada
  n = 5000, search-nya ~78 µs dibanding ~0,7 µs untuk BST acak. Ini alasan
  data simulasi dimuat dengan urutan median dulu (seimbang).
- Rasio **delete** Array/List, Linked List, dan BST terurut berada di atas teori (mis. 212 vs 100).
  Dugaan kami penyebabnya efek cache memori pada struktur yang lebih besar
  dan overhead pergeseran elemen; hal ini tidak diuji lebih lanjut. Angka mutlak
  berbeda antarperangkat dan antarpengulangan, tetapi pola pertumbuhannya sama.
- Hash Table insert (~1,4 sampai 1,8 µs) lebih lambat daripada Array/List (~0,1 µs)
  karena ada perhitungan hash dan resizing, tetapi waktunya tidak bergantung pada n.

Pengukuran dijalankan dengan `python benchmark.py` (di luar menu CLI); hasil
lengkapnya tersimpan di `hasil_benchmark.txt`.

## 7. Pengujian

```bash
python -m unittest discover -s tests -t . -v
```

60 unit test mencakup: operasi dasar tiap struktur data (termasuk resizing ArrayList dan kasus tepi
seperti delete head/tail/root, pohon miring 3000 node, resize hash table, graph
berarah dan berbobot), seluruh logika aplikasi (CRUD, aturan integritas, distribusi,
pembatalan LIFO dan pemulihan stok, antrean), pemetaan struktur data sesuai arahan kasus, konsistensi data simulasi (Array/List = BST
= Hash Table), dan satu sesi CLI lengkap yang menelusuri semua menu serta input tidak valid.
Seluruh tes lulus pada saat README ini disusun.

`contoh_output.txt` adalah rekaman sesi CLI otomatis (`demo_otomatis.py`) yang
bisa dipakai sebagai bahan laporan; tangkapan layar interaktif dapat Anda ambil
dengan menjalankan `python main.py`.

## 8. Panduan GitHub

```bash
git init
git add .
git commit -m "Sistem manajemen bantuan bencana - Kasus 7"
git branch -M main
git remote add origin https://github.com/<username>/<nama-repo>.git
git push -u origin main
```

Setelah itu isi link repositori pada tabel di bagian atas README ini dan pada
lembar aktivitas.

## 9. Perbaikan dibanding versi `main.py` sebelumnya

- Array/List kini diimplementasikan sendiri (`ArrayList`, dengan resizing), bukan `list` bawaan; Stack dibangun di atasnya dan Queue tidak lagi memakai `set` bawaan.
- Queue, Stack, dan graph kini memakai struktur buatan sendiri, bukan `deque`.
- Ditambahkan pencarian berdasarkan nama/jenis (linear search Array/List).
- Linked List memiliki pointer `tail`, jadi insert O(1) (sebelumnya O(n)).
- Ditambahkan fitur **ubah** data, serta tambah/ubah/hapus untuk Relawan dan Posko,
  sesuai rancangan pada Laporan Progress 1.
- Penerima yang dihapus tidak lagi tertinggal di antrean; bantuan yang punya
  riwayat tidak dapat dihapus, sehingga pembatalan tidak lagi gagal diam-diam.
- Pembatalan distribusi menandai status `Dibatalkan` (jejak audit tetap ada).
- Antrean benar-benar dipakai: melayani antrean mencatat distribusi.
- Hash table: fungsi hash polinomial, demo collision, dan log resizing.
- Graph mendukung berarah/berbobot, dengan contoh empat variasi.
- ID penerima kini dibuat otomatis (P001, P002, ...); data simulasi dimuat dengan urutan median dulu agar BST tidak menjadi rantai.
- BST dapat digambar.
- Typo data simulasi `" makanan Siap Saji"` diperbaiki.
- Ditambahkan benchmark Big-O dan 60 unit test.

## 10. Keterbatasan

- Data hanya disimpan di memori; tertutupnya program menghapus semua perubahan.
- BST tidak menyeimbangkan diri (AVL/Red-Black bisa menjadi pengembangan lanjutan); penambahan penerima manual satu per satu membuat pohon condong ke kanan.
- Format ID `P001` rapi sampai P999; mulai P1000, urutan inorder mengikuti urutan teks, bukan angka.
- Antarmuka berupa CLI sesuai ketentuan kasus.
