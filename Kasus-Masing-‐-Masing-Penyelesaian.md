### KASUS: Tingkat Stres Mahasiswa

Setiap mahasiswa memiliki tingkat stres yang berbeda-beda tergantung dari:
- Banyaknya tugas kuliah
- Jam tidur
- Waktu istirahat atau refreshing

Tujuan kita adalah membuat sistem pakar yang bisa menilai tingkat stres mahasiswa, dan kita ingin tahu bagaimana hasilnya kalau diselesaikan dengan tiga metode berbeda.

## I. FUZZY LOGIC

Fuzzy logic atau logika samar digunakan saat data tidak bisa dinilai hanya dengan “ya” atau “tidak”, tapi ada tingkat kebenaran di antaranya.

Contoh:
Tidur 4 jam — itu tidak sepenuhnya “sedikit” atau “cukup”, bisa jadi “agak sedikit”.
Nah, di sinilah logika fuzzy dipakai.

# Konsep Utama
- Variabel input: data yang kita ukur (jam tidur, jumlah tugas, waktu istirahat)
- Variabel output: hasil akhir (tingkat stres)
- Fungsi keanggotaan (membership function): menentukan seberapa besar suatu nilai masuk dalam kategori tertentu
- Aturan fuzzy (fuzzy rules): bentuknya “IF … THEN …”
- Defuzzification: mengubah hasil samar menjadi nilai pasti (angka)

# Aturan (Rule Base)
1. IF Tidur Sedikit AND Tugas Banyak THEN Stres Tinggi
2. IF Tidur Cukup AND Tugas Sedang THEN Stres Sedang
3. IF Tidur Banyak AND Tugas Sedikit THEN Stres Rendah
4. IF Istirahat Sedikit THEN Stres Tinggi
5. IF Istirahat Banyak THEN Stres Rendah

# Contoh Kasus
Mahasiswa A memiliki:
- Tidur = 4 jam
- Tugas = 6
- Istirahat = 1 jam
Kita tentukan tingkat stresnya.

# Proses Fuzzy Step by Step

<img width="717" height="173" alt="image" src="https://github.com/user-attachments/assets/8b3aed64-4d9b-4d56-8d9a-d1aca0830f49" />


d. Kesimpulan
Mahasiswa A mengalami stres tinggi karena jam tidur rendah, tugas banyak, dan waktu istirahat sedikit.
Fuzzy logic bekerja dengan angka samar, tidak langsung “stres/tidak stres”, tapi bertingkat.