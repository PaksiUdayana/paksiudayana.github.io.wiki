# Directory
Semua file yang tampil di fleets disimpan di `/images` dengan nama file `[divisi][no].extensi` misal `krti1.png`
# Header
`data-filter` digunakan untuk membedakan kategori dari file, misal `.krti` untuk setiap file dari divisi KRTI
# Body
untuk menambahkan fleets tambahkan div berikut\
`<div class="item [kode1] col-sm-6 col-md-4 col-lg-4 col-xl-3 mb-4">`\
`<a href="images/[kode2]" class="item-wrap fancybox" data-fancybox="gallery2">`\
`<span class="icon-search2"></span>`\
`<img class="img-fluid" src="images/kode2">`\
`</a>`\
`</div>`\
\
kode1 = `data-filter` (misal `komurindo`)\
kode2 = nama file (misal `komurindo1.jpg`)

Terakhir tambahkan file ke `/images` sesuai dgn kode2