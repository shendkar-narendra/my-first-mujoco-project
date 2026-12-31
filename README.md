
# Step 0 : set up environment ( python , mujoco ( our physics engine), pytorch, numpy, etc )

## Step 1 : Clone repo : " git clone https://github.com/google-deepmind/mujoco_menagerie.git" 

## Step 2 :  write explore.py ( file tells us about joints, positions , angles and no. of actuators we have on robot)
<img width="500" height="495" alt="Screenshot from 2026-12-27 09-47-36" src="https://github.com/user-attachments/assets/ad0f80d4-eca1-43a5-a125-5e6b5e83d122" /> 
<img width="400" height="500" alt="Screenshot from 2026-12-27 09-44-21" src="https://github.com/user-attachments/assets/4e35f43b-ce6c-4014-9c37-37816b2d73d5" />

## Step 3 : Vizualize the Aloha robotic hand using -m mujoco.viewer " python -m mujoco.viewer --mjcf=mujoco_menagerie/aloha/scene.xml "

<img width="1843" height="1050" alt="Screenshot from 2026-12-27 09-43-58" src="https://github.com/user-attachments/assets/9be93a44-9bc2-4b16-9c0f-a6f25dda1eb8" />

## Step 4: snapshot.py (take pictures with virtual cameras)
<img width="500" height="400" alt="Screenshot from 2026-12-27 20-01-51" src="https://github.com/user-attachments/assets/0ad911c4-d2cc-4367-ba12-5afe86a27535" />

<img width="901" height="107" alt="Screenshot from 2026-12-27 20-02-28" src="https://github.com/user-attachments/assets/e6782809-fe1f-4dad-8d9a-15558c6dc1ee" />

## The captured neutral position Images :
<img width="640" height="480" alt="overhead_cam" src="https://github.com/user-attachments/assets/7a7d5d6a-bff5-4429-9e97-88a19880a8b6" />
<img width="640" height="480" alt="teleoperator_pov" src="https://github.com/user-attachments/assets/b030bd6d-0de3-4b72-aa2d-6f226a416518" />

## Step 5: write move_arm.py (make the robot move)


<img width="884" height="935" alt="Screenshot from 2026-12-28 19-23-54" src="https://github.com/user-attachments/assets/7f283ccf-3957-4e43-b392-8af48a1476b9" />


https://github.com/user-attachments/assets/66b7db7d-91f8-4a9f-9557-8fd8d4e37788

## Step 6: write cloth.py ( make cloth lie flat on ground )
a computer can't simulate a smooth sheet directly, so we use a 15×15 grid of points connected by elastic forces, like a net.

<img width="915" height="1003" alt="Screenshot from 2026-12-29 20-36-02" src="https://github.com/user-attachments/assets/03345f2b-da8d-46ca-91c0-1d8d9b370f43" />
<img width="856" height="944" alt="Screenshot from 2026-12-29 20-37-08" src="https://github.com/user-attachments/assets/875d4e52-f782-479e-ab0c-37c52b4aeb10" />

## Step 7 : write reach.py ( reach.py -- move one gripper (left here) to a target point in space using inverse kinematics )

<img width="1196" height="955" alt="Screenshot from 2026-12-30 21-06-43" src="https://github.com/user-attachments/assets/ef7e1a02-2f36-45ed-bcb8-dbc7d5880d9d" />
<img width="1196" height="955" alt="Screenshot from 2026-12-30 21-06-55" src="https://github.com/user-attachments/assets/5aa4971b-48ca-4f3a-a4e0-a7d34eea8d34" />
<img width="798" height="284" alt="Screenshot from 2026-12-30 21-07-05" src="https://github.com/user-attachments/assets/5c41535e-ecac-48ae-ab1e-9bd5ddc2751c" />

https://github.com/user-attachments/assets/469e1d49-aa70-46ad-ab0c-2a6b5fef0a3a

## Step 8 : touch_cloth.py = correction to reach.py so that arm reaches cloth.

<img width="1920" height="1080" alt="Screenshot from 2026-12-31 21-21-46" src="https://github.com/user-attachments/assets/82badb3e-6fe2-45bc-91f7-d97e78f0d9c8" />

<img width="837" height="942" alt="Screenshot from 2026-12-31 21-22-23" src="https://github.com/user-attachments/assets/78170d91-c6dd-49aa-a3d2-ab6a81dd160f" />
<img width="837" height="942" alt="Screenshot from 2026-12-31 21-22-35" src="https://github.com/user-attachments/assets/ad1d905e-1f7b-4f39-89f0-a9ca93f62abc" />
