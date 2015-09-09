Anda dapat menggunakan Dorar sebagai dorar-cli, langsung dari terminal anda.

```bash
dorar-cli "kata yang ingin anda cari, dalam bahasa arab"
```

contoh

```bash
dorar-cli "لا يبولن أحدكم"
```

perintah di atas, akan menampilkan hasil langsung di terminal. Namun, sebagian terminal tidak bisa menampilkan tulisan arab secara sempurna, terpotong potonga, dari kiri ke kanan. Untuk itu, anda dapat menyimpannya ke dalam file dengan perintah

```bash
dorar-cli "kata yang ingin anda cari" --output file keluaran
```

contoh

```bash
dorar-cli "لا يبولن أحدكم" --output hadith.txt
```

Perintah diatas, selain menyimpan hasil kedalam file hadith.txt dia juga akan menampilkannya di terminal. Bila anda terganggu dengannya, anda dapat menyembunyikannya dengan perintah `--silent` atau `-s`, misal:

```bash
dorar-cli "لا يبولن أحدكم" --output hadith.txt --silent
```
