# 📱 Silkreto Mobile Application

<div align="center">

<img src="assets/silkreto-logo-png.png" alt="Silkreto logo" width="220">

**A mobile-based decision-support application for silkworm health detection and monitoring.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow_Lite-FF6F00?logo=tensorflow&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)

</div>

---

## 🔎 Overview

**Silkreto** is a mobile application for detecting and monitoring visible health conditions in silkworm larvae. It combines camera and gallery image input with an integrated TensorFlow Lite YOLO model to identify:

- 🟢 **Healthy** larvae
- 🔴 **Unhealthy** larvae

The app provides bounding-box visualization, detection counts, health-risk guidance, monthly analytics, and locally stored scan history.

> ⚠️ Silkreto is a decision-support tool for observation and recordkeeping. It does not replace expert diagnosis or laboratory confirmation.

---

## ✨ Key Features

| Icon | Feature | Description |
|---|---|---|
| 📷 | **Camera Scanning** | Capture silkworm images directly with the device camera |
| 🖼️ | **Gallery Upload** | Select and crop images from the device gallery |
| 🧠 | **On-Device Detection** | Run the integrated YOLO TensorFlow Lite model locally |
| 🔲 | **Bounding Boxes** | Display detected larvae with Healthy and Unhealthy labels |
| 📊 | **Detection Summary** | Count Healthy and Unhealthy detections per scan |
| ⚠️ | **Health-Risk Guidance** | Show low, elevated, or critical risk guidance |
| 🕘 | **Local History** | Save and review scans using SQLite |
| 📈 | **Monthly Analytics** | Filter records and compare counts by month and year |
| 📥 | **Image Downloads** | Download raw or labeled images for later use |
| 📘 | **Built-In Manual** | View instructions, screenshots, and usage tips |

---

## 🧭 Application Sections

| Section | Purpose |
|---|---|
| 🏠 **Home** | Dashboard, monthly analytics, and scan trends |
| 📷 **Scan** | Capture and analyze an image using the camera |
| ☁️ **Upload** | Select, crop, and analyze an image from the gallery |
| 🕘 **History** | Filter, preview, manage, and download saved scans |
| 📖 **Manual** | Application guide and screenshot-based instructions |

---

## 📸 App Preview

<div align="center">

<img src="assets/About%20Mobile/Landing%20Page.png" alt="Silkreto landing page" width="220">
<img src="assets/About%20Mobile/Camera.png" alt="Silkreto camera" width="220">
<img src="assets/About%20Mobile/Camera%20Results.png" alt="Silkreto scan results" width="220">

<img src="assets/About%20Mobile/Upload%20Select.png" alt="Silkreto image upload" width="220">
<img src="assets/About%20Mobile/History.png" alt="Silkreto history" width="220">
<img src="assets/About%20Mobile/History%20Preview.png" alt="Silkreto history preview" width="220">

</div>

---

## ⚙️ Application Workflow

```text
Launch app
   |
   +-- Scan with camera  --+
   |                        |
   +-- Upload from gallery -+--> Crop to square --> Run TFLite model
                                                        |
                                                        v
                                             Generate detections
                                                        |
                        +-------------------------------+-------------------------------+
                        |                                                               |
                        v                                                               v
               Display bounding boxes                                      Count H and UH results
                        |                                                               |
                        +-------------------------------+-------------------------------+
                                                        |
                                                        v
                                        Compute health-risk guidance
                                                        |
                                                        v
                                  Save, preview, or export the result
```

---

## 🚦 Health-Risk Thresholds

The app calculates the unhealthy ratio as:

```text
Unhealthy ratio = Unhealthy count / (Healthy count + Unhealthy count)
```

| Risk Level | Unhealthy Ratio | Recommended Guidance |
|---|---:|---|
| 🟢 **Low Health Risk** | Below 10% | Maintain hygiene, good feeding practices, and stable conditions |
| 🟡 **Elevated Health Risk** | 10% to 24% | Increase sanitation, isolate symptomatic larvae, and stabilize the environment |
| 🔴 **Critical Health Risk** | 25% and above | Consider stopping the batch and conduct full sanitation before restarting |

These labels are shown after detection in the Scan and Upload result screens.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Mobile Framework | Flutter |
| Language | Dart |
| Model Runtime | TensorFlow Lite |
| Model Format | `.tflite` |
| Image Processing | `package:image` |
| Camera | `camera` and `image_picker` |
| Local Database | SQLite through `sqflite` |
| Local Settings | `shared_preferences` |
| Permissions | `permission_handler` and `app_settings` |
| Charts | `fl_chart` and custom painters |
| Typography | Google Fonts |

---

## 🧠 Detection Model

The app loads the TensorFlow Lite model from:

```text
assets/model/best_float32.tflite
```

| Setting | Value |
|---|---:|
| Input size | 640 × 640 × 3 |
| Classes | Healthy, Unhealthy |
| Confidence threshold | 0.45 |
| IoU threshold | 0.50 |
| Inference threads | 4 |

Bounding boxes and detection counts are produced locally on the device.

---

## 🚀 Getting Started

### ✅ Prerequisites

- Flutter SDK
- Android SDK or a compatible Android device/emulator
- Dart SDK included with Flutter

### 📦 Installation

From the repository root:

```powershell
flutter pub get
```

### ▶️ Run the Application

```powershell
flutter run
```

To select a specific device:

```powershell
flutter devices
flutter run -d <device-id>
```

### 📱 Android Build

```powershell
flutter build apk --release
```

The generated APK is placed under:

```text
build\app\outputs\flutter-apk\
```

---

## 🔐 Permissions and Data

Silkreto may request:

- 📷 **Camera access** for live scanning
- 🖼️ **Gallery access** for image selection
- 💾 **Storage or media access** for saving images and scan exports

Scan records and image paths are stored locally on the device. The application does not require a cloud database for its core workflow.

---

## ⚠️ Limitations

- Detection accuracy depends on image quality, lighting, focus, angle, and framing.
- Blurred, cropped, crowded, or overlapping larvae may reduce performance.
- The model identifies visible abnormalities and should not be treated as a laboratory diagnosis.
- The unhealthy label refers to visible conditions that may be associated with disease or environmental stress.

For better results:

- Use clear, well-lit images.
- Keep silkworms centered and clearly separated.
- Avoid motion blur, glare, heavy shadows, and dense overcrowding.
- Use a leaf or green-based background when possible.

---

## 👥 Project Team

### Institution

**Don Mariano Marcos Memorial State University - South La Union Campus**
College of Computer Science

### Student Researchers

- Judiel G. Legaspina
- Renalyn C. Catabay
- Jessa C. Fajardo
- Mary Joy K. Madriaga
- Jerico C. Prado
- Jan Leigh D. Romero

### Project Adviser

- Fernan H. Mendoza, DIT

---

## 📬 Contact

For questions or academic collaboration, you may contact:

📧 [legaspinajudiel10@gmail.com](mailto:legaspinajudiel10@gmail.com)

Please include a brief description of your request and intended use.
