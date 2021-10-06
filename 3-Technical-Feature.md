# 3. Technical Feature  

## 3.1 Tap to Collect Gold
Player dapat men-*tap* ikon koin pada layar untuk mendapatkan tambahan gold. Banyak gold yang didapat setiap *tap* adalah total *output* gold setiap *resource* yang sudah ter-*unlock*. Output setiap *resource* dihitung dengan rumus `BaseOutput * level`.
### 3.1.1 Implementation 1 - Button  
Membuat button pada canvas ditambah script untuk menambah gold.  
### 3.1.2 Implementation 1 - Tap Area
Membuat game object Tap Area dari EmptyGameObject yang ditambah component Sprite dan Script. Objek Tap Area kemudian ditambahkan event listener `OnPointerDown` untuk trigger penambahan gold.  
### 3.1.3 Selected Implementation
Penggunaan Tap Area dipilih karena lebih fleksibel, selain itu objek tap area untuk menambah gold bukan komponen UI button yang sebenarnya.    


## 3.2 Auto Collect Gold  
Player akan mendapatkan gold secara otomatis di setiap detik. Jumlah gold yang didapatkan per detik sebesar 10% dari output gold normal (dengan tap koin)  
### 3.2.1 Implementation 1 - Game Manager  
Game manager akan mengeksekusi fungsi auto-collect setiap detik. Dalam fungsi tersebut dapat berisi menghitung jumlah gold yang didapat lalu tambahkan ke property total gold pada game manager.  
### 3.2.2 Selected Implementation  
Karena property total gold memiliki access private maka eksekusi auto-collect harus dilakukan di dalam Game Manager.  


## 3.3 Unlock Resource
*Resource* dalam game ini ada 4 macam:
 * Click
 * Pegawai Magang
 * Developer
 * Manager  

Di awal permainan hanya resource Click yang terbuka. Resource lain dapat di-unlock menggunakan gold yang dimiliki, jika jumlah gold cukup.
### 3.3.1 Implementation 1 - Active/Deactive Game Object
Setiap resource unlock cost merupakan game object sehingga ketika game object tersebut active maka resource yang mewakili game object resource unlock cost tersebut akan ter-unlock.  
### 3.3.2 Implementation 2 - Spawn One by One
Setiap resource baru akan dibentuk saat gold pemain mencukupi.
### 3.3.3 Selected Implementation
Fitur unlock resource akan menggunakan implementasi 1 karena lebih efisien untuk membentuk semua resources sekaligus dan tinggal memanfaatkan activate/deactivate.  

## 3.4 Upgrade Level Resource
Setiap resource dapat diupgrade level-nya untuk meningkatkan pemasukan gold.  
### 3.4.1 Implementation 1 - Private Property
Tingkat level disimpan di dalam property pada kelas masing-masing resource dengan access private. Setiap button "Upgrade" diklik maka level dinaikkan satu. 
### 3.4.2 Selected Implementation
Menggunakan private property sehingga level tidak dapat diubah oleh kelas lain.  

## 3.5 Achievement
Player akan mendapatkan achievement pop-up setiap kali unlock resource baru.
### 3.5.1 Implementation 1 - Achievement Singleton Class
Buat singleton untuk meng-handle ketika player unlock resource baru.
### 3.5.2 Selected Implementation
Untuk meng-handle achievement hanya diperlukan satu instance saja, oleh karena itu gunakan singleton.

## 3.6 Local Save Game
Semua progress player akan disimpan di sebuah file save game, sehingga ketika game keluar progress tidak di-reset.
### 3.6.1 Implementation 1 - PlayerPrefs
PlayerPrefs dapat digunakan untuk menyimpan save game.
### 3.6.2 Implementation 2 - File
Buat file save game secara manual sehingga dapat dienkripsi dengan metode apapun.
### 3.6.3 Selected Implementation
Save game akan menggunakan PlayerPrefs, karena lebih cepat pengerjaannya dan sudah didukung oleh Unity.

## 3.7 Cloud Save Game
Save game lokal akan dikirim ke server cloud.
### 3.7.1 Implementation 1 - Firebase
File save game akan dikirim ke Storage Firebase. Implementasi ini memerlukan Firebase Unity SDK.
### 3.7.2 Implementation 2 - Setup server sendiri
File save game akan disimpan di server buatan sendiri.
### 3.7.3 Selected Implementation
File save game akan disimpan di Storage Firebase, karena lebih mudah implementasinya ditambah tersedianya plugin Firebase untuk Unity.
