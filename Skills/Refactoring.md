# ♻️ Refactoring

> *Framework untuk melakukan refactoring kode dengan aman dan efektif.*

## Prinsip
- **Jangan mengubah behavior** — refactoring hanya mengubah struktur
- **Test coverage adalah safety net** — refactor hanya jika ada test
- **Boy Scout Rule** — tinggalkan kode lebih bersih dari sebelumnya

## Langkah-langkah

### 1. Identifikasi Code Smell
- Long method / function
- Large class
- Duplicated code
- Too many parameters
- Feature envy
- Shotgun surgery

### 2. Persiapan
- Pastikan test coverage cukup
- Catat behavior kode saat ini
- Pahami coupling & dependencies

### 3. Eksekusi
Gunakan teknik:
- **Extract Method/Function**
- **Rename** variable/function/class
- **Move** ke lokasi yang lebih tepat
- **Simplify** conditional logic
- **Introduce** parameter object

### 4. Validasi
- Jalankan semua test
- Lakukan code review
- Bandingkan output sebelum & sesudah

## Teknik Umum

| Teknik | Deskripsi |
|--------|-----------|
| Extract Function | Memecah fungsi besar menjadi fungsi-fungsi kecil |
| Rename Variable | Memberi nama yang lebih deskriptif |
| Replace Conditional with Polymorphism | Menghilangkan switch/if berantai |
| Introduce Parameter Object | Menggabungkan parameter terkait |
