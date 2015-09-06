### Fungsi yang ada
Untuk saat ini fungsi yang tersedia di dorar-python hanyalah searchHadith dengan keterangan sbb:
- searchHadith(texthadith, jumlah_hasil)
- texthadith adalah beberapa kata dari hadith yang akan anda cari dengan tulisan arab tentunya
- jumlah_hasil adalah berapa jumlah yang ingin anda dapatkan. Default 15, anda dapat menguranginya.

### Contoh:

```python
from dorar import Dorar

dorar = Dorar()
hasil = dorar.searchHadith("كلمتان خفيفتان", 
5")
print hasil
```

Kode di atas akan menghasilkan 3 list, yang masing masing list memiliki list yang berisi 5 hasil.