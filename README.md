# Hi, I'm Akshat 👋

I build robots that learn and web apps that ship fast. Right now I'm training a
reinforcement-learning controller to drive a low-cost LiDAR robot, and comparing it with ROS 2 Nav2.
Outside code I'm into video editing, drawing and gaming.

## Featured projects

### 🤖 [rl-lidar-navigation](https://github.com/akshatsuman2006-beep/rl-lidar-navigation)
A Soft Actor-Critic navigation controller for a skid-steer robot with a 360° LiDAR.
- My own 2D Gymnasium simulator with vectorised ray-cast LiDAR, about 0.3 ms per step, which made
  500k training steps practical on a laptop
- Domain randomisation and a curriculum (open room → boxes → tight spaces → moving obstacles)
- A ROS 2 Jazzy node that runs the trained policy in NumPy only, small enough for a Raspberry Pi 5
- 80 % goal-reaching on 20 unseen test maps after only 120k of 500k training steps

`Python` `PyTorch` `Stable-Baselines3` `Gymnasium` `ROS 2` `Gazebo`

### ⚖️ CAWTS: Court Attendance & Witness Tracking System *(private repo)*
A full-stack system for tracking cases, court sessions, summons, witness attendance, testimony and
expense claims. It has a React + shadcn/ui web app, a NestJS + Prisma + PostgreSQL API with JWT
auth, and a Next.js live queue display for the courtroom.

`TypeScript` `React` `NestJS` `Prisma` `PostgreSQL` `Next.js`

## Tech I use

**Robotics & ML:** Python · PyTorch · Stable-Baselines3 · Gymnasium · NumPy · ROS 2 (Jazzy) ·
Gazebo Harmonic · Nav2 · SLAM Toolbox · ESP32 · Autodesk Fusion

**Web:** TypeScript · JavaScript · React · Next.js · Vite · Tailwind / shadcn/ui · NestJS · Prisma ·
PostgreSQL · Vercel
