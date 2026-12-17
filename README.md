Hi, I'm Shuo Jiang (蒋硕) 👋
🎓 Education: B.Eng. in Robotics Engineering, Shandong University (Class of 2028, Top 21%)
💻 Focus: Embedded Software Development (MCU / FreeRTOS) · Flight Control · Computer Vision & Robotics Simulation
📫 Contact: 1836293881@qq.com
🛠️ Tech Stack

Embedded & Hardware

MCU / SoC: ESP32-S3 (ESP-IDF), STM32F103 (SPL / Standard Peripheral Library)
RTOS & Peripherals: FreeRTOS (Tasks, Semaphores, Queues), I2C, SPI, UART, PWM, ADC, DMA
Tools & EDA: Keil MDK, ESP-IDF, JLC EDA (嘉立创EDA), Git, VS Code

Languages & Robotics / CV

Languages: C, C++, Python
Simulation & Vision: PyBullet (gym-pybullet-drones), PyTorch, YOLOv8 / YOLOv1, OpenCV
🚀 Featured Projects
1. ESP32-S3 Quadrotor Flight Controller (ESP-IDF · FreeRTOS · C)
Built and refactored quadrotor flight control firmware targeting ESP32-S3, removing legacy hardware stubs and streamlining platform & Kconfig configurations.
Integrated MPU6050 (IMU) and VL53L1X (ToF ranging) via I2C, PMW3901 optical flow via SPI, PWM motor output, and ADC battery monitoring.
Tuned cascaded PID loops (rate, attitude, altitude) and sensor fusion under FreeRTOS multi-task scheduling (binary semaphores & message queues).
2. Dual-UAV Visual Tracking Simulation (PyBullet · PyTorch · IBVS)
Built a Leader-Follower dual-drone tracking environment in gym-pybullet-drones (240Hz physics / 48Hz control) and auto-collected 500 labeled samples via segmentation masks.
Implemented a lightweight YOLOv1 detector in PyTorch running at 24Hz on CPU for onboard target bounding-box prediction.
Designed an IBVS (Image-Based Visual Servoing) PID controller with 0.35m anti-windup clamping and target-loss search recovery feeding into DSLPIDControl.
3. Multi-Stage Agricultural Pest Detection (YOLOv8n · OpenCV · Python)
Trained a YOLOv8n detector (640×640, 50 epochs) across 3 pest growth stages (Adult, Larvae, Pupae).
Achieved 94.06%–94.24% mAP50 (91.25% Precision, up to 93.30% Recall) on the test set with real-time OpenCV camera/video inference.
🏆 Honors & Certifications
🥉 National 3rd Prize — 17th China College Students Service Outsourcing Innovation & Entrepreneurship Competition
🥉 National 3rd Prize — 19th National College Students Software Innovation Competition
📜 CET-4 / CET-6 · NCRE Level 2 (Python)
