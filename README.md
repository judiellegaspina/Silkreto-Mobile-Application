# 📱 Silkreto Mobile Application

<div align="center">

<img src="assets/silkreto-logo-png.png" alt="Silkreto logo" width="200">

**A mobile app that helps users observe silkworm health through image-based detection.**

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![TensorFlow Lite](https://img.shields.io/badge/TensorFlow_Lite-FF6F00?logo=tensorflow&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)

</div>

---

## 🔎 About

Silkreto analyzes silkworm images from the camera or gallery using an on-device TensorFlow Lite model. Results show detected larvae, bounding boxes, and Healthy or Unhealthy counts. Users can also view general health-risk guidance, review saved scans, and check monthly analytics.

> ⚠️ Silkreto is a decision-support tool. It does not replace expert diagnosis or laboratory testing.

## ✨ Features

- 📷 Capture an image or choose one from the gallery.
- ✂️ Crop an image before analysis.
- 🧠 Detect silkworms and show labeled bounding boxes.
- 📊 View Healthy and Unhealthy counts and general risk guidance.
- 🕘 Save and review scans in local history.
- 📈 Review scan-count analytics by month and year.
- 📥 Download raw or labeled scan images.
- 📖 Read the in-app user manual.

## 📸 App Preview

<div align="center">

<img src="assets/About%20Mobile/Camera%20Results.png" alt="Scan results" width="200">
<img src="assets/About%20Mobile/Upload%20Results.png" alt="Upload results" width="200">
<img src="assets/About%20Mobile/History.png" alt="Scan history" width="200">

</div>

## 🚦 Health-Risk Guidance

Risk guidance is based on the share of detected larvae classified as Unhealthy:

```text
Unhealthy count / (Healthy count + Unhealthy count)
```

| Level | Unhealthy share |
|---|---:|
| 🟢 Low | Below 10% |
| 🟡 Elevated | 10% to below 25% |
| 🔴 Critical | 25% or more |

The app also provides general care and sanitation recommendations. These results refer to visible signs and are not a confirmed diagnosis.

## 🚀 Run the App

### Requirements

- Flutter SDK
- Android SDK and an Android device or emulator

### Setup

Run these commands from the repository root:

```powershell
flutter pub get
flutter run
```

To build a release APK:

```powershell
flutter build apk --release
```

The model is included at `assets/model/best_float32.tflite`.

## 🔐 Data and Limitations

- Scan history is stored locally on the device.
- Detection quality can vary with lighting, focus, image angle, and how clearly larvae are visible.
- Crowded or overlapping larvae may be harder to detect.
- Unhealthy signs may be associated with disease or environmental stress; consult a qualified expert when needed.

For clearer results, use a well-lit, focused image with larvae visible and separated.

## 👥 Project Team

**Don Mariano Marcos Memorial State University - South La Union Campus**
College of Computer Science

- Judiel G. Legaspina
- Renalyn C. Catabay
- Jessa C. Fajardo
- Mary Joy K. Madriaga
- Jerico C. Prado
- Jan Leigh D. Romero

**Thesis adviser:** Fernan H. Mendoza, DIT

## 📬 Contact

For questions or academic collaboration:
[legaspinajudiel10@gmail.com](mailto:legaspinajudiel10@gmail.com)
