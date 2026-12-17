# Learning Roadmap — Network Automation Engineer

Roadmap ini menjadi panduan belajar bertahap dari dasar Python dan networking hingga membangun project network automation yang terdokumentasi.

**Estimasi durasi:** 12 bulan  
**Waktu belajar:** 1–2 jam per hari  
**Metode:** teori, praktik/lab, latihan, project, evaluasi, dan dokumentasi.

> Durasi adalah estimasi, bukan jaminan kesiapan kerja. Lanjut ke tahap berikutnya berdasarkan penguasaan materi dan hasil praktik, bukan hanya kalender.

## Tujuan Akhir

Membangun fondasi dan portfolio yang menunjukkan kemampuan untuk:

- Menulis program Python untuk menyelesaikan tugas sederhana.
- Menggunakan Linux dan tools command-line.
- Memahami serta melakukan troubleshooting jaringan.
- Mengakses perangkat jaringan secara terprogram.
- Mengotomasi pengambilan informasi, backup konfigurasi, dan tugas operasional jaringan.
- Mendokumentasikan kode, proses, hasil pengujian, dan batasan project di GitHub.

## Roadmap 12 Bulan

### Tahap 1 — Python Fundamentals & Networking Review
**Bulan 1–2**

**Materi Python**
- Instalasi Python dan editor, menjalankan script.
- Variable, data types, operators, input/output.
- Conditional statements: if, elif, else.
- Loops: for dan while.
- Functions, parameters, return values.
- String, list, tuple, set, dan dictionary.
- Basic error handling dan debugging.
- Membaca dan menulis file sederhana.

**Review networking**
- IPv4, subnet mask, CIDR, network/broadcast address.
- Subnetting dan IP range.
- Dasar TCP/UDP, port, DNS, DHCP, ICMP.
- Review VLAN, routing, switching, dan troubleshooting dasar.

**Praktik**
- Latihan logika dan problem solving Python.
- Membuat program kecil untuk mengolah alamat IP.
- Menguji perhitungan subnet dengan beberapa skenario.

**Project 01 — IP Subnet Calculator**

Fitur minimum:
- Menerima IPv4 address dan prefix/CIDR.
- Memvalidasi input.
- Menghitung network address, broadcast address, subnet mask, dan usable host range.
- Menampilkan hasil dengan format yang mudah dibaca.
- Memiliki beberapa test case.

**Target kompetensi**
- Mampu menulis script Python sederhana tanpa menyalin seluruh kode.
- Memahami alur program, fungsi, kondisi, dan perulangan.
- Mampu menjelaskan hasil perhitungan subnet.

### Tahap 2 — Intermediate Python & Linux
**Bulan 3–4**

**Materi Python**
- Modules dan packages.
- Import dan struktur program.
- Exception handling lebih lanjut.
- File handling: TXT, CSV, dan JSON.
- Virtual environment dan pip.
- Basic object-oriented programming.
- Logging dasar.
- Menggunakan standard library seperti ipaddress, socket, dan subprocess.

**Materi Linux**
- Filesystem dan navigasi direktori.
- File permissions dan ownership.
- Proses dan service.
- Command-line tools.
- Networking commands: ip, ping, traceroute/tracepath, ss, dig/nslookup, curl.
- SSH dasar dan pengelolaan key secara aman.
- Environment variables.

**Project 02 — Network Connectivity Checker**

Fitur minimum:
- Membaca daftar host/IP dari file.
- Memeriksa konektivitas dengan metode yang sesuai.
- Menampilkan status reachable/unreachable.
- Menyimpan hasil ke CSV atau JSON.
- Menangani input tidak valid dan error.
- Menambahkan logging dasar.

**Target kompetensi**
- Mampu membuat program Python modular.
- Mampu menjalankan dan melakukan troubleshooting script di Linux.
- Memahami perbedaan antara pemeriksaan konektivitas dan pemeriksaan service/port.

### Tahap 3 — Git, GitHub & Network Programming
**Bulan 5–6**

**Materi Git dan GitHub**
- Repository, commit, branch, merge.
- clone, add, commit, push, pull, dan status.
- README dan dokumentasi project.
- .gitignore.
- Dasar kolaborasi melalui branch dan pull request.

**Materi network programming**
- Client-server model.
- Socket dan konsep TCP/UDP.
- IP address dan port dalam aplikasi.
- SSH dan autentikasi.
- Dasar penggunaan library pihak ketiga.
- Pengelolaan credential menggunakan environment variables; jangan commit secret ke repository.

**Project 03 — Network Device Information Collector**

Fitur minimum:
- Mengelola daftar perangkat lab.
- Terhubung ke perangkat melalui metode yang didukung lab.
- Mengumpulkan informasi dasar perangkat, misalnya hostname dan status/interface.
- Menyimpan hasil dalam format terstruktur.
- Menangani kegagalan koneksi.
- Mendokumentasikan topologi, prasyarat, dan cara menjalankan.

**Target kompetensi**
- Mampu mengelola project menggunakan Git dan GitHub.
- Memahami dasar komunikasi program melalui jaringan.
- Mampu menjelaskan alur pengumpulan data dari perangkat lab.

### Tahap 4 — Network Automation Tools
**Bulan 7–8**

**Materi**
- YAML untuk konfigurasi terstruktur.
- SSH automation.
- Netmiko untuk koneksi dan eksekusi perintah pada perangkat yang didukung.
- NAPALM untuk operasi jaringan yang didukung driver.
- Ansible fundamentals: inventory, modules, tasks, playbooks.
- REST API: HTTP methods, status codes, JSON, authentication.
- Validasi input, error handling, dan keamanan credential.

**Project 04 — Automated Configuration Backup**

Fitur minimum:
- Membaca inventory perangkat dari file YAML.
- Mengakses perangkat lab dengan credential yang disimpan secara aman.
- Mengambil konfigurasi sesuai kemampuan perangkat/library.
- Menyimpan backup dengan penamaan yang konsisten.
- Mencatat waktu dan status backup.
- Menangani perangkat yang gagal diakses.
- Menyediakan petunjuk restore dan batasan pengujian.

**Target kompetensi**
- Memahami kapan menggunakan Netmiko, NAPALM, atau Ansible.
- Mampu membuat automation workflow sederhana.
- Memahami risiko perubahan konfigurasi dan pentingnya backup serta verifikasi.

### Tahap 5 — Monitoring, SNMP & Automation Operations
**Bulan 9–10**

**Materi**
- Konsep SNMP, manager, agent, MIB, OID, dan polling.
- Dasar monitoring availability dan performance.
- Logging dan troubleshooting automation.
- Penyimpanan data menggunakan database dasar.
- Ansible playbooks lebih lanjut.
- REST API untuk mengambil atau mengirim data.
- Dasar alerting dan pelaporan.
- Prinsip least privilege dan pemisahan credential.

**Project 05 — Network Monitoring System**

Fitur minimum:
- Mengambil data dari perangkat atau endpoint lab.
- Memantau metrik yang realistis untuk lingkungan uji.
- Menyimpan hasil pengukuran.
- Menampilkan status dan riwayat sederhana.
- Mencatat error dan kondisi perangkat tidak terjangkau.
- Mendokumentasikan interval polling dan keterbatasan sistem.

**Target kompetensi**
- Memahami alur dasar pengumpulan dan penyimpanan data monitoring.
- Mampu membaca log dan mengidentifikasi kegagalan.
- Memahami perbedaan monitoring, alerting, dan automation.

### Tahap 6 — Integration & Portfolio
**Bulan 11–12**

**Fokus**
- Meninjau kembali Python, Linux, networking, dan automation tools.
- Merancang arsitektur project terpadu.
- Membuat konfigurasi yang mudah dikelola.
- Menambahkan validasi, logging, error handling, dan dokumentasi.
- Melakukan pengujian di lab.
- Meninjau keamanan credential dan dampak perubahan.
- Menyusun README, diagram arsitektur, contoh output, serta demo.

**Final Project 06 — Automated Network Management System**

Project akhir mengintegrasikan kemampuan yang telah dipelajari. Cakupan dapat meliputi:
- Device inventory.
- Pengumpulan informasi perangkat.
- Connectivity checks.
- Configuration backup.
- Monitoring sederhana.
- Logging dan laporan.
- Automation workflow yang dapat dijalankan ulang dengan aman.

**Target kompetensi**
- Mampu menjelaskan desain, alur kerja, dan batasan sistem.
- Mampu menunjukkan demonstrasi yang dapat direproduksi.
- Memiliki beberapa project GitHub dengan dokumentasi dan bukti pengujian.

## Pola Belajar Mingguan

Gunakan pola fleksibel berikut untuk waktu belajar 1–2 jam per hari:

| Aktivitas | Fokus |
|---|---|
| Hari 1–2 | Memahami konsep dan membuat catatan |
| Hari 3–4 | Praktik terpandu dan eksperimen |
| Hari 5 | Latihan mandiri tanpa melihat solusi |
| Hari 6 | Mengerjakan atau memperbaiki project |
| Hari 7 | Review, evaluasi, dan dokumentasi |

Jika jadwal tidak memungkinkan, kurangi beban mingguan tanpa menghilangkan sesi praktik dan review.

## Definition of Done untuk Setiap Materi

Sebuah topik dianggap selesai jika:

- [ ] Dapat menjelaskan konsep dengan kata-kata sendiri.
- [ ] Dapat mengikuti dan memahami contoh praktik.
- [ ] Dapat menyelesaikan latihan mandiri.
- [ ] Dapat menemukan dan memperbaiki kesalahan dasar.
- [ ] Catatan belajar sudah dibuat.
- [ ] Hasil praktik atau project sudah didokumentasikan di GitHub jika relevan.

## Aturan Praktik yang Aman

- Lakukan eksperimen pada simulator, virtual lab, atau perangkat yang memang diizinkan.
- Jangan menjalankan automation pada jaringan produksi tanpa izin dan prosedur yang jelas.
- Jangan menyimpan password, private key, token, atau credential di repository.
- Gunakan environment variables atau mekanisme secret management.
- Uji perubahan konfigurasi pada lingkungan lab dan siapkan backup serta rollback.
- Dokumentasikan asumsi, versi tools, hasil pengujian, dan keterbatasan.

## Tracking Progress

Catat perkembangan secara berkala:

- **Weekly:** materi yang dipelajari, latihan, kendala, dan rencana minggu berikutnya.
- **Monthly:** kompetensi yang sudah dikuasai, project progress, evaluasi, dan penyesuaian roadmap.
- **Per project:** tujuan, fitur, setup, cara menjalankan, test cases, contoh output, dan lessons learned.

Roadmap ini bersifat adaptif. Jika satu kompetensi belum dikuasai, ulangi latihan atau pecah target menjadi bagian lebih kecil sebelum melanjutkan.

---

**Prinsip utama:** pahami konsep, buktikan melalui praktik, dokumentasikan hasil, lalu tingkatkan kompleksitas secara bertahap.
