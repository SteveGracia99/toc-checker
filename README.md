# ToC Checker

Alat bantu awal untuk Table of Compliance: bandingkan spek yang diminta dengan spek yang ditawarkan.
A first-pass helper for compliance tables.

## Cara pakai
1. Buka `index.html` di browser.
2. Tempel 3 kolom: Parameter, Spek diminta, Spek ditawarkan.
3. Periksa status, ubah bila perlu, lalu download CSV.

## Aturan otomatis
- Teks yang sama: Comply.
- Batas `min` / `maks` / `>=` / `<=` dengan satuan yang sama: dibandingkan angkanya.
- Selain itu, termasuk angka yang ambigu seperti `1.000`: Perlu Cek.

## Catatan
Hasil bukan penilaian resmi. Selalu verifikasi dengan datasheet. Contoh data bersifat fiktif.

## Lisensi
MIT
