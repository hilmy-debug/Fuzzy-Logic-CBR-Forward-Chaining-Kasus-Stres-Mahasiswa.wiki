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

A. Fuzzification

“Mengubah angka nyata menjadi derajat keanggotaan (μ)”
Jadi dalam logika fuzzy, suatu nilai bisa termasuk ke beberapa kategori sekaligus, tapi dengan tingkat keanggotaan berbeda.
Kita tentukan dulu fungsi keanggotaan untuk tiap variabel.

Contoh fungsi keanggotaan
Kita tentukan μ (dibaca: “miu”) untuk tiap kategori.
Kita pakai rumus linear sederhana sesuai bentuk segitiga.

a. Jam Tidur (4 jam)
Kita ingin buat 3 kategori:
<img width="585" height="165" alt="image" src="https://github.com/user-attachments/assets/0c39c15f-c5c1-4a60-860d-424793858230" />

Untuk “Sedikit Tidur” (0–5 jam) Segitiga dengan:
- titik kiri (a) = 0
- puncak (b) = 3
- titik kanan (c) = 5

Rumusnya:

<img width="442" height="117" alt="image" src="https://github.com/user-attachments/assets/463ae10a-8c92-49cf-b11b-a721af924d75" />

Mahasiswa A tidur 4 jam,
kita masukin ke rumus bagian turun (karena 4 > 3):

<img width="346" height="37" alt="image" src="https://github.com/user-attachments/assets/95f7a8c7-984a-4ca6-b3ab-da83b57f5002" />

Artinya: tidur 4 jam itu 50% termasuk “sedikit”.

D. Kesimpulan
Mahasiswa A mengalami stres tinggi karena jam tidur rendah, tugas banyak, dan waktu istirahat sedikit.
Fuzzy logic bekerja dengan angka samar, tidak langsung “stres/tidak stres”, tapi bertingkat.