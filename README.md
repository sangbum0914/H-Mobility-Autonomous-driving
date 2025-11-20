### H-Mobility: Advanced Autonomous Driving Course

#### 1. Source Files

The project comprises five packages located in the `./src` directory:

- `camera_perception_pkg`
- `decision_making_pkg`
- `interfaces_pkg`
- `lidar_perception_pkg`
- `serial_communication_pkg`

#### 2. Sensor Configuration

The system utilizes the following hardware:

- **Monocular Camera**: Provides visual perception for path planning.
- **1D LiDAR**: Detects obstacles and measures distances.
- **RC Car**: Serves as the autonomous vehicle platform.

#### 3. Autonomous Driving Workflow

The autonomous driving logic adheres to the following regulations:

1. Utilize a bird’s-eye view (BEV) transformation with the monocular camera to analyze and plan the path.
2. Halt the vehicle if an obstacle is detected within a critical range using the 1D LiDAR.
3. Control the steering motor and DC motor through an Arduino interface for precise vehicle actuation.



![image](https://github.com/SKKUAutoLab/H-Mobility-Autonomous-Advanced-Course/assets/68187536/b6db43ea-88f0-41b2-bbd4-5c63d30a21ce)

![자율주행 심화과정 일정](https://github.com/SKKUAutoLab/H-Mobility-Autonomous-Advanced-Course/assets/68187536/f6ba58ab-cba2-4555-ab0c-36b6dcb18780)

![성균관대학교_자과캠_캠퍼스맵_v2](https://github.com/SKKUAutoLab/H-Mobility-Autonomous-Advanced-Course/assets/68187536/6787b15d-2aa5-4854-9df1-5307e4d48119)

