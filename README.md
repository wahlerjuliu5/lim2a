# lima: learned inertial measurement adjustments

A 3-DOF robotic manipulator used as a high-accuracy ground truth source to train a neural network that corrects IMU measurement errors. The trained model enables significantly improved double integration of accelerometer data, approaching drift-free inertial position tracking for short-to-medium time horizons witout external reference required at inference time.

## overview

Standard IMU double integration is unusable beyond a few seconds due to bias drift, noise accumulation, gravity misalignment, and temperature-dependent errors. These errors are systematic and learnable. LIMA collects synchronized IMU + encoder data from a precisely controlled manipulator, then trains an LSTM to predict and subtract the bias in real time.

## cad progress

![base shoulder joint](docs/img/base_shoulder.png)
![cross section](docs/img/base_shoulder_section.png)

## hardware

- **Arm:** 3-DOF serial chain (base yaw, shoulder pitch, elbow pitch), 2020 aluminium extrusion links, 3D printed PETG joint housings
- **Motors:** DFRobot FIT0185 (shoulder, 131:1), DFRobot FIT0186 (elbow + base, 43.8:1)
- **Drivers:** BTS7960 H-bridge per joint
- **IMU:** MPU-6050 or ICM-42688-P (TBD), rigidly mounted at end effector
- **MCU:** STM32 or ESP32 (TBD)
- **Link lengths:** upper arm 200mm, forearm 180mm

## repo structure

```
/cad
  lima.f3z           — Fusion 360 assembly (native)
/pcb
  ...
/docs
  /img
    base_shoulder.png
    base_shoulder_section.png

```

## ml approach

- **Architecture:** LSTM (sliding window of raw IMU readings)
- **Input:** ax, ay, az, gx, gy, gz, temperature per timestep
- **Output:** bias correction vector Δa (3-axis)
- **Labels:** ground truth acceleration from forward kinematics + Savitzky-Golay differentiation
- **Target:** >10x reduction in drift over 5-second double integration windows
- **Framework:** PyTorch
