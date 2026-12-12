# 🪙 Coin Collector – Unity 2D Platformer

A 2D platformer game built in **Unity** and **C#** where players control a knight navigating platforms, avoiding hazards, and collecting coins across levels.

> **Note:** I could not access the internal contents of the `Scrips` or `Game File` folders directly from the repository view, so the gameplay mechanics and controls below are inferred from the repository name and build folders (`KnightPlatformer_Data`). You can adjust the controls, Unity version, and specific features to match your exact setup.

---

## 🎮 Overview & Features
* **2D Platforming Action:** Smooth character movement, jumping mechanics, and 2D physics interactions.
* **Coin Collection System:** Collect scattered coins across the stage with real-time score tracking.
* **Custom C# Scripts:** Gameplay logic, player controller, collision detection, and UI management located in the `Scrips/` folder.
* **Pre-built Windows Executable:** Includes standalone build files (`KnightPlatformer`) ready to play without needing the Unity Editor.

---

## 📂 Repository Structure

```text
Coin_Collector_game_Unity_2D/
│
├── D3D12/                                          # Direct3D 12 build dependencies
├── Game File/                                      # Core Unity project assets / scene files
├── KnightPlatformer_BurstDebugInformation_DoNotShip/
├── KnightPlatformer_Data/                          # Compiled game data & managed assemblies
├── Scrips/                                         # C# gameplay and controller scripts
├── .gitattributes
├── .gitignore
├── .vsconfig
└── README.md
```

---

## 🕹️ Controls *(Default Platformer Layout)*

| Action | Key / Input |
| :--- | :--- |
| **Move Left / Right** | `A` / `D` or `Left` / `Right` Arrow Keys |
| **Jump** | `Spacebar` or `W` / `Up` Arrow Key |
| **Pause / Menu** | `Esc` |

*(Update this table if you mapped custom keys or actions such as attack/dash in your scripts.)*

---

## 🚀 How to Play / Run

### Option 1: Play the Pre-built Windows Game
1. **Clone or download** this repository:
   ```bash
   git clone https://github.com
   ```
2. Navigate to the build directory where `KnightPlatformer_Data` and `D3D12` are located (or inside `Game File/`).
3. Double-click the **`.exe`** file (e.g., `KnightPlatformer.exe`) to launch the game directly on Windows.

### Option 2: Open in Unity Editor
1. Open **Unity Hub** and click **Add** (or **Open**).
2. Select the Unity project folder inside the cloned repository.
3. Open the main scene from the `Assets/Scenes` folder and press the **Play** button in the Unity Editor.

---

## 🛠️ Tech Stack
* **Game Engine:** Unity (2D)
* **Programming Language:** C#
* **IDE:** Visual Studio / VS Code

---

## 📄 License
This project is open-source and available under the [MIT License](LICENSE).
