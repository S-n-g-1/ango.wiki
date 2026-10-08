# FAQ

## Platform apa saja yang didukung?
Linux (amd64) dan Windows (amd64). macOS, Android, dan Web adalah target berikutnya ([Roadmap](Roadmap)).

## Apakah perlu compiler C atau cgo?
Tidak. Build memakai `CGO_ENABLED=0`, sehingga paket Linux dan Windows dapat dibuat dari mesin mana pun dengan `make dist-all`. Rinciannya di [Platform](Platform).

## Cerita saya jalan di Windows tetapi gambarnya hilang di Linux.
Nama aset peka huruf besar-kecil di Linux. `show asep "calm"` tidak menemukan `Calm.png`. Cocokkan huruf persis; tes `TestAssetNamesMatchCaseExactly` menangkapnya ([Pengujian](Pengujian)).

## Error `tabs are not allowed in indentation`.
Indentasi harus 4 spasi per tingkat; tab ditolak. Atur editor agar mengubah tab menjadi spasi ([Referensi-Bahasa](Referensi-Bahasa)).

## Apakah file `.ango` dengan CRLF atau BOM bisa dipakai?
Ya. `\n`, `\r\n`, dan `\r` menghasilkan program yang sama, dan BOM UTF-8 diabaikan.

## Bagaimana memeriksa cerita tanpa menjalankannya?
`ango -check folder-game` melaporkan semua error beserta berkas, baris, dan kolom. Salah tipe seperti `if 1:` baru terdeteksi saat dijalankan.

## Bagaimana menguji cerita secara otomatis?
`ango -auto folder-game` memainkan cerita tanpa prompt dengan memilih opsi pertama. Folder di `examples/` juga dimainkan oleh `make test`, dengan pilihan pertama dan terakhir.

## Launcher tidak punya tombol pilih folder di Linux.
Pasang `zenity` atau `kdialog`, atau berikan folder lewat argumen (`./ango.sh ~/games`) atau variabel `ANGO_PROJECTS` ([Launcher](Launcher)).

## Windows menampilkan peringatan SmartScreen.
Binary belum ditandatangani. Pilih "More info" lalu "Run anyway". Penandatanganan ada di [Roadmap](Roadmap).

## Bagaimana memastikan `flip` berfungsi?
Jalankan `ango -window examples/flip-test`, atau tes render: `xvfb-run -a go test ./backend/...` ([Latar-dan-Karakter](Latar-dan-Karakter)).

## Tes render di-skip. Kenapa?
Tes itu butuh display. Di Linux tanpa display pakai `xvfb-run`; di Windows set `ANGO_RENDER_TESTS=1`.
