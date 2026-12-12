# AYDAKAR – Otonom Hedef Tespit ve Takip Sistemi

**🌐 Dil / Language:** [🇹🇷 Türkçe](#-türkçe) · [🇬🇧 English](#-english)

[![License: All Rights Reserved](https://img.shields.io/badge/License-All%20Rights%20Reserved-red.svg)](LICENSE)

---

## 🇹🇷 Türkçe

> TEKNOFEST 2026 **Savaşan İHA** yarışması AYDAKAR takımı için geliştirdiğimiz otonom hedef tespit, takip ve kilitlenme yazılımından seçilmiş parçalar.

⚠️ **Not:** Bu depo bir **vitrin (showcase)** deposudur. Sistemin tamamı takıma ait olduğu için paylaşılmamıştır. Burada yalnızca mimariyi göstermek için seçilen birkaç bağımsız modül bulunur. Dosyalar tek başına çalıştırılmak için değil, kod yapısını göstermek için eklenmiştir (`core.config` gibi bağımlılıklar depoda yoktur).

### 🎥 Demo

https://github.com/user-attachments/assets/7a099a52-1371-45df-b9f2-72c166c05c7c

### Sistem Hakkında

Sistem, İHA kamerasından gelen görüntüde rakip İHA'ları tespit eder, takip eder, hedef seçer ve yarışma kurallarına uygun şekilde kilitlenme sağlar. Windows'ta test edilip Linux/WSL ve NVIDIA Jetson Orin NX üzerinde çalışacak şekilde modüler tasarlandı.

**Ana modüller (tam sistemde):**

| Katman | Görev |
|---|---|
| `core/` | Konfigürasyon, merkezi state, thread-safe event bus, zamanlama, loglama |
| `vision/` | Görüntü kaynağı, YOLO tabanlı nesne tespiti, QR tespiti, pinhole kamera modeli |
| `tracking/` | Kalman / **IMM (Interacting Multiple Model)** tabanlı çoklu hedef takibi, tehdit yönetimi |
| `decision/` | OODA döngüsü, enerji yönetimi, hedef seçici, kilitlenme motoru |
| `control/` | Mesafeye bağlı dinamik PID kontrol |
| `mission/`, `communication/` | Görev yönetimi, telemetri haberleşmesi |
| `bridge/`, `ui/` | Flask/HTTP köprüsü (Yer Kontrol İstasyonu bağlantısı), HUD |

### Bu Depodaki Örnek Modüller

- **`src/control/pid_controller.py`**: Hedefe olan mesafe azaldıkça P ve D kazançlarını dinamik olarak artıran 3 eksenli PID kontrolcü. *Anti-windup* ve *derivative on measurement* (derivative kick önleme) içerir.
- **`src/vision/camera_model.py`**: Pinhole kamera modeli. Bounding box'tan hedefin metrik 3D konumunu tahmin eder ve tersini hesaplar.
- **`src/core/event_bus.py`**: Modüller arası gevşek bağlı iletişim için thread-safe, singleton event bus.
- **`src/core/types.py`**: Sistem genelinde kullanılan veri tipleri (`Vector3`, `BBox`, `TrackedEntity`, `FlightState`).

### Teknolojiler

Python · OpenCV · Ultralytics YOLO · PyTorch · FilterPy (Kalman/IMM) · NumPy · Flask · Cython · NVIDIA Jetson

### Lisans

Telif Hakkı (c) 2026 AYDAKAR İHA Takımı & Yakishi (Yexsea). **Tüm Hakları Saklıdır.** İzinsiz kopyalanamaz, çoğaltılamaz ve kullanılamaz. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakınız.

*AYDAKAR İHA Takımı – Isparta Uygulamalı Bilimler Üniversitesi.*

---

## 🇬🇧 English

# AYDAKAR – Autonomous Target Detection and Tracking System

> Selected excerpts from the autonomous target detection, tracking, and lock-on software developed for the AYDAKAR team competing in the TEKNOFEST 2026 **Fighter UAV (Savaşan İHA)** competition.

⚠️ **Note:** This is a **showcase** repository. Because the full system belongs to the team, it has not been shared. Only a few standalone modules selected to demonstrate the software structure are included here. These files are provided solely to illustrate code organization rather than to be executed standalone (dependencies such as `core.config` are not included in this repository).

### 🎥 Demo

https://github.com/user-attachments/assets/7a099a52-1371-45df-b9f2-72c166c05c7c

### About the System

The system detects rival UAVs in the onboard camera feed, tracks them, selects targets, and performs lock-on maneuvers in compliance with competition rules. It was modularly designed to be tested on Windows and deployed on Linux/WSL and NVIDIA Jetson Orin NX.

**Main modules (in the full system):**

| Layer | Responsibility |
|---|---|
| `core/` | Configuration, centralized state, thread-safe event bus, timing, logging |
| `vision/` | Frame source, YOLO-based object detection, QR detection, pinhole camera model |
| `tracking/` | Kalman / **IMM (Interacting Multiple Model)** multi-target tracking, threat management |
| `decision/` | OODA loop, energy management, target selector, lock-on engine |
| `control/` | Distance-dependent dynamic PID control |
| `mission/`, `communication/` | Mission management, telemetry communication |
| `bridge/`, `ui/` | Flask/HTTP bridge (Ground Control Station connection), HUD |

### Sample Modules in This Repository

- **`src/control/pid_controller.py`**: 3-axis PID controller that dynamically increases P and D gains as distance to the target decreases. Includes *anti-windup* and *derivative on measurement* (preventing derivative kick).
- **`src/vision/camera_model.py`**: Pinhole camera model. Estimates the metric 3D position of a target from its bounding box and computes the inverse projection.
- **`src/core/event_bus.py`**: Thread-safe singleton event bus for loosely coupled inter-module communication.
- **`src/core/types.py`**: System-wide data types (`Vector3`, `BBox`, `TrackedEntity`, `FlightState`).

### Technologies

Python · OpenCV · Ultralytics YOLO · PyTorch · FilterPy (Kalman/IMM) · NumPy · Flask · Cython · NVIDIA Jetson

### License

Copyright (c) 2026 AYDAKAR UAV Team & Yakishi (Yexsea). **All Rights Reserved.** Unauthorized copying, reproduction, or use is strictly prohibited. See [LICENSE](LICENSE) for full terms.

*AYDAKAR UAV Team – Isparta University of Applied Sciences.*
