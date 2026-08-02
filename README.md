# 🔋 Android Battery EKF Estimator

[![Platform](https://img.shields.io/badge/Platform-Android%20API%2029%2B-green.svg)](https://developer.android.com)
[![Language](https://img.shields.io/badge/Language-Kotlin%20%7C%20C%2B%2B11-blue.svg)](https://kotlinlang.org/)
[![License](https://img.shields.io/badge/License-MIT-orange.svg)](LICENSE)

An open-source Android application that implements an **Extended Kalman Filter (EKF)** combined with a **2RC Equivalent Circuit Model (ECM)** and **Arrhenius Temperature Compensation** to estimate battery **State of Charge (SoC)** and **State of Health (SoH)** accurately in real-time.

---

## 🌟 Key Features

- ⚡ **Native C++ Extended Kalman Filter (EKF via JNI):** Real-time noise filtering for voltage and current measurements to calculate accurate SoC every second.
- 🔋 **2RC Equivalent Circuit Model (2RC ECM):** Models instantaneous ohmic voltage drops ($R_0$) and transient polarization dynamics ($R_1, C_1$ and $R_2, C_2$) of Lithium-Ion battery cells.
- 🌡️ **Arrhenius Temperature Compensation:** Dynamically scales internal resistance values ($R_0, R_1, R_2$) based on working temperature (°C / Kelvin) to maintain estimation accuracy across varying thermal environments.
- 📊 **State of Health (SoH) Calibration:** Utilizes Coulomb counting during full charge cycles (up to 100%) to calculate remaining battery capacity against design capacity.
- 💾 **Local Storage (Room Database):** Persists calibration history and battery health logs into an SQLite local database.
- 🔄 **Foreground Service:** Runs a background monitoring service (24/7) protected from OS process termination.

---

## 📐 Mathematical Model & Algorithms

### 1. 2RC Equivalent Circuit Model (ECM)
The terminal output voltage $U(t)$ is modeled as:
$$U(t) = OCV(SoC) - V_{RC1}(t) - V_{RC2}(t) - I_L(t) \cdot R_0(T)$$

Where:
- $OCV(SoC)$: Open Circuit Voltage obtained via linear interpolation across an 11-point Look-Up Table (LUT).
- $V_{RC1}, V_{RC2}$: Polarization voltages across short-term and long-term RC networks.
- $R_0(T), R_1(T), R_2(T)$: Thermal-compensated resistance values derived using Arrhenius equation:
$$\text{temp\_factor} = \exp\left(\frac{E_a}{R_{gas}} \left(\frac{1}{T} - \frac{1}{T_{ref}}\right)\right)$$

### 2. Extended Kalman Filter (EKF)
The system state vector $x_k$ at time step $k$:
$$x_k = \begin{bmatrix} SoC_k \\ V_{RC1,k} \\ V_{RC2,k} \end{bmatrix}$$

- **Prediction:** State prediction $x_k^-$ updated using current $I_L$ and elapsed time $\Delta t$.
- **Correction:** Measures actual terminal voltage $V_{measured}$, compares it with $U_{pred}$, and updates state estimates via Kalman Gain $K_k$.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Android BatteryManager Sensors] -->|Voltage, Current, Temp| B[BatteryMonitorService]
    B -->|JNI Call| C[KalmanEngine.kt]
    C -->|Native Code| D[native-lib.cpp EKF Core]
    D -->|Estimated SoC| C
    C -->|State Object| E[BatteryDataStream StateFlow]
    E -->|UI Update| F[MainActivity Dashboard]
    B -->|Calibrated SoH Record| G[Room Database SQLite]
    G -->|Observe| F
```

---

## 🛠️ Project Structure

```text
haha-master/
├── app/
│   ├── build.gradle.kts           # App dependencies & Room DB configuration
│   └── src/
│       └── main/
│           ├── cpp/
│           │   ├── CMakeLists.txt # CMake compilation configuration
│           │   └── native-lib.cpp # EKF algorithm, 2RC ECM & Arrhenius model
│           └── java/com/example/myapplication/
│               ├── AppDatabase.kt         # Room Database initialization
│               ├── BatteryAdapter.kt      # RecyclerView adapter for history list
│               ├── BatteryDao.kt          # SQLite Data Access Object
│               ├── BatteryDataStream.kt   # Real-time StateFlow stream
│               ├── BatteryMonitorService.kt # Background Foreground Service
│               ├── BatteryRecord.kt       # Calibration data entity
│               ├── KalmanEngine.kt        # JNI Bridge to C++ native code
│               └── MainActivity.kt        # UI Dashboard activity
├── build.gradle.kts
└── settings.gradle.kts
```

---

## 🚀 Setup & Execution Guide

### 1. Prerequisites
- **Android Studio:** Hedgehog (2023.1.1) or newer.
- **Android NDK:** Version `25.x` or above & **CMake** `3.22.1`.
- **Target Device:** Android 10 (API level 29) or higher.

### 2. Configure Target Device Battery Capacity
Before building, configure your device's original design capacity (in mAh) inside [`BatteryMonitorService.kt`](file:///c:/Users/tooi2/Downloads/haha-master/haha-master/app/src/main/java/com/example/myapplication/BatteryMonitorService.kt):

```kotlin
// Set to your device's factory design capacity (e.g., 4000.0, 4500.0, 5000.0 mAh)
private val DEVICE_DESIGN_CAPACITY_MAH = 4000.0
```

### 3. Build & Install
1. Clone or download the repository.
2. Open the project in Android Studio.
3. Wait for Gradle synchronization to finish.
4. Connect an Android device with USB Debugging enabled.
5. Click **Run (Shift + F10)** to install the app.

---

## 📖 User Manual & Calibration Workflow

1. **Launch App:** Upon launching, `BatteryMonitorService` starts a foreground service displaying a persistent notification.
2. **Monitor Dashboard:**
   - **SoC EKF:** Estimated State of Charge computed via Extended Kalman Filter.
   - **OS Battery:** Stock battery percentage reported by Android OS.
   - **Voltage & Current:** Instantaneous readings in Volts and Amperes.
   - **Charge Added:** Accumulated charge in mAh during the active charge session.
3. **SoH Calibration:**
   - Connect the charger and allow the device to charge uninterrupted until reaching **100%**.
   - The app automatically calculates total charge accumulated, computes SoH percentage, and commits a record to the Room database.

---

## 🐙 Uploading to GitHub

To push this repository to GitHub, execute the following commands in your terminal:

```bash
# 1. Initialize local Git repository (if not already done)
git init

# 2. Stage all files
git add .

# 3. Commit changes
git commit -m "docs: add English README and project guide"

# 4. Set default branch to main
git branch -M main

# 5. Link local repository to your remote GitHub repository
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# 6. Push code to GitHub
git push -u origin main
```

---

## 📄 License
This project is licensed under the **MIT License**.
