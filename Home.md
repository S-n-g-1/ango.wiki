# Ango

**Engine visual novel berbasis Go dengan bahasa skrip sendiri (`.ango`).** Berjalan di Linux dan Windows dari satu kode sumber, tanpa compiler C.

> Status: **v0.1.1**, tahap awal. Bahasa dan API masih bisa berubah. Kode dan README: [github.com/S-n-g-1/ango](https://github.com/S-n-g-1/ango).

## Mulai dari sini

| Saya ingin... | Baca |
| --- | --- |
| Menjalankan contoh dan membuat cerita pertama | [Memulai](Memulai) |
| Menulis cerita | [Referensi-Bahasa](Referensi-Bahasa), [Namespace](Namespace), [Latar-dan-Karakter](Latar-dan-Karakter), [Transisi](Transisi) |
| Mengubah tampilan | [Tema-GUI](Tema-GUI) |
| Mengelola banyak proyek | [Launcher](Launcher) |
| Membangun untuk Linux atau Windows | [Platform](Platform) |
| Memahami atau mengubah engine | [Arsitektur](Arsitektur), [Pengujian](Pengujian), [Kontribusi](Kontribusi) |
| Melihat rencana | [Roadmap](Roadmap), [Manajemen-Proyek](Manajemen-Proyek), [Changelog](Changelog) |
| Pertanyaan umum | [FAQ](FAQ) |

## Contoh skrip

```ango
default courage = 0

label start
scene "Kelas" with fade 0.8
show asep "Calm" at left with fade 0.4
Asep: "Hujan belum berhenti."

choice:
    "Periksa laci":
        set courage = courage + 1
        Asep: "Ada selembar kertas lipat."
    "Pulang saja":
        "Kamu menoleh ke belakang."
end
```

Halaman wiki ini dibuat otomatis dari folder `docs/` di repositori; untuk mengubahnya, edit dokumen sumbernya.
