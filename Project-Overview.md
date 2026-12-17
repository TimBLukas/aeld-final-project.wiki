# Overview

The goal of this project is to develop a standalone, wearable gesture-recognition system based on a Raspberry Pi Zero W and an MPU6050 motion sensor.
The sensor will continuously provide three-axis acceleration and angular-velocity data.
The system will process that data locally with a lightweight machine-learning model to recognize predefined hand and arm gestures and provide feedback through LEDs or application-level actions.

The goal is to build an end-to-end embedded system, including hardware integration, a customized embedded Linux image, real-time sensor processing, and on-device inference. Recognition accuracy, inference latency, and resource consumption will be evaluated. The system will operate without cloud services.

```mermaid
flowchart LR
    subgraph Host[Development PC]
        Train[Train model with scikit-learn]
    end
    subgraph Pi[Raspberry Pi Zero W with Buildroot Linux]
        Driver[inv_mpu6050 IIO driver] --> App[Preprocessing and inference]
        App --> GPIO[GPIO control]
    end
    Sensor[MPU6050] -->|I2C and INT| Driver
    GPIO --> LEDs[LEDs with resistors]
    Power[USB supply, battery optional] --> Pi
    Train -. exported model .-> App
```

The target architecture will look as follows:
```mermaid
flowchart TB
    subgraph Host[Development PC]
        CSV[Recorded gesture data] --> Train[Training with scikit-learn] --> Export[C model export with emlearn]
    end

    subgraph Target[Raspberry Pi Zero W]
        subgraph User[User space application]
            Sample[Sampling thread] --> Buffer[Sample buffer]
            Buffer --> Features[Windowing and features]
            Features --> Model[Gesture classifier]
            Model --> LED[LED control with libgpiod]
            Buffer --> Record[Recording mode]
        end
        subgraph Kernel[Linux kernel]
            IIO[inv_mpu6050 IIO driver]
            I2C[I2C driver]
            GPIO[GPIO driver]
        end
        IIO -->|/dev/iio:device| Sample
        I2C --> IIO
        LED --> GPIO
    end

    Sensor[MPU6050] -->|I2C data| I2C
    Sensor -->|INT| IIO
    GPIO --> LEDs[LEDs]
    Record -->|CSV via SSH| CSV
    Export -.->|compiled into application| Model
```

# Target Build System

Buildroot will be used to build a embedded Linux system for the Raspberry Pi Zero W.
The image will include the Linux kernel, the required device-tree and I2C support, and the software needed for sensor acquisition and local inference.

# Hardware Platform

The target platform is the Raspberry Pi Zero W.
The MPU6050 sensor will connect over I2C; LEDs and resistors will provide gesture-recognition feedback.
The project also requires a breadboard, jumper wires, a 32 GB MicroSD card, a Micro-USB power supply, and a battery with a power-management module for portable operation.

The project will use Buildroot to configure and build the platform image.

Hardware support:
The course notes specifically mention the Pi Zero W as supported hardware, and Buildroot ships `raspberrypi0w_defconfig`.
I will buy the hardware myself.

# Open Source Projects Used

- [Buildroot](https://buildroot.org/) for the embedded Linux build.
- Linux kernel and device-tree support for the target hardware and I2C interface [Linux Repo](https://github.com/raspberrypi/linux).
- NumPy and scikit-learn for model development and evaluation: [NumPy](https://numpy.org/), [scikit-learn](https://scikit-learn.org/stable/), [emlearn](https://github.com/emlearn/emlearn).

# Previously Discussed Content

Buildroot external tree and custom packages (Image and application), cross compilation (application), init scripts (start at boot), multithreading (seperate sampling and inference).

# New Content

**Topics covered in class but not used in previous assignments:**

- Device tree: an overlay will describe the MPU6050 on the I2C bus, including its interrupt pin.

**Topics not yet covered in class:**

- Linux IIO subsystem: the `inv_mpu6050` driver will provide accelerometer and gyroscope data to the application.
- Sensor data collection and preprocessing: recorded samples will be split into time windows and turned into features.
- Machine learning: a gesture classifier will be trained on the development PC with scikit-learn.
- On-device inference: the model will be exported to C with emlearn and run locally on the Raspberry Pi Zero W.
- GPIO control: the application will drive LEDs to show the recognized gesture.
- Performance evaluation: accuracy, latency, CPU load and memory use will be measured on the target.

# Shared Material

N/A

# Source Code Organization

This is an individual project, so this repository holds both the Buildroot configuration, application source, training scripts and wiki..

# Team project members

Just one project member (me).

# Schedule Page

[Schedule](https://github.com/users/TimBLukas/projects/3)
