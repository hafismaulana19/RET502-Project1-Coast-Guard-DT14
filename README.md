# Navigasi Otonom Robot Differential Drive DT-14 pada Lintasan Coast Guard

![ROS 2](https://img.shields.io/badge/ROS%202-Jazzy-22314E?logo=ros)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-F58113)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04%20LTS-E95420?logo=ubuntu&logoColor=white)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

**Project-1 — Arsitektur Sistem Robot Cerdas (RET-502)**
Robotika Malam A · Politeknik Negeri Batam

Repository ini berisi simulasi robot beroda diferensial **DT-14** yang bergerak secara otonom dari titik **start** sampai **docking** di titik **finish** dengan melewati rintangan pada lintasan *Coast Guard*. Simulasi dibangun menggunakan **Gazebo Harmonic** dan **ROS 2 Jazzy**, dan setiap pergerakan robot divisualisasikan menggunakan **RViz2**.

![Kamera overhead dan RViz saat robot melewati gerbang](docs/images/overhead_dan_rviz.png)
<p align="center"><i>Kamera overhead (kiri) dan RViz (kanan) saat robot melewati gerbang sisi atas</i></p>

---

## Daftar Isi

1. [Anggota Tim](#1-anggota-tim)
2. [Tugas Project-1](#2-tugas-project-1)
3. [Ringkasan Hasil](#3-ringkasan-hasil)
4. [Struktur Repository](#4-struktur-repository)
5. [Lintasan Coast Guard](#5-lintasan-coast-guard)
6. [Robot DT-14](#6-robot-dt-14)
7. [Arsitektur Sistem ROS 2](#7-arsitektur-sistem-ros-2)
8. [Cara Kerja Navigasi](#8-cara-kerja-navigasi)
9. [Instalasi](#9-instalasi)
10. [Menjalankan Simulasi](#10-menjalankan-simulasi)
11. [Visualisasi RViz](#11-visualisasi-rviz)
12. [Hasil Pengujian](#12-hasil-pengujian)
13. [Troubleshooting](#13-troubleshooting)
14. [Robot Fisik (Opsional)](#14-robot-fisik-opsional)
15. [Dokumentasi](#15-dokumentasi)

---

## 1. Anggota Tim

| Nama | NIM |
|---|---|
| Hafis Maulana Saputra | 4222411001 |
| Rizky Putra Ramadhan | 4222411010 |
| Ardiono | 4222411022 |

**Dosen pengampu:** Ryan Satria Wijaya
**Kelas:** Robotika Malam A
**Mata kuliah:** Arsitektur Sistem Robot Cerdas (RET-502)

---

## 2. Tugas Project-1

1. Membuat simulasi arsitektur robot menggunakan Gazebo dan ROS 2.
2. Robot melintas dari titik start sampai docking ke finish dengan melewati obstacle seperti pada gambar.
3. Memvisualisasikan setiap pergerakan robot menggunakan RViz.
4. Mendemokan hasil project.
5. Mendokumentasikan hasil project dan membuat laporan project.
6. Mengumpulkan laporan project dalam bentuk PDF.

![Lintasan pada soal Project-1](docs/images/lintasan_soal.png)
<p align="center"><i>Lintasan pada soal Project-1 RET-502 (simulasi ini memakai lapangan sebelah kiri)</i></p>

---

## 3. Ringkasan Hasil

Robot berhasil menyelesaikan seluruh misi dalam **83 detik** tanpa dikendalikan manual setelah perintah start diberikan.

| Tugas | Status |
|---|---|
| Simulasi arsitektur robot dengan Gazebo dan ROS 2 | ✅ Berhasil |
| Robot melintas dari start sampai docking melewati 10 gerbang dan 2 objek | ✅ Berhasil |
| Pergerakan robot divisualisasikan di RViz | ✅ Berhasil |
| Robot berhenti di samping objek dan menyalakan LED sesuai warna | ✅ Berhasil |
| Laporan project (PDF) | ✅ [docs/LAPORAN_PROJECT_1.pdf](docs/LAPORAN_PROJECT_1.pdf) |

---

## 4. Struktur Repository

```
RET502-Project1-Coast-Guard-DT14/
├── src/
│   ├── robot_dt14/                 # Paket model robot DT-14
│   │   ├── urdf/robot_ros.urdf     # Model robot yang dipakai simulasi
│   │   └── meshes/                 # Mesh 3D robot dan marker ArUco
│   └── coast_guard_sim/            # Paket simulasi dan program navigasi
│       ├── config/course.yaml      # Posisi gerbang dan objek di lapangan
│       ├── config/bridge.yaml      # Daftar topik Gazebo <-> ROS 2
│       ├── worlds/                 # World Gazebo (coast_guard_field.sdf)
│       ├── launch/sim.launch.py    # Menjalankan seluruh simulasi
│       ├── rviz/coast_guard.rviz   # Konfigurasi tampilan RViz
│       ├── scripts/                # Node-node ROS 2 (Python)
│       └── tools/                  # Skrip bantu (generate world, kalibrasi)
├── firmware/                       # Firmware ESP32 untuk robot fisik (opsional)
├── docs/
│   ├── LAPORAN_PROJECT_1.pdf       # Laporan lengkap project
│   └── images/                     # Gambar dokumentasi
├── start_robot.sh                  # Mengirim perintah START ke robot
└── README.md
```

---

## 5. Lintasan Coast Guard

Lapangan pada soal berukuran 30 × 30 satuan. Pada simulasi, **1 satuan = 0,2 m**, sehingga lapangan berukuran **6 × 6 m**.

| Elemen | Jumlah | Ukuran | Aturan |
|---|---|---|---|
| Gerbang bola | 10 pasang | Bola r = 0,07 m, jarak merah–hijau 0,60 m | Merah di kiri, hijau di kanan arah jalan robot |
| Objek 11 (biru) | 1 | 0,50 × 0,25 × 0,12 m | Dilewati dari **sisi luar**, robot berhenti di sampingnya |
| Objek 12 (hijau) | 1 | 0,50 × 0,25 × 0,12 m | Dilewati dari **sisi dalam**, robot berhenti di sampingnya |
| Objek 13 (finish) | 3 bola biru | Bola r = 0,07 m, jarak 0,30 m | Titik start dan titik docking |
| Dinding | 4 sisi | Tinggi 0,15 m, tebal 0,05 m | Batas lapangan |

**Urutan misi:** start → gerbang 1–3 (sisi kanan) → gerbang 4–7 (sisi atas) → gerbang 8–10 (sisi kiri) → objek 11 → objek 12 → docking di depan bola tengah objek 13.

<p align="center"><img src="docs/images/peta_arena.png" width="520" alt="Peta arena"></p>
<p align="center"><i>Peta arena simulasi 6 × 6 m beserta rute misi robot</i></p>

Posisi semua gerbang dan objek disimpan di satu berkas, yaitu `src/coast_guard_sim/config/course.yaml`. World Gazebo, marker RViz, dan navigator semuanya membaca berkas ini, sehingga posisinya selalu konsisten.

![Lapangan di Gazebo](docs/images/gazebo_lapangan.png)
<p align="center"><i>Lapangan Coast Guard di Gazebo Harmonic</i></p>

---

## 6. Robot DT-14

DT-14 adalah robot **penggerak diferensial**: dua roda aktif di kiri dan kanan, ditopang dua caster bola di depan dan belakang. Modelnya ada di `src/robot_dt14/urdf/robot_ros.urdf`.

| Komponen | Jumlah | Spesifikasi | Fungsi |
|---|---|---|---|
| Badan robot | 1 | ±13 × 13,6 × 9 cm, 0,422 kg | Rangka utama |
| Roda penggerak | 2 | Jari-jari 0,03445 m, jarak antar roda 0,166 m | Menggerakkan robot |
| Caster bola | 2 | Jari-jari 0,012 m | Penyeimbang depan dan belakang |
| IMU | 1 | 50 Hz | Sensor orientasi |
| Marker ArUco | 1 | DICT_4X4_50, 9 cm | Penanda posisi robot dari kamera |
| LED | 3 | Merah, hijau, biru | Indikator status misi |
| Kamera overhead | 1 | 1280 × 1280 px, 10 Hz | Melihat seluruh lapangan dari atas |

Plugin Gazebo yang dipakai: **DiffDrive** (menerima `/cmd_vel`), **IMU**, **JointStatePublisher**, dan **PosePublisher** (posisi *ground truth*).

---

## 7. Arsitektur Sistem ROS 2

Program dibagi menjadi beberapa node ROS 2 yang memiliki tugas masing-masing. Semua node dijalankan sekaligus oleh `sim.launch.py`.

![Arsitektur sistem](docs/images/arsitektur_sistem.png)

**Alur data secara singkat:**

1. Kamera overhead di Gazebo mengirim citra lapangan ke `ros_gz_bridge`.
2. `object_detector` mendeteksi gerbang dan objek, `gt_pose` / `aruco_tracker` menentukan posisi robot.
3. `gate_navigator` merencanakan jalur dan mengirim perintah kecepatan ke `/cmd_vel`.
4. `ros_gz_bridge` meneruskan `/cmd_vel` ke plugin DiffDrive, sehingga roda robot berputar.
5. RViz2 menampilkan model robot, jalur rencana, dan status LED secara langsung.

| Node | Fungsi | Topik masuk | Topik keluar |
|---|---|---|---|
| `ros_gz_bridge` | Penghubung Gazebo ↔ ROS 2 | `/cmd_vel` | citra kamera, pose, odometri |
| `object_detector` | Deteksi gerbang dan objek (HSV) | citra kamera | `/objects/gates` |
| `gt_pose` / `aruco_tracker` | Posisi robot di lapangan | pose model / citra kamera | `/robot/pose_gt` |
| `gate_navigator` | Perencanaan jalur, kendali, state, LED | `/objects/gates`, `/robot/pose_gt`, `/mission/command` | `/cmd_vel`, `/navigator/state`, `/navigator/planned_path` |
| `mission_manager` | Status dan log misi | `/mission/event` | – |
| `course_markers` | Marker lapangan dan LED untuk RViz | `/navigator/state` | `/course/markers` |
| `image_capture` | Foto saat robot di samping objek | `/navigator/state` | `/mission/event` |
| `rviz2` | Visualisasi | `/course/markers`, `/navigator/planned_path` | – |

---

## 8. Cara Kerja Navigasi

Logika utama ada di `src/coast_guard_sim/scripts/gate_navigator.py`, bekerja dalam tiga tahap.

### a. Memilih gerbang berikutnya

Robot memilih gerbang yang belum dilewati dengan biaya terkecil: **jarak + 0,35 × selisih arah hadap**. Jadi robot memilih gerbang yang sudah ada di depannya, bukan gerbang yang dekat tetapi di belakang.

```python
d = math.hypot(tgt_pt[0] - x, tgt_pt[1] - y)
ang = math.atan2(tgt_pt[1] - y, tgt_pt[0] - x)
d_yaw = abs(wrap(ang - yaw))
cost = d + 0.35 * d_yaw
```

### b. Merencanakan jalur (A* + Chaikin)

1. Lapangan diubah menjadi peta grid.
2. Setiap bola dan objek diperbesar **0,18 m** sebagai jarak aman.
3. **A\*** mencari jalur terpendek dari robot ke target.
4. Jalur dihaluskan dengan **Chaikin smoothing**.
5. Jalur direncanakan ulang bila objek bergeser lebih dari 0,05 m.

### c. Mengikuti jalur (Pure Pursuit + PID)

Robot diarahkan ke titik pada jalur sejauh **0,35 m** di depannya (*lookahead*), dengan PID untuk mengatur kecepatan belok. Kecepatan maju diturunkan otomatis saat error sudut α besar:

```
v = v_cmd · max(0,12 ; cos²(α/2))
```

<p align="center"><img src="docs/images/profil_kecepatan.png" width="640" alt="Profil kecepatan"></p>

| Parameter | Nilai | Keterangan |
|---|---|---|
| `v_max` | 0,30 m/s | Kecepatan maksimum saat melewati gerbang |
| `v_leg` | 0,25 m/s | Kecepatan menuju objek 11, 12, dan finish |
| `w_max` | 1,8 rad/s | Kecepatan sudut maksimum |
| `lookahead_m` | 0,35 m | Jarak titik bidik pure pursuit |
| `pid_kp`, `pid_ki`, `pid_kd` | 2,2 / 0,25 / 0,20 | PID arah hadap |
| `dwell_timeout_s` | 5 s | Batas waktu maksimum berhenti di samping objek |
| `control_rate_hz` | 20 Hz | Frekuensi loop kendali |

### d. State machine dan LED

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> GATES: perintah start
    GATES --> OBJ_11: 10 gerbang dilewati
    OBJ_11 --> OBJ_11_AT: sejajar objek 11
    OBJ_11_AT --> OBJ_12: foto tersimpan / 5 s
    OBJ_12 --> OBJ_12_AT: sejajar objek 12
    OBJ_12_AT --> FINISH: foto tersimpan / 5 s
    FINISH --> DONE: tiba di depan objek 13
    DONE --> [*]
```

| State | Perilaku robot | LED |
|---|---|---|
| `IDLE` | Diam, menunggu perintah start | Mati |
| `GATES` | Melewati 10 gerbang | Mati |
| `OBJ_11` | Menuju sisi luar objek biru | Mati |
| `OBJ_11_AT` | Berhenti di samping objek 11, mengambil foto | 🔵 Biru |
| `OBJ_12` | Menuju sisi dalam objek hijau | Mati |
| `OBJ_12_AT` | Berhenti di samping objek 12, mengambil foto | 🟢 Hijau |
| `FINISH` | Menuju depan bola tengah objek 13 | Mati |
| `DONE` | Berhenti di finish (docking) | 🔴 Merah |

---

## 9. Instalasi

### Prasyarat

| Perangkat lunak | Versi |
|---|---|
| Ubuntu | 24.04 LTS |
| ROS 2 | Jazzy Jalisco |
| Gazebo | Harmonic |

### Langkah instalasi

**1. Pasang paket pendukung**

```bash
sudo apt update
sudo apt install -y \
  ros-jazzy-ros-gz-sim ros-jazzy-ros-gz-bridge \
  ros-jazzy-robot-state-publisher ros-jazzy-rviz2 \
  ros-jazzy-cv-bridge ros-jazzy-tf2-ros \
  python3-opencv python3-numpy python3-yaml python3-colcon-common-extensions
```

**2. Clone repository**

> ⚠️ Nama folder **tidak boleh mengandung spasi**, karena akan menyebabkan error saat build.

```bash
cd ~
git clone https://github.com/hafismaulana19/RET502-Project1-Coast-Guard-DT14.git
cd RET502-Project1-Coast-Guard-DT14
```

**3. Build workspace**

```bash
source /opt/ros/jazzy/setup.bash
colcon build --packages-select robot_dt14 coast_guard_sim
source install/setup.bash
```

Build berhasil jika muncul tulisan `Summary: 2 packages finished`.

![Hasil build](docs/images/build_colcon.png)

---

## 10. Menjalankan Simulasi

**1. Jalankan simulasi** (terminal 1)

```bash
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch coast_guard_sim sim.launch.py localization:=ground_truth
```

Tiga jendela akan terbuka: **Gazebo**, **RViz**, dan **Overhead Camera**. Tunggu sampai HUD Overhead Camera menampilkan `GATES: 10/10` dan `[READY]`.

<p align="center"><img src="docs/images/hud_sebelum_start.png" width="460" alt="HUD sebelum start"></p>

**2. Mulai misi** (terminal 2), atau tekan **ENTER** di terminal 1

```bash
chmod +x start_robot.sh   # cukup sekali, agar skrip bisa dijalankan
./start_robot.sh
```

Skrip ini mengirim perintah `start` ke topik `/mission/command`.

**3. Amati robot** di RViz dan Overhead Camera sampai state `DONE` dan LED merah menyala.

**4. Hentikan simulasi**

```bash
pkill -9 -f "gz|rviz|ros2"
```

### Opsi launch

| Argumen | Default | Fungsi |
|---|---|---|
| `localization` | `ground_truth` | `ground_truth` = pose dari Gazebo, `aruco` = pose dari marker ArUco |
| `mode` | `auto` | `manual` mematikan `gate_navigator` |
| `auto_start` | `false` | `true` = misi langsung dimulai tanpa perintah start |
| `rviz` | `true` | Menampilkan RViz |
| `gui` | `true` | Menampilkan jendela Gazebo |
| `webcam_window` | `true` | Menampilkan jendela Overhead Camera |
| `capture_dir` | `~/coast_guard_captures` | Folder penyimpanan foto |
| `use_esp32` | `false` | `true` = kirim perintah ke ESP32 robot fisik |

Contoh menjalankan dengan lokalisasi ArUco dan misi langsung dimulai:

```bash
ros2 launch coast_guard_sim sim.launch.py localization:=aruco auto_start:=true
```

---

## 11. Visualisasi RViz

| Display | Topik | Yang ditampilkan |
|---|---|---|
| RobotModel | `/robot_description` | Model 3D robot yang bergerak |
| TF | `/tf` | Posisi setiap bagian robot |
| MarkerArray | `/course/markers` | Lapangan, gerbang, objek, dan LED robot |
| Path | `/navigator/planned_path` | Jalur rencana (garis kuning) |
| Image | `/overhead_camera/annotated` | Kamera overhead dengan HUD |

---

## 12. Hasil Pengujian

Pengujian dilakukan pada **22 Desember 2026** dengan lokalisasi *ground truth* dan posisi objek sesuai konfigurasi awal.

![Hasil capture](docs/images/hasil_capture.png)
<p align="center"><i>Robot berhenti di sisi luar objek 11 (kiri) dan sisi dalam objek 12 (kanan)</i></p>

| Waktu | Detik ke- | Kejadian | LED |
|---|---|---|---|
| 19:22:32 | 0 | Perintah start diterima, robot mulai melewati gerbang | Mati |
| 19:23:33 | 61 | Robot berhenti di sisi luar objek 11 | 🔵 Biru |
| 19:23:42 | 70 | Robot berhenti di sisi dalam objek 12 | 🟢 Hijau |
| 19:23:55 | 83 | Robot docking di depan bola tengah objek 13 | 🔴 Merah |

Foto hasil capture tersimpan otomatis di `~/coast_guard_captures/`:

| Berkas | Isi |
|---|---|
| `objek11_biru_full.png`, `objek11_biru_crop.png` | Foto saat robot di samping objek 11 |
| `objek12_hijau_full.png`, `objek12_hijau_crop.png` | Foto saat robot di samping objek 12 |
| `hasil_capture_terbaru.png` | Gabungan kedua foto beserta jam mulai dan selesai |
| `capture_log.csv` | Log semua capture |
| `riwayat/<tanggal_jam>/` | Arsip setiap run |

---

## 13. Troubleshooting

| Masalah | Penyebab | Solusi |
|---|---|---|
| Build error karena path tidak ditemukan | Nama folder mengandung spasi | Ganti nama folder tanpa spasi, misalnya `RET502_PROJECT` |
| Build gagal karena path komputer lain | Folder `build/`, `install/`, `log/` lama ikut tersalin | Hapus dengan `rm -rf build install log`, lalu build ulang |
| `apt` menampilkan error 404 | Server sedang sinkronisasi, paket sudah terpasang | Abaikan bila paket sudah terpasang, atau ulangi `sudo apt update` nanti |
| `ros2: command not found` | Environment ROS 2 belum di-*source* | Jalankan `source /opt/ros/jazzy/setup.bash` |
| `Package 'coast_guard_sim' not found` | Workspace belum di-*source* | Jalankan `source install/setup.bash` dari folder repository |
| HUD menampilkan GATES kurang dari 10 | Kamera belum selesai memuat | Tunggu beberapa detik sampai `GATES: 10/10` |
| Proses Gazebo masih berjalan di belakang | Simulasi sebelumnya tidak tertutup | Jalankan `pkill -9 -f "gz\|rviz\|ros2"` |

---

## 14. Robot Fisik (Opsional)

Folder `firmware/dt14_coast_guard_esp32/` berisi firmware ESP32 untuk robot DT-14 versi fisik. Bagian ini **tidak diuji** pada Project-1 karena tugas berfokus pada simulasi.

Sebelum mengunggah firmware ke ESP32, ganti nama dan password WiFi pada baris berikut:

```cpp
const char* WIFI_SSID = "NAMA_WIFI_ANDA";
const char* WIFI_PASS = "PASSWORD_WIFI_ANDA";
```

| Fungsi | Pin ESP32 |
|---|---|
| IMU GY-25 (UART2) | RX 16, TX 17 |
| LED merah / hijau / biru | 18 / 19 / 23 |
| Motor A (ENA, IN1, IN2) | 25, 26, 27 |
| Motor B (ENB, IN3, IN4) | 14, 32, 33 |

Menjalankan simulasi sambil mengirim perintah ke robot fisik:

```bash
ros2 launch coast_guard_sim sim.launch.py use_esp32:=true esp32_ip:=<IP_ESP32>
```

---

## 15. Dokumentasi

- 📄 **Laporan lengkap:** [docs/LAPORAN_PROJECT_1.pdf](docs/LAPORAN_PROJECT_1.pdf)
- 🎬 **Video demo:** *(tambahkan tautan video demo di sini)*

---

<p align="center">Dibuat untuk tugas Project-1 mata kuliah Arsitektur Sistem Robot Cerdas (RET-502)<br>Politeknik Negeri Batam · 2026</p>
