# Pengujian ADS1256

Kumpulan prototipe dan eksperimen untuk membaca ADC **ADS1256** serta mengirim dan menampilkan data sensor melalui Arduino/ESP32, RS-485, SPI, UDP, dan beberapa platform STM32.

![Desain PCB](hardware/pcb/PCBDESIGN.png)

> Repositori ini berisi beberapa versi eksperimen yang berdiri sendiri. Pilih sketch atau proyek yang sesuai dengan perangkat keras dan tujuan pengujian Anda; tidak ada satu firmware utama yang berlaku untuk seluruh folder.

## Daftar isi

- [Gambaran struktur](#gambaran-struktur)
- [Dokumentasi dan perangkat keras](#dokumentasi-dan-perangkat-keras)
- [Mulai menggunakan sketch](#mulai-menggunakan-sketch)
- [Pengujian](#pengujian)
- [Catatan pemeliharaan](#catatan-pemeliharaan)

## Gambaran struktur

| Folder | Isi |
| --- | --- |
| [`ADS1256/`](ADS1256/) | Sketch ADS1256 dan header pendukung |
| [`ADS1256LAST200an/`](ADS1256LAST200an/) | Sketch dan driver ADS1256 versi `sketch_jan16a` |
| [`ADS1256Mentah/`](ADS1256Mentah/) | Eksperimen pembacaan ADS1256 |
| [`src/Arduino_IDE/`](src/Arduino_IDE/) | Kumpulan sketch Arduino untuk ADS1256, RS-485, dan UDP |
| [`RS485FULLDUPLEX/`](RS485FULLDUPLEX/) | Eksperimen komunikasi RS-485 full-duplex, termasuk sketch dan program pendukung |
| [`RS485HalfDuplex/`](RS485HalfDuplex/) | Sketch untuk konfigurasi RS-485 half-duplex |
| [`RS485Part2FULLDUPLEX/`](RS485Part2FULLDUPLEX/) | Eksperimen master dan slave RS-485 |
| [`SPI_Master/`](SPI_Master/) dan [`SPI_SlaveA/`](SPI_SlaveA/) / [`SPI_SlaveB/`](SPI_SlaveB/) | Prototipe komunikasi SPI master–slave |
| [`UDP Communication/`](UDP%20Communication/) dan [`UDPProtocol_ADS1256_A/`](UDPProtocol_ADS1256_A/) | Eksperimen komunikasi UDP |
| [`GUIServer/`](GUIServer/) dan [`Server/`](Server/) | Skrip Python, tampilan data, dan contoh server |
| [`src/Python/`](src/Python/) | Skrip Python untuk grafik, komunikasi serial, dan eksperimen RS-485 |
| [`STM32/`](STM32/) | Dua proyek STM32CubeIDE mandiri: `SeismicStreamer` (STM32F1) dan `Cek H7` (STM32H7) |
| [`docs/`](docs/) | Catatan pinout, contoh pembacaan, dan materi proyek |
| [`hardware/`](hardware/) | Gambar PCB, skematik, serta foto prototipe |

Beberapa berkas tetap berada di root karena merupakan berkas proyek/halaman atau arsip mandiri, misalnya [`master.ino`](master.ino), [`index.html`](index.html), dan [`UDPProtocol_ADS1256_A.zip`](UDPProtocol_ADS1256_A.zip).

## Dokumentasi dan perangkat keras

### Catatan dan materi proyek

- [Pinout ADS1256 dan W5500](docs/PINOUT.txt)
- [Contoh pembacaan ADS1256](docs/ExampleADS1256Read.txt)
- [Catatan protokol UDP](docs/UDPADS1256_ASAJA.txt)
- [Project Hydrophone Data Logger (PDF)](docs/Project%20Hydrophone%20Data%20Logger.pdf)
- [Project Hydrophone Data Logger (PowerPoint)](docs/Project%20Hydrophone%20Data%20Logger.pptx)

### Berkas perangkat keras

- [Desain PCB](hardware/pcb/PCBDESIGN.png)
- [Layer atas PCB](hardware/pcb/3DdesainPCB/TopLayer_V2.png) dan [layer bawah PCB](hardware/pcb/3DdesainPCB/BottomLayer_V2.png)
- [Skematik utama (PDF)](hardware/schematics/SCH.pdf)
- [Gambar skematik RS-485](hardware/schematics/RS485SCH.jpg)
- [Gambar pendukung Slave A](hardware/schematics/SlaveA.png) dan [Slave B](hardware/schematics/SlaveB.png)
- [Foto pengujian prototipe](hardware/photos/Pengujian%20Prototype.jpeg)

## Mulai menggunakan sketch

1. Pilih folder eksperimen yang sesuai pada tabel struktur di atas.
2. Buka sketch `.ino` yang berada di folder eksperimen tersebut menggunakan Arduino IDE, atau impor salah satu proyek di `STM32/` melalui STM32CubeIDE.
3. Periksa konfigurasi pin, board, dan pustaka yang diperlukan pada sketch sebelum melakukan build. Nilainya dapat berbeda antarversi.
4. Sesuaikan konfigurasi jaringan/perangkat lokal bila diperlukan. Berkas `local_config.h` disediakan terpisah pada beberapa eksperimen UDP.
5. Hubungkan perangkat sesuai pinout dan skematik yang relevan, kemudian lakukan pengujian pada perangkat keras yang digunakan.

Proyek-proyek di sini merupakan prototipe yang berbeda; jangan mengasumsikan satu konfigurasi pin, dependensi, atau format data berlaku untuk semuanya.

## Pengujian

### Pemeriksaan yang dilakukan pada repositori

- Struktur folder dan jenis berkas ditinjau untuk menyusun peta proyek di atas.
- Hash SHA-256 berkas sumber/teks diperiksa untuk menemukan salinan identik. Salinan yang ditemukan tetap dipertahankan karena berada di proyek mandiri (contohnya konfigurasi lokal dan berkas lisensi/vendor).
- Pemeriksaan whitespace `git diff --check` dijalankan setelah perubahan dokumentasi dan struktur.

### Catatan uji yang tersimpan

- [`GUIServer/seismic_data_trace_200.csv`](GUIServer/seismic_data_trace_200.csv) berisi data contoh dengan indeks 0–199. Berkas ini menunjukkan data pernah direkam/disiapkan, tetapi tidak mencatat prosedur atau kriteria lulus uji.
- [`GUIServer/modbus_accumulated_plot.log`](GUIServer/modbus_accumulated_plot.log) mencatat percobaan komunikasi pada COM6 tanggal 9 Februari 2025. Log menunjukkan beberapa kegagalan membuka port dan tidak ada respons dari slave 2 pada sejumlah permintaan, meskipun ada percobaan yang berhasil terhubung ke COM6. Karena itu log tersebut bukan bukti bahwa komunikasi berhasil sepenuhnya.
- [Foto pengujian prototipe](hardware/photos/Pengujian%20Prototype.jpeg) juga tersedia, tetapi tidak memuat hasil ukur yang dapat diverifikasi.

### Batasan pengujian

- Build sketch Arduino dan proyek STM32CubeIDE **belum dijalankan**: Arduino CLI dan toolchain ARM tidak tersedia pada lingkungan pemeriksaan ini.
- Pemeriksaan sintaks skrip Python **belum dijalankan** karena interpreter Python tidak tersedia (perintah `python` mengarah ke launcher Microsoft Store).
- Pengujian komunikasi ADS1256, RS-485, SPI, UDP, serta verifikasi perangkat keras **tidak dilakukan** dalam sesi ini.
- Berkas data/log yang tersimpan tidak cukup untuk mengonfirmasi keberhasilan pembacaan ADS1256 atau kelulusan pengujian perangkat keras.

## Catatan pemeliharaan

- Isi sketch, skrip, konfigurasi, dan berkas proyek tidak diubah saat penataan ini; hanya beberapa berkas dokumentasi dan aset root yang dipindahkan ke folder pengelompokan.
- Sketch yang tampak serupa tetap disimpan karena merupakan eksperimen/varian terpisah. Berkas dengan isi identik juga tidak dihapus bila masih dibutuhkan oleh proyek mandiri.
- Folder STM32 mencakup kode vendor dan konfigurasi IDE. Pertahankan struktur internal setiap proyek ketika membukanya atau memindahkannya.
