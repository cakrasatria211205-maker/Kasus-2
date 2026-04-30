Baris 1: Import random buat kebutuhan acak di algoritma
Baris 2: Import matplotlib buat nampilin grafik

Baris 6–14: Data barang berisi nama, berat, dan nilai (value)
Baris 16: Batas maksimal berat yang boleh dibawa

Baris 18: Jumlah individu dalam populasi
Baris 19: Jumlah generasi (berapa lama evolusi jalan)
Baris 20: Peluang mutasi
Baris 21: Jumlah individu terbaik yang dipertahankan (elitism)

Baris 26–27: Fungsi buat bikin 1 individu (isi 0/1 buat milih barang)
Baris 30–31: Fungsi buat bikin populasi awal

Baris 36–37: Nyiapin variabel total berat & total nilai
Baris 39–43: Loop buat ngecek barang yang dipilih lalu dijumlahin
Baris 46–47: Kalau berat melebihi batas, langsung dianggap jelek (0)
Baris 49: Balikin total nilai sebagai fitness

Baris 54–55: Seleksi pakai cara ambil 3 acak lalu pilih yang terbaik

Baris 60: Nentuin titik potong crossover
Baris 61: Gabung gen parent jadi anak baru

Baris 66–69: Mutasi gen (0 ↔ 1) berdasarkan peluang
Baris 70: Balikin individu hasil mutasi

Baris 75–77: Nyiapin variabel untuk hasil decode
Baris 79–83: Ambil barang yang kepilih + hitung total berat & nilai
Baris 85: Balikin hasil decode

Baris 90: Mulai dengan populasi awal
Baris 92–93: Nyiapin list buat nyimpen best & rata-rata fitness
Baris 95: Nampilin judul proses

Baris 97: Loop utama sebanyak jumlah generasi
Baris 99: Urutin populasi dari yang terbaik
Baris 101–103: Ambil nilai terbaik & rata-rata populasi
Baris 105–106: Simpan ke histori
Baris 108–109: Tampilkan progress tiap 5 generasi

Baris 111: Ambil beberapa individu terbaik (elitism)
Baris 113–120: Bikin generasi baru (seleksi → crossover → mutasi)
Baris 122: Update populasi

Baris 127: Ambil individu terbaik di akhir
Baris 128: Decode jadi barang, berat, dan nilai

Baris 130–133: Tampilkan hasil akhir
Baris 135–138: Kasih penjelasan valid atau tidak

Baris 143: Bikin area grafik
Baris 144–145: Plot grafik best & average
Baris 146–148: Kasih judul dan label
Baris 149: Tampilkan legenda
Baris 150: Tambahin grid
Baris 151: Tampilkan grafik

Baris 155: Jalankan program utama
