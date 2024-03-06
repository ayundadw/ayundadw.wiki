#Algorithm adalah serangkaian langkah-langkah terstruktur yang dirancang untuk menyelesaikan suatu masalah atau menyelesaikan tugas tertentu. Dalam pemrograman dan ilmu komputer, algoritma berperan sebagai panduan untuk menyelesaikan suatu masalah dengan cara yang terorganisir dan efisien.Buku ini akan membahas sejumlah algoritma yang sengaja dipilih karena beberapa alasan. Alasan pertama adalah karena algoritma tersebut cepat. Lalu karena algoritma tersebut juga menyelesaikan problem – problem yang cukup menarik atau kombinasi dari keduanya. Algoritma yang disertakan dalam text book ini dapat dibilang sebagai algoritma yang cukup populer, maka hampir bisa dipastikan implementasi dari algoritma tersebut juga tersedia dalam bahasa pemrograman yang menjadi favorit bagi semuanya.Text book ini lebih menerapkan dalam penggunaan bahasa pemrograman pada pyhton.

#Binary search adalah algoritma pencarian yang digunakan untuk menemukan posisi suatu elemen tertentu dalam sebuah daftar atau array yang terurut secara teratur. Algoritma ini bekerja dengan membagi daftar menjadi dua bagian setiap kali pencarian dilakukan, kemudian membandingkan elemen tengah dengan elemen yang dicari. Jika elemen tengah sama dengan elemen yang dicari, pencarian selesai. Jika tidak, algoritma memutuskan bagian mana dari daftar yang harus diproses berikutnya berdasarkan hasil perbandingan. Proses ini diulang sampai elemen yang dicari ditemukan atau tidak ada lagi bagian yang tersisa untuk diproses. Binary search sangat efisien untuk daftar yang besar karena mengurangi jumlah langkah yang diperlukan untuk menemukan elemen yang diinginkan secara signifikan. Kompleksitas waktu binary search adalah O(log n), di mana n adalah jumlah elemen dalam daftar.


Simple search example:
Simple search, juga dikenal sebagai linear search, adalah algoritma pencarian sederhana yang memeriksa setiap elemen dalam daftar atau array secara berurutan untuk menemukan elemen yang dicari. Berikut adalah contoh sederhana penggunaan simple search dalam Python:
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i  # Mengembalikan indeks elemen jika ditemukan
    return -1  # Mengembalikan -1 jika elemen tidak ditemukan

# Contoh penggunaan simple search
data = [4, 2, 7, 1, 9, 5]
target = 7
result = linear_search(data, target)
if result != -1:
    print(f"Elemen {target} ditemukan pada indeks ke-{result}.")
else:
    print(f"Elemen {target} tidak ditemukan dalam daftar.")
Dalam contoh di atas, kita memiliki fungsi linear_search yang menerima sebuah array arr dan elemen target target. Fungsi tersebut melakukan iterasi melalui setiap elemen dalam array menggunakan loop for, dan memeriksa apakah setiap elemen sama dengan elemen target. Jika ditemukan, fungsi akan mengembalikan indeks elemen tersebut. Jika tidak ditemukan, fungsi akan mengembalikan -1. Kemudian, kita menggunakan fungsi tersebut untuk mencari elemen tertentu dalam array data, dan mencetak hasilnya.Perlu diperhatikan bahwa simple search biasanya kurang efisien daripada algoritma pencarian lainnya seperti binary search, terutama untuk data yang besar.

Binary search adalah algoritma pencarian yang sangat efisien karena mengurangi jumlah langkah yang diperlukan untuk menemukan elemen yang diinginkan secara signifikan, terutama untuk daftar yang besar. Berikut adalah penjelasan tentang kinerja binary search:
1.Logaritmik Time Complexity: Kompleksitas waktu dari binary search adalah O(log n), di mana n adalah jumlah elemen dalam daftar. Artinya, waktu yang dibutuhkan untuk menemukan elemen dalam daftar meningkat secara logaritmik seiring dengan peningkatan jumlah elemen dalam daftar. Ini berbeda dengan simple search yang memiliki kompleksitas waktu O(n), di mana setiap elemen harus diperiksa satu per satu secara berurutan.

2.Pembagian Data Secara Efisien: Binary search bekerja dengan membagi daftar menjadi dua bagian setiap kali pencarian dilakukan. Dengan demikian, setiap langkah pencarian mengurangi jumlah elemen yang harus diperiksa menjadi setengah dari langkah sebelumnya. Hal ini menyebabkan binary search memiliki pertumbuhan waktu yang relatif lambat, bahkan untuk daftar yang sangat besar.

3.Menggunakan Sifat Daftar Terurut: Binary search memerlukan daftar untuk disusun secara terurut sebelum pencarian dilakukan. Namun, dengan menggunakan sifat ini, binary search dapat secara efisien memutuskan bagian mana dari daftar yang harus diproses berikutnya berdasarkan perbandingan dengan elemen tengah, mengurangi jumlah langkah yang diperlukan untuk menemukan elemen yang dicari.

4.Keunggulan untuk Daftar yang Besar: Keunggulan utama dari binary search terletak pada kinerjanya untuk daftar yang besar. Meskipun memerlukan pengurutan awal, algoritma ini dapat menemukan elemen dalam daftar besar dalam jumlah langkah yang relatif sedikit, memungkinkan waktu eksekusi yang cepat dan efisien.

Dengan demikian, binary search merupakan algoritma pencarian yang sangat efisien, terutama ketika digunakan untuk daftar yang besar. Dengan menggunakan pendekatan logaritmik untuk membagi dan mengecek data, binary search mengurangi jumlah langkah yang diperlukan untuk menemukan elemen yang dicari, membuatnya menjadi pilihan yang baik dalam situasi di mana kinerja dan efisiensi adalah faktor penting.

#Kinerja Pencarian Biner
Ini adalah pencarian biner. Kita baru saja mempelajari algoritma pertama kita.Inilah berapa banyak angka yang dapat Anda hilangkan setiap saat.
Misalkan kita memiliki array berikut:
[2, 4, 7, 10, 13, 15, 18, 20, 23, 25]

Langkah 1: Pertama, kita bandingkan elemen tengah array dengan elemen yang dicari, yaitu 15.
Elemen tengah adalah 13, yang kurang dari 15.
Karena array terurut, kita tahu bahwa elemen 15 harus berada di bagian kanan dari elemen tengah.

Langkah 2: Kita fokus pada setengah kanan dari array, yaitu [15, 18, 20, 23, 25].
Elemen tengah adalah 20, yang lebih besar dari 15.
Kita tahu bahwa elemen 15 harus berada di bagian kiri dari elemen tengah ini.

Langkah 3: Kita fokus pada setengah kiri dari array, yaitu [15, 18].
Elemen tengah adalah 15, yang sama dengan elemen yang dicari.
Kita telah menemukan elemen yang dicari.

Dengan demikian, kita telah menemukan elemen 15 dalam array menggunakan binary search. Proses ini memerlukan hanya tiga langkah, bahkan untuk array dengan 10 elemen. Jumlah langkah yang diperlukan meningkat secara logaritmik dengan peningkatan ukuran array, menjadikan binary search algoritma pencarian yang sangat efisien untuk data yang besar.

Logaritma
Logaritma adalah fungsi matematika yang merupakan kebalikan dari fungsi eksponensial. Dalam matematika, logaritma didefinisikan sebagai pangkat yang diperlukan untuk menghasilkan sebuah bilangan tertentu, yang disebut argumen, dari pangkat basis tertentu.Saat kita mencari suatu elemen menggunakan pencarian sederhana, dalam kasus terburuk kita mungkin harus melihat setiap elemen. Jadi untuk daftar 8 angka, kita harus memeriksa paling banyak 8 angka.Untuk pencarian biner, kita harus memeriksa elemen log n dalam kasus terburuk. Untuk daftar 8 elemen, log 8 = 3, karena 2^3 = 8. Jadi untuk daftar 8 angka, Anda harus memeriksa paling banyak 3 angka. 

#pencarian biner dalam pyhton:
Berikut adalah contoh implementasi pencarian biner (binary search) dalam Python:
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2  # Menentukan indeks tengah
        
        # Jika elemen tengah adalah elemen yang dicari, kembalikan indeksnya
        if arr[mid] == target:
            return mid
        
        # Jika elemen tengah lebih kecil dari elemen yang dicari, perbesar rentang ke kanan
        elif arr[mid] < target:
            left = mid + 1
        
        # Jika elemen tengah lebih besar dari elemen yang dicari, perkecil rentang ke kiri
        else:
            right = mid - 1
    
    # Jika elemen tidak ditemukan dalam daftar, kembalikan -1
    return -1

# Contoh penggunaan binary search
data = [2, 4, 7, 10, 13, 15, 18, 20, 23, 25]
target = 15
result = binary_search(data, target)

if result != -1:
    print(f"Elemen {target} ditemukan pada indeks ke-{result}.")
else:
    print(f"Elemen {target} tidak ditemukan dalam daftar.")

Dalam contoh di atas, kita mendefinisikan sebuah fungsi binary_search yang menerima sebuah array arr yang sudah diurutkan secara terurut dan elemen target yang ingin dicari. Fungsi ini menggunakan pendekatan iteratif untuk melakukan pencarian biner. Kita mulai dengan menginisialisasi dua pointer, yaitu left dan right, yang menandai rentang pencarian dalam array. Selama rentang pencarian belum habis (ketika left masih kurang dari atau sama dengan right), kita menghitung indeks tengah dari rentang tersebut dengan menggunakan rumus (left + right) // 2, lalu membandingkan elemen tengah dengan elemen target. Jika elemen tengah sama dengan elemen target, kita mengembalikan indeksnya. Jika elemen tengah lebih kecil dari elemen target, kita perbesar rentang pencarian ke kanan dengan memindahkan pointer left ke indeks tengah + 1. Jika elemen tengah lebih besar dari elemen target, kita perkecil rentang pencarian ke kiri dengan memindahkan pointer right ke indeks tengah - 1. Proses ini diulang hingga elemen ditemukan atau rentang pencarian habis. Jika elemen tidak ditemukan dalam daftar, kita mengembalikan -1.
Kemudian kita menggunakan fungsi binary_search untuk mencari elemen tertentu dalam array data, dan mencetak hasilnya.
