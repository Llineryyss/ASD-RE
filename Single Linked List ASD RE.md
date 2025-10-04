---
tags:
  - struktur-data
  - pemrograman
  - cpp
  - sll
creation-date: 2025-10-03
---
# ⛓️ Memahami Single Linked List (SLL)

**Single Linked List** adalah sebuah [[Struktur Data|struktur data]] fundamental yang menyimpan data dalam urutan `node` (simpul) yang saling terhubung. Berbeda dengan [[Array]], ukurannya bersifat dinamis, serta proses penambahan atau penghapusan elemennya bisa jauh lebih efisien.

> [!tip] Analogi: Gerbong Kereta 🚂
> Bayangkan sebuah *linked list* sebagai rangkaian kereta api.
> - **Node**: Setiap `gerbong` adalah sebuah **node**.
> - **Data**: `Muatan` (penumpang/barang) di dalam gerbong adalah **data**.
> - **Pointer Next**: `Sambungan` yang menghubungkan satu gerbong ke gerbong berikutnya adalah **pointer**.
> - **Head**: `Lokomotif` adalah **head**, sebuah penunjuk khusus yang memberitahu kita di mana rangkaian kereta dimulai.
> - **NULL**: Gerbong terakhir tidak terhubung ke gerbong lain, jadi "sambungan"-nya menunjuk ke `NULL` (kosong/tidak ada).

---
# Perbandingan Metode Implementasi Node SLL

Berikut adalah tabel perbandingan antara `struct`, `class`, dan `array` untuk mendefinisikan *node* dalam implementasi *Single Linked List* di C++.

| Metode             | Kelebihan 👍                                                           | Kekurangan 👎                                                         | Kapan Digunakan 🚀                                                                                          |
| :----------------- | :--------------------------------------------------------------------- | :-------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **`struct`**       | Sederhana, *default public* sangat cocok untuk struktur data.          | Kurang menekankan konsep enkapsulasi.                                 | Paling umum untuk implementasi SLL yang cepat dan sederhana di C++.                                         |
| **`class`**        | Mendukung penuh OOP (enkapsulasi, constructor, method).                | Sedikit lebih *verbose* (perlu menulis keyword `public`).             | Saat membangun sistem yang lebih besar dan berorientasi objek.                                              |
| **Array & Indeks** | Tidak ada alokasi memori dinamis per node, potensi *cache* lebih baik. | Ukuran terbatas (statis), manajemen "memori" internal lebih kompleks. | Untuk kebutuhan khusus, seperti di lingkungan *embedded systems* atau saat alokasi dinamis ingin dihindari. |

---
## 🏗️ Anatomi Sebuah Node

Node adalah unit pembangun dasar dari sebuah *linked list*. Setiap node terdiri dari dua bagian.

1.  **Data (`info`)**: Nilai yang ingin kita simpan (misalnya: angka, tulisan, dll.).
2.  **Pointer Next (`next`)**: Sebuah alamat yang menunjuk ke node berikutnya dalam rangkaian. Untuk node terakhir, pointer ini menunjuk ke `NULL`.

Secara visual, rangkaian beberapa node terlihat seperti ini:

```mermaid
graph LR
    subgraph List
        direction LR
        A[Data: 10<br>Next: &rarr;] --> B[Data: 20<br>Next: &rarr;]
        B --> C[Data: 30<br>Next: NULL]
    end
    Head --> A
```

### Representasi dalam C++

Dalam C++, kita merepresentasikan struktur ini menggunakan `struct`. Ini adalah cetak biru (blueprint) untuk setiap "gerbong" yang akan kita buat.

C++

```cpp
#include <iostream>
using namespace std;

// Cetak biru untuk sebuah Node (gerbong)
struct node {
    int data;           // Muatan data
    struct node *next;  // Pointer ke node selanjutnya
};
```

Seluruh list dikelola oleh satu pointer, yang biasa disebut `head`. `head` selalu menyimpan alamat dari node pertama. Jika `head` bernilai `NULL`, artinya list tersebut kosong.

## ✨ Operasi-Operasi Dasar pada SLL

Berikut adalah operasi-operasi fundamental yang dipecah satu per satu. Setiap bagian mencakup logika, visualisasi, dan kode C++.

<b>🖥️ displayList() - Mengecek Isi Rangkaian Kereta</b>

**Tujuan**: Menelusuri list dari `head` hingga akhir dan mencetak data dari setiap node.

**Logika**:

1. Buat sebuah pointer sementara yang dimulai dari `head`.
    
2. Selama pointer tersebut tidak `NULL`:
    
    - Cetak data dari node saat ini.
        
    - Pindahkan pointer ke node berikutnya (`temp = temp->next`).
        

**Kode**:

C++

```cpp
void displayList(struct node *head) {
    if (head == NULL) {
        cout << "[Kosong]" << endl;
        return;
    }
    struct node *temp = head;
    while (temp != NULL) {
        cout << temp->data << " -> ";
        temp = temp->next;
    }
    cout << "NULL" << endl;
}
```


<b>➕ insertLast() - Menambah Gerbong di Akhir</b>

**Tujuan**: Membuat node baru dan menyambungkannya di akhir rangkaian list.

**Logika**:

1. Buat sebuah node baru.
    
2. Jika list masih kosong, jadikan node baru ini sebagai `head`.
    
3. Jika tidak, telusuri list hingga menemukan node terakhir (node yang pointer `next`-nya `NULL`).
    
4. Ubah pointer `next` dari node terakhir tersebut agar menunjuk ke node baru kita.
    

**Visualisasi**:

``` mermaid
graph LR
    subgraph Sebelum
        A[10] --> B[20]
    end
    
    subgraph Sesudah
        A2[10] --> B2[20] --> C2[30]
    end
```

**Kode**:

C++

``` cpp
void insertLast(struct node **head, int newData) {
    struct node *newNode = new node();
    newNode->data = newData;
    newNode->next = NULL;

    if (*head == NULL) {
        *head = newNode;
        return;
    }

    struct node *last = *head;
    while (last->next != NULL) {
        last = last->next;
    }
    last->next = newNode;
}
```


<b>➕ insertFirst() - Menambah Gerbong di Depan</b>

**Tujuan**: Membuat node baru dan meletakkannya di awal list, menjadikannya sebagai `head` yang baru.

**Logika**:

1. Buat sebuah node baru.
    
2. Atur pointer `next` dari node baru ini agar menunjuk ke `head` yang lama.
    
3. Perbarui pointer `head` agar menunjuk ke node baru ini.

**Visualisasi**:

``` mermaid
graph LR
    subgraph Sebelum
        A[10] --> B[20]
    end
    
    subgraph Sesudah
        C2[5] --> A2[10] --> B2[20]
    end
```

**Kode**: C++

```cpp
void insertFirst(struct node **head, int newData) {
    struct node *newNode = new node();
    newNode->data = newData;
    newNode->next = *head; // Sambungkan ke gerbong pertama yg lama
    *head = newNode;       // Jadikan lokomotif menunjuk ke gerbong baru
}
```

<b>➖ deleteFirst() - Menghapus Gerbong Paling Depan</b>

**Tujuan**: Menghapus node pertama dalam list.

**Logika**:

1. Pastikan list tidak kosong.
    
2. Buat pointer sementara untuk menunjuk ke `head`.
    
3. Pindahkan pointer `head` ke node kedua (`head = head->next`).
    
4. Hapus node yang ditunjuk oleh pointer sementara.
    

**Visualisasi**:

``` mermaid
graph LR
    subgraph Sebelum
        A[5] --> B[10] --> C[20]
    end
    
    subgraph Sesudah
        B2[10] --> C2[20]
    end
```

**Kode**: C++

```cpp
void deleteFirst(struct node **head) {
    if (*head == NULL) return;
    
    struct node *temp = *head;
    *head = (*head)->next;
    delete temp;
}
```

<b>➖ deleteLast() - Menghapus Gerbong Paling Belakang</b>

**Tujuan**: Menghapus node paling akhir dalam list.

**Logika**:

1. Tangani kasus khusus: list kosong atau list hanya punya satu node.
    
2. Telusuri list dengan sebuah pointer hingga mencapai node **kedua dari terakhir**.
    
3. Hapus node terakhir (`second_last->next`).
    
4. Atur pointer `next` dari node kedua terakhir menjadi `NULL`.
    

**Visualisasi**:

``` mermaid

graph LR
    subgraph Sebelum
        A[10] --> B[20] --> C[30]
    end
    
    subgraph Sesudah
        A2[10] --> B2[20]
    end
```

**Kode**: C++

``` cpp
void deleteLast(struct node **head) {
    if (*head == NULL) return;
    
    if ((*head)->next == NULL) {
        delete *head;
        *head = NULL;
        return;
    }
    
    struct node *second_last = *head;
    while (second_last->next->next != NULL) {
        second_last = second_last->next;
    }
    
    delete second_last->next;
    second_last->next = NULL;
}
```

# KODE LENGKAP

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

//struct merupakan tipe data bentukan
struct Node{
    int data; //info
    //kalo data yang disimpan di info mau banyak
    //gunakan record
    Node* next; //address
};

Node* head = nullptr; //ini awalnya kosong

void insertAtBeginning(int value){
    //Membuat node baru (pesan ke memori) memori on demand
    Node* newNode = new Node; //newNode adalah variabel dari node
    newNode -> data = value;
    newNode -> next = head; //ini untuk menghubungkan dengan node lama
    head = newNode;
}

void insertAfter(int nodeSebelum, int newValue){
    Node* current = head;
    
    while(current != nullptr && current -> data != nodeSebelum){
        current = current->next;
    }
    
    //ternyata nodenya kosong
    if(current == nullptr){
        cout<<"Node dengan nilai "<<nodeSebelum<<" tidak ditemukan"<<endl;
        return;
    }
    
    Node* newNode = new Node;
    newNode -> data = newValue;
    newNode -> next = current -> next;
    
    current -> next = newNode;
    
    cout<<"node dengan nilai "<<newValue<< " telah berhasil disisipkan setelah " <<nodeSebelum<<endl;
}

void deteletFirstNode(){
    if(head == nullptr){
        cout<<"List Kosong, tidak ada yang bisa dihapus"<<endl;
    } 
    Node* temp = head;
    head = head -> next;
    delete temp;
    
    cout<<"Node pertama berhasil dihapus"<<endl;
}

void deleteAfter(int nodeSebelum){
    Node* current = head;
    
    //cek apakah list kosong
    while(current != nullptr && current -> data != nodeSebelum){
        current = current->next;
    }
    
    //cek apakah nilainya ada?
    if(current == nullptr){
        cout <<"Node dengan nilai "<<nodeSebelum<<" tidak ditemukan di list"<<endl;
    }
    
    //bagaimana jika tidak ada next nya?
    if(current -> next == nullptr){
        cout <<"Tidak ada node setelahnya " <<nodeSebelum<<endl;
    }
    
    Node* nodeToDelete = current -> next;
    
    current -> next = current -> next -> next;
    
    delete nodeToDelete;
    
    cout<<"Node setelah "<<nodeSebelum<< " berhasil dihapus"<<endl;
}

void printList(){
    Node* current = head;
    //gunakan perulangan while untuk memanggil
    //node satu per satu
    while (current != nullptr){
       cout << current -> data << " -> ";
       current = current ->next;
    }
    cout<<""<<endl;
}

void printAscending(){
    vector<int> values;
    Node* current = head;
    while(current != nullptr){
        values.push_back(current->data);
        current = current->next;
    }
    
    sort(values.begin(), values.end());
    
    cout<<"Data dalam urutan Ascending : ";
    for (int val : values) {
        cout<<val<<" -> ";
    }
    cout<<""<<endl;
}

int main(){
    
    insertAtBeginning(30);
    insertAtBeginning(25);
    insertAtBeginning(18);
    printList();
    
    insertAfter(30, 11);
    printList();
    
    insertAfter(25, 19);
    printList();
    
    insertAfter(11, 22);
    printList();
    
    deteletFirstNode();
    printList();
    
    deleteAfter(19);
    printList();
    
    printAscending();
    
    return 0;
}
```
[!summary] Poin-Poin Penting

- **Ukuran Dinamis**: _Linked list_ bisa bertambah atau berkurang ukurannya sesuai kebutuhan. Anda tidak perlu menentukan ukurannya di awal.
    
- **Penyisipan/Penghapusan yang Efisien**: Menambah atau menghapus node, terutama di bagian awal, sangatlah cepat (kompleksitas O(1)) karena hanya melibatkan perubahan beberapa pointer, tidak seperti array yang mungkin perlu menggeser banyak elemen.
    
- **Penggunaan Memori**: Node disimpan di mana pun ada ruang kosong di memori; lokasinya tidak harus berurutan seperti elemen array. Ini dikelola oleh [[Pointer di C++]].

### **Latihan Praktikum Algoritma & Struktur Data [1]**

### **Visualisasi dan Implementasi Single Linked List**

**Batas Waktu Pengumpulan:** [Kamis, 9 Oktober 2025. pukul 23.59] **Format Laporan:** `NIM_TugasASD[1].pdf`

---

#### **I. Tujuan Latihan** 🎯

1. Mahasiswa mampu memvisualisasikan status dan perubahan pada _Single Linked List_ (SLL) setelah setiap operasi.
    
2. Mahasiswa mampu mengimplementasikan operasi-operasi dasar SLL (penambahan, penghapusan, dan penampilan data) dalam bahasa pemrograman C++.
    
3. Mahasiswa mampu menyusun laporan praktikum yang terstruktur dan sistematis.
    

---

#### **II. Skenario Kasus** 📚

Anda diminta untuk membuat simulasi sistem pengelolaan data untuk kode unik buku di sebuah rak pajangan (_display_) perpustakaan. Setiap kali buku baru datang, kodenya akan ditambahkan ke dalam daftar. Jika ada buku yang diambil, kodenya akan dihapus.

Data yang akan kita kelola adalah **ID Buku** (berupa `integer`). Gunakan konsep **Single Linked List** untuk menyelesaikan masalah ini.

---

#### **III. Tugas Praktikum**

Latihan ini terdiri dari dua bagian utama yang saling berhubungan: **Visualisasi Manual** dan **Implementasi Kode**.

### **Bagian 1: Analisis dan Visualisasi Manual** ✍️

Sebelum menulis kode, Anda harus memahami alur perubahan pada SLL. Gambarkan (boleh dengan tangan di kertas lalu difoto, atau menggunakan aplikasi diagram) kondisi _linked list_ setelah **setiap operasi** di bawah ini.

Pastikan setiap gambar menunjukkan:

- Pointer `head`.
    
- Setiap `node` yang ada.
    
- Nilai `data` dan pointer `next` di dalam setiap `node`.
    
- Gambarkan dengan jelas ke mana pointer `next` menunjuk (termasuk ke `NULL`).
    

**Urutan Operasi:**

1. **Kondisi Awal**: Rak buku masih kosong. (`head` menunjuk ke `NULL`).
    
2. **Operasi 1**: Buku baru dengan ID `25` diletakkan di rak. (**Gunakan `insertLast`**).
    
3. **Operasi 2**: Buku baru dengan ID `40` diletakkan di rak. (**Gunakan `insertLast`**).
    
4. **Operasi 3**: Buku edisi spesial dengan ID `10` datang dan harus diletakkan di paling depan agar mudah terlihat. (**Gunakan `insertFirst`**).
    
5. **Operasi 4**: Buku yang pertama kali masuk (ID `25`) dipinjam oleh pengunjung. (**Cari dan hapus node dengan data 25**). _Petunjuk: Ini membutuhkan operasi `deleteAfter` setelah menemukan node sebelumnya_.
    
6. **Operasi 5**: Buku yang berada di paling depan (ID `10`) ternyata salah cetak dan ditarik kembali. (**Gunakan `deleteFirst`**).
    
7. **Operasi 6**: Buku terakhir di rak (ID `40`) terjual. (**Gunakan `deleteLast`**).
    

### **Bagian 2: Implementasi Program C++** 💻

Setelah Anda memahami alurnya secara visual, sekarang implementasikan dalam sebuah program C++.

**Ketentuan Program:**

1. Buat program C++ lengkap yang melakukan **keenam operasi** di atas secara berurutan.
    
2. Program harus memiliki fungsi-fungsi dasar SLL yang sudah kita pelajari:
    
    - `struct node` atau `class Node`.
        
    - `displayList()`
        
    - `insertFirst()`
        
    - `insertLast()`
        
    - `deleteFirst()`
        
    - `deleteLast()`
        
    - `deleteAfter()` (jika diperlukan untuk operasi no. 4).
        
3. Setiap kali sebuah operasi selesai dijalankan, panggil fungsi `displayList()` untuk menampilkan kondisi terkini dari _linked list_ tersebut.
    
4. Berikan keterangan teks pada output untuk setiap langkah. Contoh:
    
    ``` output
    --- Program Simulasi Rak Buku ---
    Kondisi Awal:
    [Kosong]
    
    >> Operasi 1: insertLast(25)
    List saat ini: 25 -> NULL
    
    >> Operasi 2: insertLast(40)
    List saat ini: 25 -> 40 -> NULL
    
    ... dan seterusnya ...
    ```
    

---

#### **IV. Format Laporan** 📄

Susun hasil pekerjaan Anda dalam sebuah laporan dengan format file **NIM_TugasASD[1].pdf**. Laporan harus berisi:

1. **Halaman Judul**
    
    - Judul Latihan
        
    - Nama Lengkap
        
    - NIM (Nomor Induk Mahasiswa)
        
    - Kelas
        
2. **Bab 1: Hasil Visualisasi**
    
    - Sajikan gambar-gambar hasil analisis manual Anda dari **Bagian 1** secara berurutan, dari kondisi awal hingga kondisi setelah operasi keenam.
        
    - Beri keterangan singkat untuk setiap gambar (misal: "Setelah Operasi 1: insertLast(25)").
        
3. **Bab 2: Kode Program**
    
    - Salin-tempel (copy-paste) seluruh kode sumber (source code) C++ Anda dari **Bagian 2**.
        
    - Pastikan kode diberi komentar seperlunya untuk menjelaskan bagian-bagian yang penting.
        
4. **Bab 3: Hasil Eksekusi Program**
    
    - _Screenshot_ (tangkapan layar) dari _output console_ program Anda saat dijalankan.
        
    - Pastikan _screenshot_ menampilkan seluruh proses dari awal hingga akhir, sesuai dengan yang diminta di **Bagian 2**.
        

**Selamat Mengerjakan!**