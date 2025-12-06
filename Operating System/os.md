# İşletim Sistemi Temelleri (OS Basics)

## 1. Kernel nedir?
Kernel (çekirdek), işletim sisteminin kalbidir. Donanım ile yazılımlar arasındaki tüm iletişimi yöneten en düşük seviyeli yazılımdır.

5 adet temel görevi bulunur.

Bunlar; Sistem kaynaklarını yönetmek (CPU, bellek, disk, IO), Process (süreç) oluşturma/silme işlemlerini yapmak, Bellek adreslerini yönetmek, Cihaz sürücüleri üzerinden donanımlara erişimi kontrol etmek ve güvenlik, kullanıcı izinleri, interrupt yönetimi gibi kritik işleri yürütmektir.

Kernel türleri; Monolithic Kernel, Microkernel ve Hybrid Kernel. 


## 2. Süreç (process) – iş parçacığı (thread) farkı
Süreç process: Çalışan bir programın tamamen bağımsız örneğidir.
Kendine ait bellek alanı vardır.Process’ler birbirinin hafızasına erişemez.Bir process çökerse diğerini etkilemez.

Thread (İş Parçacığı): Bir process içinde çalışan daha küçük yürütme birimleridir. Aynı process içindeki thread’ler aynı belleği paylaşır.Daha hızlı oluşturulur ve daha az kaynak tüketir. Bir thread çökerse çoğu zaman process de çöker.

Kısaca process ev , thread evin içindeki odalar diyebiliriz.


## 3. Bellek yönetimi (Memory Management) nasıl yapılır?
İşletim sistemi bellek yönetimini 4 yöntemle yapar:

Sanal Bellek (Virtual Memory): Programların fiziksel RAM’den bağımsız bir adres alanı olur. Her process’e izole bir 0 → N adres aralığı verilir. Güvenlik ve kararlılık sağlar.

Sayfalama (Paging): Bellek küçük bloklara bölünür:
Page (process tarafı) ve Frame (RAM tarafı). OS, hangi sayfanın hangi frame’de olduğunu page table ile takip eder.

Swap (Disk Tabanlı Bellek): RAM dolduğunda kullanılmayan sayfalar diske taşınır (swap area).
RAM + disk birleşince sanal bellek olur.

Allocation (Tahsis): Hangi process’e ne kadar bellek verileceğini kernel belirler.Heap, stack, code, data segment… hepsi kernel tarafından yönetilir.


## 4.CPU zamanlayıcıları (CPU Schedulers)
CPU zamanlayıcıları, hangi process’in/ thread’in hangi sırayla, ne kadar süre CPU’da çalışacağını belirleyen algoritmalardır.

Görevleri arasında, CPU kullanımını maksimum yapmak, Adaleti sağlamak, Gerçek zamanlı süreçlere öncelik vermek ve Response time ve throughput’u optimize etmek bulunur.

Yaygın CPU scheduling algoritmaları:
1- FCFS (First Come First Served) – ilk gelen ilk çalışır
2- SJF (Shortest Job First) – en kısa iş önce
3- Round Robin (RR) – zaman dilimli, adil
4- Priority Scheduling – öncelik değerine göre
5- Multilevel Queue / Feedback Queue – karma, modern OS’lerin kullandığı