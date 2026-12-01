# oppa-humanoid-ver.2
https://github.com/user-attachments/assets/dcde76cf-f57e-4e33-8e56-a8c3d2c2ad80
# Video to Unitree G1 Dance: Motion Imitation Pipeline

This project teaches a simulated **Unitree G1 humanoid robot** to imitate human dance movements from a reference video.

The system combines human motion estimation, motion retargeting, physics simulation, and reinforcement learning. It first converts a human dance video into a reference motion for the G1, then trains an AI policy to reproduce that motion while maintaining balance under different physical conditions.

The entire process is organized into five main stages.

## The Big Picture: One Pipeline, Five Stages

<p align="center">
  <img width="411" height="530" alt="image" src="https://github.com/user-attachments/assets/d0d1c9f4-c20f-40ad-a37f-16d26dfdaf2a" />
</p>

The pipeline follows five main stages:

1. **Video-to-Robot Motion:** Extract human movements from a dance video and convert them into the G1's 29 joint movements.
2. **Reinforcement Learning Training:** Train thousands of simulated G1 robots to follow the reference motion while maintaining balance.
3. **Robot Control:** Use the trained AI policy to control the robot's joints in real time.
4. **Model Export:** Export the trained policy into ONNX format and verify its outputs.
5. **Evaluation and Recording:** Test the trained policy under normal and randomized physical conditions and record the results.

**Key idea:** The reference motion describes what the robot should do, while the trained AI learns how to perform those movements without falling. Each part has a different responsibility, from generating the dance motion to learning stable physical control.

---

## Stage 1: Video-to-Robot Motion Generation

The first stage converts a human dance video into a reference motion that the Unitree G1 can follow.

The system uses two main components: **GVHMR** and **GMR**.

### 1. Human Motion Estimation

The system uses **GVHMR** to analyze the input dance video.

GVHMR estimates the human body's 3D pose in every video frame, reconstructing how the dancer's body moves over time.

This provides the 3D motion information needed for the next stage.

### 2. Motion Retargeting

The extracted human movements are passed to **GMR**, which transfers the human motion onto the Unitree G1's 29 joints.

Since humans and robots have different body proportions and joint structures, their movements cannot be copied directly.

GMR converts the human body movements into robot joint movements that match the G1's structure.

### 3. Motion Post-processing

After retargeting, the generated motion is cleaned up to improve its quality.

The post-processing steps include:

- Smoothing sudden movements and shaking.
- Keeping the feet properly positioned on the floor.
- Adding short, smooth starting and ending movements.

These adjustments help produce a more natural and consistent reference motion.

**Output:**

The result is the **reference motion**, which describes how the robot should perform the dance.

Unlike the training environment, this reference is only an animation. It does not include gravity or physical constraints, so the robot cannot fall in this representation.

This is the reference animation shown in the right-hand panel of the comparison videos.

---

## Stage 2: Simulation Environment and Reinforcement Learning Training

After generating the reference motion, the next stage teaches the robot how to perform the dance while maintaining physical stability.

The system uses a physics-based simulation to train **4,096 Unitree G1 robots simultaneously** on the GPU.

Unlike the reference animation, these simulated robots are affected by gravity and physical forces. They can lose balance and fall.

### 1. Learning to Follow the Reference

Each simulated robot attempts to reproduce the reference dance motion.

The reward system evaluates how well each robot performs:

- **Positive reward:** The robot receives a reward when its pose matches the reference motion.
- **Episode reset:** The robot is reset when it falls or moves too far away from the reference.

Through repeated attempts, the AI gradually learns which control actions produce better movement and stability.

### 2. Training Process

The project uses reinforcement learning to improve the robot's control policy through repeated interactions with the simulated environment.

The training process runs for approximately:

- **Over 30,000 training rounds**
- **Approximately 15 hours of training**
- **4,096 parallel simulated robots**

Training multiple robots simultaneously allows the AI to collect experience from many simulation environments at the same time.

### 3. Robustness Training

To make the trained policy more robust, the simulation introduces randomized physical conditions during training.

These include:

- Random external pushes.
- Different floor friction levels.
- Sensor noise.
- Small changes in robot weight distribution.

This encourages the AI to maintain balance even when the physical conditions are not exactly the same as expected.

**Output:**

A trained AI policy that learns how to reproduce the reference dance while responding to the robot's physical condition.

---

## Stage 3: Real-time Robot Control

After training is complete, the AI policy controls the robot by continuously observing its physical condition and generating joint commands.

The control loop operates at **50 Hz**, meaning the robot receives new control commands 50 times per second.

Each control cycle follows four steps:

### 1. Observe

The AI receives information from the robot's sensors, including:

- Joint positions (angles).
- Joint velocities.
- Body tilt.
- Body rotation.

### 2. Reference Comparison

The AI checks the current reference motion to determine the desired position of each joint at that moment.

### 3. Action Generation

The trained policy produces **29 output values**, with one target angle for each of the robot's 29 joints.

### 4. Motor Control

The robot's motors move toward the target joint angles.

This process continuously repeats, allowing the robot to follow the dance while adjusting its movements according to its current physical condition.

**Key idea:** The AI does not simply replay a fixed animation. It observes the robot's condition and generates new joint targets to follow the reference motion while maintaining balance.

---

## Stage 4: Policy Export and Verification

After training is complete, the trained AI policy is exported into **ONNX format**.

ONNX allows the trained policy to be used by robot control software without requiring the original training environment.

**Output:**

`policy.onnx`

This file contains the trained policy that can be loaded and executed by compatible robot control software.

### Policy Verification

Before using the exported model, its outputs are checked against the original trained policy.

The purpose is to verify that the ONNX model produces the same control outputs as the original model.

The verification was successful, confirming that the exported model behaves consistently with the training policy.

---

## Stage 5: Policy Evaluation and Video Recording

The final stage evaluates how well the trained policy performs under different physical conditions.

To avoid relying only on the training environment, the evaluation uses a **separate simulator**.

The system performs **390 test dances**, divided into two groups.

### 1. Normal Physics Evaluation

Half of the tests use normal physical conditions.

This checks whether the trained policy can reliably reproduce the reference dance under standard simulation conditions.

### 2. Randomized Physics Evaluation

The other half use more challenging randomized conditions, including:

- Different robot weight.
- Different floor friction.
- Different motor strength.
- Control delay between sensor readings and motor responses.

Control delay is the time between the robot receiving sensor information and its motors responding to the control commands.

The purpose is to measure how well the policy handles changes in its physical environment.

### 3. Evaluation Metrics

The evaluation focuses on two main measurements:

- **Fall Rate:** How often the robot loses balance and falls.
- **Motion Accuracy:** How closely the robot follows the reference dance.

These measurements help identify the strengths and weaknesses of the trained policy.

### 4. Video Visualization

https://github.com/user-attachments/assets/dcde76cf-f57e-4e33-8e56-a8c3d2c2ad80

To make the evaluation easier to understand, individual test runs are visualized using three side-by-side panels:

1. **Human Dancer:** The original human dance video.
2. **Simulated Robot:** The G1 performing the dance using the trained policy.
3. **Reference Motion:** The target animation generated during Stage 1.

This comparison makes it possible to evaluate the robot's movements visually and identify differences between the reference and the actual simulated performance.

---

## Results: Experiment E002

The E002 experiment shows that the trained policy performs well under normal physical conditions but struggles when control delay becomes significant.

### Overall Performance

| Test Condition | Result |
|---|---|
| Normal Physics | 100% of runs completed without falling |
| Randomized Physics | 69% of runs completed without falling |

The policy achieved perfect balance performance under normal physics. However, its stability decreased under more challenging randomized conditions.

### Control Delay Analysis

Further testing identified **control delay** as the main weakness.

The results show a significant decrease in stability as the delay increases:

| Control Delay | Fall Rate |
|---|---|
| 0 ms | 0% |
| 20 ms | 0% |
| 40 ms | 88% |

The main reason is that the E002 training process did not include randomized control delays.

As a result, the policy did not learn how to compensate for delayed motor responses.

This is an important limitation because real robots also experience some level of control delay.

**Key Finding:** The policy can perform the dance reliably under normal conditions, but its stability decreases significantly when control delay is introduced.

---

## Next Steps: Experiment E003

The next experiment will focus on improving the policy's robustness against control delay.

### 1. Train with Randomized Control Delay

**E003** will introduce randomized control delays during reinforcement learning training.

This will expose the robot to different response times while learning, helping the policy adapt to delayed sensor and motor responses.

### 2. Improve Real-world Robustness

The main objective is to improve the robot's ability to maintain balance when operating under more realistic control conditions.

The new policy will then be evaluated again to determine whether training with randomized delays reduces the fall rate.

---

## Re-running Individual Stages

The pipeline can be updated by repeating the stages affected by a change.

For example:

- If the input dance video or motion retargeting process changes, regenerate the reference motion and repeat the training and following stages.
- If the reward system or training conditions change, repeat the reinforcement learning training and export the new policy.
- If the control policy changes, export the updated model and verify its outputs before evaluation.
- If only the evaluation conditions change, the existing trained policy can be reused for new evaluation runs.
- If only the video visualization needs to be changed, the existing evaluation results can be used to generate new comparison videos.

This approach helps separate motion generation, policy training, model export, and evaluation during development.

---

## Final Concept

The main idea behind this project is to separate **motion generation** from **motion control**.

- **Motion Generation (GVHMR + GMR):** Determines what movements the robot should perform by converting a human dance video into a robot reference motion.
- **Reinforcement Learning:** Teaches the robot how to perform those movements while maintaining balance under physical conditions.
- **Policy Execution:** Continuously observes the robot's condition and generates target joint angles.
- **Policy Export (ONNX):** Converts the trained AI into a format that can be used by compatible robot control software.
- **Evaluation:** Measures how well the trained policy performs under normal and challenging physical conditions.

Think of the reference motion as a dance choreography. It tells the robot what movements to follow, while the trained AI acts like a dancer's ability to maintain balance and adjust movements when physical conditions change.

By combining motion retargeting and reinforcement learning, this project aims to make the Unitree G1 imitate human dance movements while maintaining physical stability.

The E002 results demonstrate strong performance under normal conditions, while the E003 experiment aims to address the main weakness: **control delay**.
