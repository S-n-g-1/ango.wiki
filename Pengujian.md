# Pengujian

## Menjalankan

```bash
make test               # semua tes
make test-unit          # hanya tes per paket
make test-integration   # hanya folder test/
make cover              # ringkasan cakupan
make check              # gofmt + go vet + go test
make cross              # compile dan vet untuk Linux dan Windows
```

Tanpa `make`: `go test ./...`.

## Lapisan tes

| Lokasi | Cakupan |
| --- | --- |
| `engine/script/*_test.go` | Lexer dan parser: token, indentasi, posisi error, namespace |
| `compiler/*_test.go` | Validasi semantik, emisi kode, resolusi namespace |
| `engine/game/vm_test.go` | Eksekusi VM, pilihan, dan alur dasar |
| `backend/ebitengine/*_test.go` | Pemuatan tema GUI dan perilaku bawaan |
| `backend/ebitengine/render_test.go` | Tes render: menjalankan loop Ebitengine sungguhan dan membaca piksel (flip, posisi); butuh display |
| `cmd/ango/window_test.go` | Adapter VM ke backend membawa `flip` ke tampilan, tidak lengket, dan tetap ada saat sprite disembunyikan |
| `cmd/ango/main_test.go` | CLI: mode `-check`, `-auto`, input pilihan, seluruh `examples/` |
| `cmd/ango-launcher/main_test.go` | Pemindaian proyek, konfigurasi, resolusi folder, helper platform |
| `test/` | Integrasi lintas paket dan lintas platform (di bawah) |

## Isi `test/`

| Berkas | Memverifikasi |
| --- | --- |
| `pipeline_test.go` | Akhir baris LF, CRLF, dan CR menghasilkan program identik; BOM diabaikan; berkas tanpa newline akhir; pesan error memuat nama berkas; cabang pilihan saling terpisah; simpan dan pulihkan state |
| `examples_test.go` | Setiap folder `examples/` dikompilasi, tamat dengan pilihan pertama **dan** dengan pilihan terakhir, dan deterministik; nama aset cocok persis termasuk huruf besar-kecil; tidak ada `\` pada nama aset |
| `helpers_test.go` | Helper: kompilasi dari string atau folder, `play` yang menjalankan VM tanpa tampilan |
| `testdata/` | Fixture skrip `.ango` |

Tes di folder ini tidak membuka window sehingga berjalan di CI tanpa display.

## Tes render

`backend/ebitengine/render_test.go` menggambar frame nyata dengan sprite uji (separuh kiri merah, separuh kanan biru) lalu memeriksa warna piksel di kiri dan kanan sprite. Ebitengine hanya mengizinkan satu `RunGame` per proses, jadi semua skenario dirender dalam satu loop dan dibagi antar tes.

| Platform | Cara menjalankan |
| --- | --- |
| Linux dengan desktop | `go test ./backend/...` |
| Linux tanpa display (SSH, CI) | `xvfb-run -a -s "-screen 0 1280x720x24" go test ./backend/...` (butuh `xvfb` dan `libgl1-mesa-dri`) |
| Windows | `set ANGO_RENDER_TESTS=1` lalu `go test ./backend/...` |

Tanpa display tes ini otomatis di-skip, bukan gagal. Untuk melihat frame yang dibandingkan, isi `ANGO_SNAPSHOT_DIR=/tmp/snap`; setiap skenario ditulis sebagai PNG.

## Menambah tes

**Skrip kecil dengan perilaku tertentu**: tambahkan fixture ke `test/testdata/`, lalu tulis tes yang memakai `mustCompile` dan `play`:

```go
func TestKeberanianBertambah(t *testing.T) {
	prog := mustCompile(t, readFixture(t, "keberanian.ango"))
	tr := play(t, game.New(prog), 0) // pilih opsi aktif pertama
	if !tr.has("keberanian naik") {
		t.Errorf("dialog tidak muncul: %v", tr.says())
	}
}
```

**Cerita baru**: cukup taruh folder di `examples/`; tes contoh mengambilnya otomatis.

**Kode khusus platform**: buat fungsi menerima nama OS sebagai parameter (seperti `angoBinaryName(goos)`), lalu uji semua nilainya dari satu mesin.

## Cakupan yang sengaja tidak ada

- Tampilan lengkap (teks, menu, animasi fade) belum diuji otomatis; periksa visual manual dengan `ango -window`, mis. `examples/flip-test` untuk flip.
- Tes berjalan di OS asal. CI menjalankan seluruh rangkaian di Linux dan Windows (`.github/workflows/ci.yml`).
