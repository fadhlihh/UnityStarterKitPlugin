# 🎮 Unity Gameplay Utilities Plugin

A modular and reusable **Unity plugin** that provides common gameplay systems to speed up prototyping and production.  
Designed with clean separation of responsibilities and flexible usage for both 2D and 3D projects.

---

## ✨ Features

### 🧍 Character Systems
- **Character Movement**  
  Base movement logic for player or AI characters.
- **Character Animation Handler**  
  Centralized animation control synced with movement and actions.
- **Damageable**  
  Standardized health and damage handling.
- **Heal Item**  
  Restore health using pickup-based healing items.

---

### 🎮 Input & Player Actions
- **Input Manager**  
  Unified input handling for player controls.
- **Player Shooting**  
  Shooting mechanics with projectile support.
- **Collectible**  
  Pickup system for items such as score, ammo, or power-ups.
- **Interactable**  
  Interface-based interaction system for objects.

---

### 🧠 Gameplay Logic
- **Interval Action**  
  Execute actions repeatedly within a time interval.
- **Timer**  
  Generic timer utility for gameplay logic.
- **Countdown**  
  Countdown timer for levels, events, or challenges.
- **Goal Trigger**  
  Trigger-based goal or level completion logic.

---

### 🌍 World & Object Systems
- **Object Spawner**  
  Spawn objects using multiple positioning modes:
  - Point
  - Range
  - Random in Radius
- **Obstacle**  
  Base obstacle logic for hazards and level design.
- **Object Movement**
  - Rotating Movement  
  - Projectile Movement  
  - Interpolation Movement

---

### 🖥️ UI & Scene Management
- **Scene Loader**  
  Simple and extendable scene loading system.
- **Pop Up Manager**  
  Manage UI popups, dialogs, and overlays.

---

## 🧩 Design Goals
- Modular & reusable components
- Easy to extend and customize
- Suitable for **casual games**, **action games**, and **prototypes**
- Minimal dependencies

---

## 🚀 Getting Started
1. Import the plugin into your Unity project
2. Attach the required components to your GameObjects
3. Configure values via the Inspector
4. Extend or override behavior as needed

---

## 📦 Compatibility
- Unity 2021+
- Supports both **2D and 3D** projects
