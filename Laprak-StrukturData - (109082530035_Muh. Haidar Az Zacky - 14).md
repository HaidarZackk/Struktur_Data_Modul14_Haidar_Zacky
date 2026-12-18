# <h1 align="center">Laporan Praktikum Modul 14 GRAPH</h1>
<p align="center">Muhammad Haidar Az Zacky - 109082530035</p>

## Dasar Teori
# GRAPH

## 14.1 Pengertian Graph

**Graph** adalah himpunan node (*vertex*, titik) yang tidak kosong, beserta garis penghubung antar node yang disebut **edge** (sisi). Contoh sederhananya: tempat kost dan *Common Lab* adalah dua node, sedangkan jalan yang menghubungkan keduanya adalah edge [1].

```
Kost O------------O Common Lab
   (node)  (edge)  (node)
```

Graph dipakai untuk memodelkan hubungan antar objek di dunia nyata, misalnya jaringan jalan untuk mencari rute atau hubungan antar halaman web [2][3].

## 14.2 Jenis-Jenis Graph

### 14.2.1 Graph Berarah (Directed Graph)

Pada graph berarah, setiap edge punya **arah**. Node A terhubung ke node B belum tentu berarti B terhubung ke A.

```
A ----> B ----> C
 \             ^
  v           /
   D --------+
```

Pada praktikum ini graph berarah direpresentasikan dengan **multilist**: list induk berisi semua node, dan setiap node induk punya list anak yang berisi alamat node tujuannya [1]. Cara ini dipakai karena list bersifat dinamis, sehingga jumlah node dan edge bisa bertambah tanpa batas awal [5].

**Topological Sort**

Topological sort adalah cara mengubah urutan *sebagian* (partial) menjadi satu urutan *lurus* (linear). Contohnya mata kuliah yang punya prasyarat: mata kuliah prasyarat harus diambil lebih dulu. Langkahnya:
1. Pilih satu node yang tidak punya node pendahulu (*predecessor*).
2. Hapus node itu dari himpunan, lalu masukkan ke list hasil.
3. Ulangi sampai semua node habis.

Jika pada suatu saat tidak ada node tanpa pendahulu, berarti graph punya lingkaran (siklus) dan urutan lurus tidak bisa dibuat. Satu urutan parsial biasanya punya lebih dari satu urutan lurus yang benar [1].

### 14.2.2 Graph Tidak Berarah (Undirected Graph)

Pada graph tidak berarah, edge **tidak punya arah**. Jika A terhubung ke B, otomatis B juga terhubung ke A. Dua node yang dihubungkan langsung oleh satu edge disebut **bertetangga**. Edge juga bisa diberi **bobot**, misalnya jarak atau biaya perjalanan [1].

```
A ------- B ------- C
 \                 /
  \               /
   +------ D ----+
```

Pada gambar di atas, A bertetangga dengan B dan D, tetapi A tidak bertetangga dengan C.

## 14.3 Representasi Graph

Hubungan antar node dapat disimpan dengan dua cara:

**A. Array 2 Dimensi (Matriks Ketetanggaan)**

Dibuat matriks n x n untuk n node. Angka 1 berarti bertetangga dan 0 berarti tidak.

| | A | B | C | D |
|---|---|---|---|---|
| **A** | - | 1 | 0 | 1 |
| **B** | 1 | - | 1 | 0 |
| **C** | 0 | 1 | - | 1 |
| **D** | 1 | 0 | 1 | - |

**B. Multi Linked List (Daftar Ketetanggaan / Adjacency List)**

Setiap node menyimpan list berisi tetangga-tetangganya.

```
A -> [B] -> [D]
B -> [A] -> [C]
C -> [B] -> [D]
D -> [A] -> [C]
```

| Perbandingan | Array 2 Dimensi | Multi Linked List |
|---|---|---|
| Memori yang dipakai | Selalu n x n kotak | Hanya sebanyak edge yang ada |
| Cocok untuk | Graph dengan banyak edge | Graph dengan sedikit edge |
| Menambah node baru | Ukuran matriks harus diubah | Cukup menambah node di list |

Secara umum, adjacency list lebih hemat memori untuk graph yang edge-nya sedikit [2]. Karena itu, praktikum ini memakai multi linked list.

## 14.4 Metode Penelusuran Graph

Penelusuran (*traversal*) adalah cara mengunjungi semua node graph, dimulai dari satu node awal. Dua cara dasarnya adalah BFS dan DFS. Keduanya memerlukan penanda `visited` pada setiap node agar node yang sudah dikunjungi tidak dikunjungi lagi [2][6].

**A. Breadth First Search (BFS)**

BFS menelusuri graph **melebar**: kunjungi node awal, lalu semua tetangganya, lalu tetangga dari tetangganya, dan seterusnya level demi level. BFS memakai **queue** (antrean, FIFO) [2].

**B. Depth First Search (DFS)**

DFS menelusuri graph **mendalam**: ikuti satu jalur sampai buntu, lalu mundur (*backtracking*) dan coba jalur lain. DFS memakai **stack** (tumpukan, LIFO) atau fungsi rekursif [2].

Contoh pada graph berikut, dengan tetangga dikunjungi urut abjad:

```
          A
        /   \
       B     C
      / \   / \
     D   E F   G
      \  | |  /
       \ | | /
          H
```

| Penelusuran | Hasil dari node A | Alat bantu |
|---|---|---|
| BFS | A B C D E F G H | Queue |
| DFS | A B D H E F C G | Stack atau rekursif |

Kedua cara sama-sama mengunjungi setiap node dan edge satu kali, sehingga waktunya sebanding dengan jumlah node ditambah jumlah edge (O(V + E)) [2]. Keduanya dipakai pada banyak aplikasi, misalnya pencarian rute pada peta [3] dan penjelajah halaman web (*web crawler*) [4].

## 14.5 ADT Graph

ADT graph disimpan pada file `*.h` (deklarasi) dan `*.cpp` (isi fungsi). Primitif dasarnya mencakup membuat graph kosong (`CreateGraph`), membuat node dan edge (`Alokasi...`), menambah node (`InsertNode`), mencari node (`FindNode`), menghubungkan dan memutuskan node (`ConnectNode`, `DisconnectNode`), menghapus node (`DeleteNode`), mencetak graph (`PrintInfoGraph`), serta penelusuran (`PrintBFS`, `PrintDFS`).



## Guided

### 1. graph.h

```C++
#ifndef GRAPH_H
#define GRAPH_H
#include <iostream>

using namespace std;

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode
{
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge
{
    adrNode Node;
    adrEdge Next;
};

struct Graph
{
    adrNode First;    
};

void CreateGraph(Graph &G);
adrNode AlokasiNode(infoGraph data);
adrEdge AlokasiEdge(adrNode nodeTujuan);
void InsertNode(Graph &G, infoGraph data);
adrNode FindNode(Graph G, infoGraph data);
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2);
void DisconnectNode(adrNode Node1, adrNode Node2);
void DeleteNode(Graph &G, infoGraph X);
void PrintInfoGraph(Graph G);
void ResetVisited(Graph &G);
void PrintBFS(Graph G, infoGraph StartInfo);
void PrintDFS(Graph G, infoGraph StartInfo);

#endif
```
File `graph.h` adalah *header* yang mendefinisikan bentuk data graph tidak berarah berisi huruf (`char`). Struct `ElmNode` adalah satu node: menyimpan `info` (hurufnya), `visited` (penanda sudah dikunjungi atau belum, nilainya 0 atau 1), `firstEdge` (awal list edge milik node itu), dan `Next` (node berikutnya pada list utama). Struct `ElmEdge` adalah satu edge: `Node` menunjuk node tujuan dan `Next` menunjuk edge berikutnya. Struct `Graph` hanya menyimpan `First`, yaitu node pertama. Dengan susunan ini, graph berbentuk multi linked list: list induk berisi node, dan setiap node punya list anak berisi edge. Prototipe yang dideklarasikan mencakup pembuatan graph, alokasi node dan edge, insert, pencarian, menghubungkan dan memutus node, menghapus node, cetak graph, dan dua penelusuran (BFS dan DFS).

### 2. graph.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue> //library queue untuk BFS
#include <stack> //library stack untuk DFS

using namespace std;

// prosedur untuk mengeset first dari graph sebagai NULL
void CreateGraph(Graph &G)
{
    G.First = NULL;
}

// alokasi Node baru
adrNode AlokasiNode(infoGraph data)
{
    adrNode nodeBaru = new ElmNode;
    nodeBaru->info = data;
    nodeBaru->visited = 0; // isinya 0/1
    nodeBaru->firstEdge = NULL;
    nodeBaru->Next = NULL;
    return nodeBaru;
}

// alokasi Edge baru
adrEdge AlokasiEdge(adrNode nodeTujuan)
{
    adrEdge edgeBaru = new ElmEdge;
    edgeBaru->Node = nodeTujuan;
    edgeBaru->Next = NULL;
    return edgeBaru;
}

// Menambahkan Node ke dalam Graph
void InsertNode(Graph &G, infoGraph data)
{
    adrNode nodeBaru = AlokasiNode(data);
    if (G.First == NULL)
    {
        G.First = nodeBaru;
    }
    else
    {
        // konsepnya insert last
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != NULL)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeBaru;
    }
}

// function untuk mencari alamat Node berdasarkan infonya
adrNode FindNode(Graph G, infoGraph data)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        if (nodeBantu->info == data)
        {
            return nodeBantu;
        }
        nodeBantu = nodeBantu->Next;
    }
    return NULL;
}

// prosedur untuk menghubungkan dua Node (Undirected Graph)
void ConnectNode(Graph &G, infoGraph info1, infoGraph info2)
{
    adrNode node1 = FindNode(G, info1);
    adrNode node2 = FindNode(G, info2);

    if (node1 != NULL && node2 != NULL)
    {
        // Hubungkan node1 ke node2
        adrEdge Edge1 = AlokasiEdge(node2);
        Edge1->Next = node1->firstEdge; // Insert First pada list edge
        node1->firstEdge = Edge1;

        // Hubungkan node2 ke node1 (Karena Undirected/Bolak-balik)
        adrEdge Edge2 = AlokasiEdge(node1);
        Edge2->Next = node2->firstEdge;
        node2->firstEdge = Edge2;
    }
    else
    {
        cout << "Node tidak ditemukan!" << endl;
    }
}

// prosedur untuk memutuskan hubungan dua node
void DisconnectNode(adrNode node1, adrNode node2)
{
    if (node1 != NULL && node2 != NULL)
    {
        adrEdge edgeBantu = node1->firstEdge;
        adrEdge PrevE = NULL;

        // Cari edge yang mengarah ke node2 di dalam list milik node1
        while (edgeBantu != NULL && edgeBantu->Node != node2)
        {
            PrevE = edgeBantu;
            edgeBantu = edgeBantu->Next;
        }

        if (edgeBantu != NULL)
        { // jika Edge ditemukan
            if (PrevE == NULL)
            {
                // Hapus edge pertama
                node1->firstEdge = edgeBantu->Next;
            }
            else
            {
                // Hapus edge di tengah/akhir
                PrevE->Next = edgeBantu->Next;
            }
            delete edgeBantu;
        }
    }
}

// prosedur untuk menghapus Node X beserta semua edge yang berhubungan dengannya
void DeleteNode(Graph &G, infoGraph X)
{
    // 1. Cari Node yang akan dihapus (nodeHapus)
    adrNode nodeHapus = FindNode(G, X);
    if (nodeHapus == NULL)
    {
        cout << "Node tidak ditemukan." << endl;
        return;
    }

    // 2. Hapus semua Edge yang MENGARAH ke nodeHapus (Incoming Edges)
    // cek setiap node di graph, apakah punya edge ke nodeHapus
    adrNode nodeLainnya = G.First;
    while (nodeLainnya != NULL)
    {
        DisconnectNode(nodeLainnya, nodeHapus); // putus hubungan nodeLainnya ke nodeHapus
        nodeLainnya = nodeLainnya->Next;
    }

    // 3. Hapus semua Edge yang KELUAR dari nodeHapus (Outgoing Edges)
    // Deallokasi list edge milik nodeHapus
    adrEdge edgeBantu = nodeHapus->firstEdge;
    while (edgeBantu != NULL)
    {
        adrEdge tempE = edgeBantu;
        edgeBantu = edgeBantu->Next;
        delete tempE;
    }
    nodeHapus->firstEdge = NULL;

    // 4. Hapus nodeHapus dari List Utama Graph
    if (G.First == nodeHapus)
    {
        // jika nodeHapus di awal
        G.First = nodeHapus->Next;
    }
    else
    {
        // jika nodeHapus di tengah/akhir
        adrNode nodeBantu = G.First;
        while (nodeBantu->Next != nodeHapus)
        {
            nodeBantu = nodeBantu->Next;
        }
        nodeBantu->Next = nodeHapus->Next;
    }

    // 5. delete nodeHapus
    delete nodeHapus;
}

// Menampilkan isi Graph (Adjacency List)
void PrintInfoGraph(Graph G)
{
    adrNode nodeBantu = G.First;
    while (nodeBantu != NULL)
    {
        cout << "Node " << nodeBantu->info << " terhubung ke: ";
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            cout << edgeBantu->Node->info << " "; // Akses info dari node tujuan
            edgeBantu = edgeBantu->Next;
        }
        cout << endl;
        nodeBantu = nodeBantu->Next;
    }
}

// Reset status visited sebelum traversal
void ResetVisited(Graph &G)
{
    adrNode nodeReset = G.First;
    while (nodeReset != NULL)
    {
        nodeReset->visited = 0;
        nodeReset = nodeReset->Next;
    }
}

// traversal Breadth First Search / BFS (Menggunakan Queue)
void PrintBFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    queue<adrNode> Qyu;

    // Enqueue start
    Qyu.push(StartNode);
    StartNode->visited = 1;

    cout << "BFS Traversal: ";
    while (!Qyu.empty())
    {
        adrNode nodeBantu = Qyu.front();
        Qyu.pop();
        cout << nodeBantu->info << " - ";

        // Cek semua tetangga atau edge nya
        adrEdge edgeBantu = nodeBantu->firstEdge;
        while (edgeBantu != NULL)
        {
            if (edgeBantu->Node->visited == 0)
            {
                edgeBantu->Node->visited = 1;
                Qyu.push(edgeBantu->Node);
            }
            edgeBantu = edgeBantu->Next;
        }
    }
    cout << endl;
}

// Traversal Depth First Search / DFS (Menggunakan Stack)
void PrintDFS(Graph G, infoGraph StartInfo)
{
    ResetVisited(G);
    adrNode StartNode = FindNode(G, StartInfo);

    if (StartNode == NULL)
        return;

    stack<adrNode> Stak;

    Stak.push(StartNode);

    cout << "DFS Traversal: ";
    while (!Stak.empty())
    {
        adrNode nodeBantu = Stak.top();
        Stak.pop();

        if (nodeBantu->visited == 0)
        {
            nodeBantu->visited = 1;
            cout << nodeBantu->info << " - ";

            // masukkan tetangga ke stack
            adrEdge edgeBantu = nodeBantu->firstEdge;
            while (edgeBantu != NULL)
            {
                if (edgeBantu->Node->visited == 0)
                {
                    Stak.push(edgeBantu->Node);
                }
                edgeBantu = edgeBantu->Next;
            }
        }
    }
    cout << endl;
}
```
File `graph.cpp` berisi isi semua fungsi di `graph.h`:

*   **`CreateGraph`, `AlokasiNode`, `AlokasiEdge`:** Membuat graph kosong, serta membuat node baru (`visited` 0, tanpa edge) dan edge baru.
*   **`InsertNode`:** Menambah node di akhir list utama. Jika graph masih kosong, node baru menjadi node pertama.
*   **`FindNode`:** Menelusuri list node sampai menemukan huruf yang dicari, atau mengembalikan `NULL` jika tidak ada.
*   **`ConnectNode`:** Menghubungkan dua node secara **tidak berarah** dengan membuat dua edge: dari node 1 ke node 2, dan dari node 2 ke node 1. Edge baru dipasang di **awal** list edge, sehingga urutan tetangga pada hasil cetak terbalik dari urutan penghubungannya.
*   **`DisconnectNode`:** Mencari edge dari node 1 yang menuju node 2, lalu melepasnya (kasus edge pertama dan edge di tengah atau akhir ditangani terpisah).
*   **`DeleteNode`:** Menghapus node beserta semua edge-nya dalam lima langkah: cari node, putuskan semua edge dari node lain yang menuju node itu, hapus semua edge milik node itu, lepas node dari list utama, lalu hapus node dari memori.
*   **`PrintInfoGraph`:** Mencetak setiap node beserta daftar tetangganya (adjacency list).
*   **`ResetVisited`:** Mengembalikan semua `visited` ke 0 sebelum penelusuran dimulai.
*   **`PrintBFS`:** Memakai `queue`. Node awal dimasukkan ke antrean dan langsung ditandai. Setiap kali satu node dikeluarkan dan dicetak, semua tetangganya yang belum ditandai dimasukkan ke antrean.
*   **`PrintDFS`:** Memakai `stack`. Node awal dimasukkan ke tumpukan. Node yang diambil dari atas tumpukan dicetak jika belum dikunjungi, lalu tetangganya dimasukkan ke tumpukan. Karena yang terakhir masuk keluar lebih dulu, penelusuran bergerak ke dalam lebih dulu.

### 3. main.cpp

```C++
#include "graph.h"
#include <iostream>
#include <queue>
#include <stack>
using namespace std;

int main()
{
    Graph G;
    CreateGraph(G);

    InsertNode(G, 'A');
    InsertNode(G, 'B');
    InsertNode(G, 'C');
    InsertNode(G, 'D');
    InsertNode(G, 'E');
    InsertNode(G, 'F');

    // Hubungkan antar node
    ConnectNode(G, 'A', 'B');
    ConnectNode(G, 'A', 'D');
    ConnectNode(G, 'B', 'C');
    ConnectNode(G, 'D', 'C');
    ConnectNode(G, 'B', 'E');
    ConnectNode(G, 'C', 'E');
    ConnectNode(G, 'C', 'F');
    ConnectNode(G, 'E', 'F');

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ==" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    cout << endl;

    cout << "=== HAPUS NODE E ===" << endl;
    DeleteNode(G, 'E');
    if (FindNode(G, 'E') == NULL)
    {
        cout << "Node E berhasil terhapus" << endl;
    }
    else
    {
        cout << "Node E tidak berhasil terhapus" << endl;
    }
    cout << endl;

    cout << "=== REPRESENTASI ADJACENCY LIST ===" << endl;
    PrintInfoGraph(G);
    cout << endl;

    cout << "=== HASIL TRAVERSAL ===" << endl;
    PrintBFS(G, 'A');
    PrintDFS(G, 'A');
    return 0;
}
```
File `main.cpp` adalah program uji. Graph berisi 6 node (A sampai F) dan 8 edge, lalu dijalankan dalam empat tahap:

| Tahap | Yang dilakukan | Hasil |
|---|---|---|
| 1 | Membuat graph, menambah node A-F, dan menghubungkan node | Adjacency list tercetak, misalnya `Node A terhubung ke: D B` |
| 2 | Penelusuran dari A | BFS: `A - D - B - C - E - F`, DFS: `A - B - C - D - E - F` |
| 3 | Menghapus node E lalu mengecek dengan `FindNode` | Muncul pesan "Node E berhasil terhapus" |
| 4 | Mencetak graph dan penelusuran lagi | E tidak ada lagi pada daftar tetangga. BFS: `A - D - B - C - F`, DFS: `A - B - C - D - F` |

Urutan tetangga tampak terbalik (A tersambung ke `D B`, padahal B dihubungkan lebih dulu) karena `ConnectNode` memasang edge di awal list. Hal itu juga memengaruhi urutan hasil BFS dan DFS.

## Unguided

### Unguided 1 : ADT Graph Tidak Berarah

**Soal:**

Buatlah ADT Graph tidak berarah pada file `graph.h` sebagai berikut:

```
Type infoGraph: char
Type adrNode : pointer to ElmNode
Type adrEdge : pointer to ElmEdge
Type ElmNode <
    info : infoGraph
    visited : integer
    firstEdge : adrEdge
    Next : adrNode
>
Type ElmEdge <
    Node : adrNode
    Next : adrEdge
>
Type Graph <
    first : adrNode
>
procedure CreateGraph (input/output G : Graph)
procedure InsertNode (input/output G : Graph, input X : infotype)
procedure ConnectNode (input/output N1, N2 : adrNode)
procedure PrintInfoGraph (input G : Graph)
```

Buatlah implementasi ADT Graph pada file `graph.cpp` dan cobalah hasil implementasi ADT pada file `main.cpp`, dengan graph pada Gambar 14-14 berikut (node A sampai H, dihubungkan A-B, A-C, B-D, B-E, C-F, C-G, D-H, E-H, F-H, G-H):

```
          A
        /   \
       B     C
      / \   / \
     D   E F   G
      \  | |  /
       \ | | /
          H
```

**Jawaban:**

```C++
// graph.h
#ifndef GRAPH_H
#define GRAPH_H

#include <iostream>
using namespace std;

#define Nil NULL

typedef char infoGraph;
typedef struct ElmNode *adrNode;
typedef struct ElmEdge *adrEdge;

struct ElmNode {
    infoGraph info;
    int visited;
    adrEdge firstEdge;
    adrNode Next;
};

struct ElmEdge {
    adrNode Node;
    adrEdge Next;
};

struct Graph {
    adrNode first;
};

void CreateGraph(Graph &G);
void InsertNode(Graph &G, infoGraph X);
adrNode FindNode(Graph G, infoGraph X);
void ConnectNode(adrNode N1, adrNode N2);
void PrintInfoGraph(Graph G);

#endif
```
```C++
// graph.cpp
#include "graph.h"

static void tambahEdge(adrNode dari, adrNode ke) {
    adrEdge E = new ElmEdge{ke, Nil};
    if (dari->firstEdge == Nil) dari->firstEdge = E;
    else {
        adrEdge P = dari->firstEdge;
        while (P->Next != Nil) P = P->Next;
        P->Next = E;
    }
}

void CreateGraph(Graph &G) { G.first = Nil; }

void InsertNode(Graph &G, infoGraph X) {
    adrNode N = new ElmNode{X, 0, Nil, Nil};
    if (G.first == Nil) G.first = N;
    else {
        adrNode P = G.first;
        while (P->Next != Nil) P = P->Next;
        P->Next = N;
    }
}

adrNode FindNode(Graph G, infoGraph X) {
    adrNode P = G.first;
    while (P != Nil && P->info != X) P = P->Next;
    return P;
}

void ConnectNode(adrNode N1, adrNode N2) {
    if (N1 == Nil || N2 == Nil) return;
    tambahEdge(N1, N2);
    tambahEdge(N2, N1);
}

void PrintInfoGraph(Graph G) {
    for (adrNode N = G.first; N != Nil; N = N->Next) {
        cout << N->info << " : ";
        for (adrEdge E = N->firstEdge; E != Nil; E = E->Next) cout << E->Node->info << " ";
        cout << endl;
    }
}
```
```C++
// main.cpp
#include "graph.h"

int main() {
    Graph G;
    CreateGraph(G);

    for (char c = 'A'; c <= 'H'; c++) InsertNode(G, c);

    const char *sisi[] = {"AB", "AC", "BD", "BE", "CF", "CG", "DH", "EH", "FH", "GH"};
    for (const char *s : sisi) ConnectNode(FindNode(G, s[0]), FindNode(G, s[1]));

    cout << "Adjacency list graph :" << endl;
    PrintInfoGraph(G);
    return 0;
}
```
### Output Unguided 1 :

##### Output 1
![Output-14-1.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul14_Haidar_Zacky/blob/358fea27f896bbaaf66a399a12984b429746a368/Output-14-1.png)

**Penjelasan Singkat:**
Soal 1 meminta ADT graph tidak berarah dengan empat prosedur dasar, lalu mencobanya pada graph 8 node (A sampai H). Program membangun graph, lalu mencetak daftar tetangga setiap node.

**Alur Kode:**
*   **`graph.h`**: Sama dengan struktur pada soal. Modul menulis `adrEdge` sebagai pointer ke `ElmNode`, padahal seharusnya ke `ElmEdge`, sehingga dibetulkan. Ditambah fungsi `FindNode` karena `main` membutuhkannya untuk mendapatkan alamat node.
*   **`graph.cpp`**:
    *   `tambahEdge` (fungsi bantu): memasang satu edge di **akhir** list edge sebuah node.
    *   `InsertNode`: membuat node baru lalu memasangnya di akhir list node.
    *   `ConnectNode`: memanggil `tambahEdge` dua kali (N1 ke N2 dan N2 ke N1) sehingga hubungannya dua arah. Jika salah satu node kosong, fungsi tidak melakukan apa-apa.
    *   `PrintInfoGraph`: mencetak tiap node dan semua tetangganya.
*   **`main.cpp`**: Node A sampai H dibuat dengan satu perulangan `for`, dan 10 edge dibuat dari daftar pasangan huruf (`"AB"`, `"AC"`, dan seterusnya) sehingga kodenya singkat.

**Poin Penting:** Edge dipasang di **akhir** list, sehingga urutan tetangga sama dengan urutan penghubungan. Hasilnya `A : B C`, `B : A D E`, dan `H : D E F G`. Urutan ini penting karena menentukan hasil BFS dan DFS pada soal berikutnya.


### Unguided 2 : Penelusuran DFS

**Soal:**

Buatlah prosedur untuk menampilkan hasil penelusuran DFS.

```
prosedur PrintDFS (Graph G, adrNode N);
```

**Jawaban:**

Kode Soal 2 sama dengan Soal 1, hanya ditambah bagian berikut (file yang tidak disebut tidak berubah):

**graph.h** (tambah satu prototipe di bawah `PrintInfoGraph`):

```C++
// graph.h
void PrintDFS(Graph G, adrNode N);
```

**graph.cpp** (tambah tiga fungsi di bagian paling bawah):

```C++
// graph.cpp
static void resetVisited(Graph G) {
    for (adrNode P = G.first; P != Nil; P = P->Next) P->visited = 0;
}

static void dfs(adrNode N) {
    N->visited = 1;
    cout << N->info << " ";
    for (adrEdge E = N->firstEdge; E != Nil; E = E->Next)
        if (!E->Node->visited) dfs(E->Node);
}

void PrintDFS(Graph G, adrNode N) {
    if (N == Nil) return;
    resetVisited(G);
    dfs(N);
    cout << endl;
}
```

**main.cpp** (ganti dua baris cetak `Adjacency list graph` dan `PrintInfoGraph` dengan dua baris ini; bagian membuat graph sama seperti Soal 1):

```C++
// main.cpp
    cout << "DFS dari A : ";
    PrintDFS(G, FindNode(G, 'A'));
```

### Output Unguided 2 :

##### Output 1
![Output-14-2.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul14_Haidar_Zacky/blob/358fea27f896bbaaf66a399a12984b429746a368/Output-14-2.png)

**Penjelasan Singkat:**
Soal 2 menambahkan prosedur `PrintDFS` pada ADT soal 1. Penelusuran dimulai dari node A dan bergerak sedalam mungkin sebelum mundur.

**Alur Kode:**
*   **`resetVisited`** (fungsi bantu): mengembalikan semua `visited` ke 0 agar penelusuran bisa dijalankan berkali-kali.
*   **`dfs`** (fungsi bantu, rekursif): menandai node yang sedang dikunjungi, mencetaknya, lalu memanggil dirinya sendiri untuk setiap tetangga yang belum dikunjungi. Saat tidak ada tetangga baru, fungsi selesai dan otomatis kembali ke node sebelumnya (*backtracking*).
*   **`PrintDFS`**: memeriksa node awal, mereset penanda, lalu memanggil `dfs`.

**Poin Penting:** Hasilnya `A B D H E F C G`, sama dengan contoh pada modul. Jalurnya: A, lalu B, lalu D, lalu H (sampai ujung), lalu mundur ke H dan lanjut ke E dan F. Dari F bergerak ke C dan terakhir G. Rekursif dipilih karena lebih singkat daripada memakai stack sendiri, dan hasilnya sama.


### Unguided 3 : Penelusuran BFS

**Soal:**

Buatlah prosedur untuk menampilkan hasil penelusuran BFS (pada modul tertulis DFS, tetapi prosedur yang diminta adalah PrintBFS).

```
prosedur PrintBFS (Graph G, adrNode N);
```

**Jawaban:**

Kode Soal 3 sama dengan Soal 2, hanya ditambah bagian berikut (file yang tidak disebut tidak berubah):

**graph.h** (tambah satu prototipe di bawah `PrintDFS`):

```C++
// graph.h
void PrintBFS(Graph G, adrNode N);
```

**graph.cpp** (tambah satu baris `#include` di bagian paling atas):

```C++
// graph.cpp
#include <queue>
```

**graph.cpp** (tambah satu fungsi di bagian paling bawah):

```C++
// graph.cpp
void PrintBFS(Graph G, adrNode N) {
    if (N == Nil) return;
    resetVisited(G);
    queue<adrNode> Q;
    N->visited = 1;
    Q.push(N);
    while (!Q.empty()) {
        adrNode X = Q.front();
        Q.pop();
        cout << X->info << " ";
        for (adrEdge E = X->firstEdge; E != Nil; E = E->Next)
            if (!E->Node->visited) {
                E->Node->visited = 1;
                Q.push(E->Node);
            }
    }
    cout << endl;
}
```

**main.cpp** (tambah dua baris BFS ini tepat sebelum baris `cout << "DFS dari A : ";`):

```C++
// main.cpp
    cout << "BFS dari A : ";
    PrintBFS(G, FindNode(G, 'A'));
```

### Output Unguided 3 :

##### Output 1
![Output-14-3.jpg](https://github.com/HaidarZackk/Struktur_Data_Modul14_Haidar_Zacky/blob/358fea27f896bbaaf66a399a12984b429746a368/Output-14-3.png)

**Penjelasan Singkat:**
Soal 3 menambahkan prosedur `PrintBFS` yang menelusuri graph melebar, level demi level, dimulai dari node A. Pada `main`, hasil BFS dan DFS ditampilkan berdampingan agar mudah dibandingkan.

**Alur Kode:**
*   **`PrintBFS`**:
    *   Node awal ditandai `visited` lalu dimasukkan ke `queue`.
    *   Selama antrean belum kosong, ambil node paling depan, cetak, lalu masukkan semua tetangganya yang belum ditandai ke antrean (dan tandai saat itu juga).
    *   Penanda diberikan saat node **masuk** antrean agar node yang sama tidak masuk dua kali.
*   **`graph.h` dan `main.cpp`**: Ditambah prototipe `PrintBFS` dan pemanggilannya.

**Poin Penting:** Hasilnya `A B C D E F G H`, sama dengan contoh pada modul. Urutannya melebar: A (level 0), lalu B dan C (level 1), lalu D, E, F, G (level 2), dan H terakhir (level 3). Berbeda dengan DFS yang masuk dalam ke satu jalur lebih dulu.

## Kesimpulan

Berdasarkan praktikum Modul 14 tentang Graph, diperoleh kesimpulan berikut:

1. **Konsep Graph:**
    *   Graph terdiri dari **node** dan **edge** yang menghubungkan node.
    *   Graph berarah punya edge dengan arah, sedangkan pada graph tidak berarah edge berlaku dua arah [1].

2. **Representasi Graph:**

    | Cara | Kelebihan | Kekurangan |
    |---|---|---|
    | Array 2 dimensi | Mudah dibuat, cek hubungan dua node cepat | Boros memori bila edge sedikit |
    | Multi linked list | Hemat memori, ukuran bisa bertambah | Mencari hubungan harus menelusuri list |

    Praktikum ini memakai multi linked list: list induk berisi node dan list anak berisi edge [2][5].

3. **Operasi pada Graph (Guided):**
    *   `ConnectNode` pada graph tidak berarah membuat **dua** edge (bolak-balik).
    *   `DeleteNode` harus menghapus edge yang **menuju** node itu dan edge yang **keluar** dari node itu, baru node-nya.
    *   Sebelum penelusuran, penanda `visited` harus direset.

4. **Unguided:** ADT graph tidak berarah berhasil dibuat beserta `PrintDFS` dan `PrintBFS`. Hasil pada graph 8 node sesuai contoh modul.

5. **BFS dibanding DFS:**

    | | BFS | DFS |
    |---|---|---|
    | Cara menelusuri | Melebar (level demi level) | Mendalam (satu jalur sampai buntu) |
    | Alat bantu | Queue (FIFO) | Stack (LIFO) atau rekursif |
    | Hasil pada graph soal | A B C D E F G H | A B D H E F C G |
    | Cocok untuk | Mencari jalur dengan jumlah langkah paling sedikit | Menjelajah satu jalur sampai tuntas |
    | Waktu | O(V + E) | O(V + E) |

    Perbedaan keduanya dibahas pula pada penelitian pencarian rute [2][3].

6. **Hal Teknis yang Perlu Diperhatikan:**
    *   Urutan penghubungan edge memengaruhi urutan hasil BFS dan DFS.
    *   Tandai node sebagai `visited` agar tidak dikunjungi berulang, terutama bila graph punya lingkaran.
    *   Penelusuran hanya menjangkau node yang terhubung dengan node awal. Node yang terpisah dari graph tidak ikut tercetak.
    *   Jangan lupa melepas memori edge dan node saat menghapus.

7. **Kelebihan dan Batasan:** Graph cocok untuk data berhubungan, seperti jaringan jalan atau halaman web [3][4]. Penelitian tentang pola pohon pencarian yang dihasilkan BFS dan DFS juga masih terus dilakukan [6].

## Referensi

[1] Modul Praktikum Struktur Data. (n.d.). *Modul 14: Graph*. Fakultas Informatika, Telkom University (Informatics Lab).

[2] Prasetyo, T. B., Sintiari, N. L. D., & Telaumbanua, K. (2026). Analisis komparatif pola traversal BFS dan DFS pada graf jaringan jalan nyata untuk sistem distribusi kurir. *Jurnal Sifo Mikroskil (JSM), 27*(1), 127–146. https://doi.org/10.55601/jsm.v27i1.1941

[3] Tobing, F. L., Tobing, F. A. T., & Prayogo. (2022). Analisis perbandingan algoritma DFS, BFS dan Dijkstra untuk menentukan rute terpendek pada peta geografis. *Jurnal Widya, 3*(1), 59–67. https://jurnal.amikwidyaloka.ac.id/index.php/awl/article/download/83/52

[4] Mustaqim, A., Dinova, D. B., Fadhilah, M. S., Seivany, R. A., Prasetiyo, B., & Muslim, M. A. (2024). Optimizing the implementation of the BFS and DFS algorithms using the web crawler method on the Kumparan site. *Journal of Soft Computing Exploration, 5*(2), 200–206. https://doi.org/10.52465/joscex.v5i2.309

[5] Setiyawan, R. D., Hermawan, D., Abdillah, A. F., Mujayanah, A., & Vindua, R. (2024). Penggunaan struktur data stack dalam pemrograman C++ dengan pendekatan array dan linked list. *JUTECH: Journal Education and Technology, 5*(2), 484–498. https://doi.org/10.31932/jutech.v5i2.4263

[6] Scheffler, R. (2022). On the recognition of search trees generated by BFS and DFS. *Theoretical Computer Science, 936*, 116–128. https://doi.org/10.1016/j.tcs.2022.09.018
