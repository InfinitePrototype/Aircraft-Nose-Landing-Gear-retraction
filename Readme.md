# Aircraft Nose Landing Gear – Retraction & Steering Mechanism

A SolidWorks-based mechanical design and motion simulation of an aircraft nose landing gear assembly, featuring an integrated steering mechanism and a retractable landing gear configuration.

## Project Overview

This project focuses on the 3D modelling, assembly, and motion simulation of an aircraft nose landing gear system. The mechanism is designed to demonstrate two primary degrees of motion:

1. **Steering:** Rotation of the nose wheel about the vertical shock-strut axis.
2. **Retraction:** Folding of the landing gear assembly into the aircraft fuselage through a linkage mechanism.

The complete assembly consists of **19 components incorporating 14 unique part designs**, modelled and assembled using SolidWorks.

## Key Features

- Complete 3D modelling of the nose landing gear assembly.
- Steering mechanism with a rotational range of **-90° to +80°**.
- Retractable landing gear mechanism with a folding range of **0° to 90°**.
- Four-bar linkage-based retraction mechanism.
- Scissor-type torque links for maintaining alignment during steering and shock-strut compression.
- Assembly constraints and motion studies to demonstrate the mechanism's operation.
- Separate motion studies for steering, torque-link movement, and landing gear retraction.

## Mechanical Design and Components

The assembly consists of the following major components:

| Component | Function |
|---|---|
| Outer Cylinder | Main structural body of the shock strut |
| Piston Shaft | Sliding member of the shock strut, incorporating the wheel fork |
| A-Frame | Supports and guides the retraction mechanism |
| Drag Actuator Rod | Drives the retraction linkage |
| Steering Collar Flange | Transfers steering rotation |
| Steering Control Lever | Provides steering input |
| Upper Torque Link | Upper member of the scissor linkage |
| Lower Torque Link | Lower member of the scissor linkage |
| Wheel Rim and Tire | Wheel assembly |
| Pivot Pins | Connect and provide rotational joints between components |

The assembly also incorporates trunnion, hinge, and linkage connections required for the intended motions.

## Mechanism and Working Principle

### 1. Landing Gear Retraction

The retraction mechanism operates through an A-frame and drag actuator rod arrangement.

- The aircraft structure acts as the fixed reference.
- The A-frame rotates about its hinge connection.
- The drag rod maintains a constant length of **563.8 mm**.
- The resulting linkage motion causes the landing gear strut to fold about the horizontal trunnion axis.

The mechanism demonstrates approximately 90° of strut folding, with an A-frame swing of approximately 43.5°.

### 2. Nose Wheel Steering

The steering mechanism enables the nose wheel to rotate about the vertical axis of the shock strut.

The steering input is transmitted through:
- Steering control lever
- Steering collar
- Connected torque-link and piston assembly

A limit-angle constraint controls the steering range from -90° to +80°. The upper limit also provides clearance between the steering lever and drag rod in the stowed configuration.

### 3. Shock-Strut and Torque-Link Movement

The scissor-type torque links connect the outer cylinder and piston assembly.

Their purpose is to maintain rotational alignment of the piston and wheel assembly while permitting axial movement during shock-strut compression.

The model includes a limit-distance constraint to control the link span and prevent the mechanism from reaching its straightened lock-out configuration.

## Motion Studies

Motion studies were created in SolidWorks to demonstrate the kinematic behaviour of the assembly.

The submitted studies include:

- Steering movement of the nose wheel.
- Movement of the scissor torque links.
- Retraction and extension of the landing gear assembly.

The corresponding simulation videos are available in the `Motion-Studies` directory.

## Software and Tools

- **CAD Software:** SOLIDWORKS
- **Modelling:** 3D Part Modelling and Assembly Design
- **Assembly:** Mechanical Mates and Motion Constraints
- **Simulation:** SolidWorks Motion Studies

## Repository Structure

```text
aircraft-nose-landing-gear-mechanism/
│
├── README.md
│
├── Part-Files/
│   ├── Final-Assembly.SLDASM
│   └── Individual-Parts/
│       ├── Outer-Cylinder.SLDPRT
│       ├── Piston-Shaft.SLDPRT
│       ├── A-Frame.SLDPRT
│       └── ...
│
├── Motion-Studies/
│   ├── motion-study.mp4
│   └── motion-study-2.mp4
│
├── Presentation/
│   └── Aircraft-Gear-Retraction-and-Steering.pptx
│
└── Images/
    └── Assembly-Overview.png
```

*The directory structure above is a suggested organization for the GitHub repository.*

## How to View the Project

1. Clone or download this repository.
2. Open `Final-Assembly.SLDASM` using SOLIDWORKS.
3. Ensure the individual part files are available in their referenced locations.
4. Explore the assembly, component relationships, and mechanical constraints.
5. Open the motion-study videos to observe the steering and retraction mechanisms.

**Note:** SolidWorks is required to open and modify the native `.SLDPRT` and `.SLDASM` files. The MP4 files can be viewed using any standard video player.

## Project Details

- **Project:** Aircraft Nose Landing Gear Retraction and Steering
- **Course:** ME202 – [Course title, if desired]
- **Project Update:** Final Submission
- **CAD Platform:** SOLIDWORKS
- **Total Assembly Components:** 19
- **Unique Part Designs:** 14

## Author

**Shrihari Rao**

B.Tech – Mechanical Engineering  
Indian Institute of Technology Dharwad

- GitHub: [Your GitHub Profile](https://github.com/)
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/)

---

*An academic mechanical design project exploring aircraft landing gear kinematics, linkage mechanisms, assembly design, and CAD-based motion simulation.*