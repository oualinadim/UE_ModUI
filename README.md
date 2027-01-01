
# UE-ModUI  Modular UI Widget System for Unreal Engine 5.5

# Over view

## main menu 
 <img width="720" height="480" alt="Sequence 01_1" src="https://github.com/user-attachments/assets/60e61c55-45bb-44b2-a402-69aa91567c15" />


## quit popup 
<img width="720" height="480" alt="Sequence 01" src="https://github.com/user-attachments/assets/691d7af5-3526-46ca-b05d-6c78d5584e6f" />


## settings menu
<img width="720" height="480" alt="Sequence 01_3" src="https://github.com/user-attachments/assets/3b8cddeb-991b-4932-b4fd-460c45d8c9e4" />






**UE-ModUI** is a modular, ready-to-use base widget system built for **Unreal Engine 5.5**.  
Instead of spending 4 to 5 hours building a basic, functional menu from scratch every time you start a new game, you can simply import this system into your project and get straight to work.

---

##  Live Demo

Want to test it without opening Unreal Engine?  
Download the Windows build from itch.io and run **`UE_ModUI.exe`**:  
👉 **[Play / Download UE-ModUI on itch.io](https://nadimoua.itch.io/ue-modui)**

---

##  Why I Made This

After working on several game projects in Unreal Engine
I realized I had never taken the time to build a truly clean complete and reusable menu system
I got tired of redoing the same UI work over and over so I created **UE-ModUI**
a solid foundation you can drop into any game project so your menus are ready right away

---

##  Tech Stack

* **Engine:** Unreal Engine 5.5
* **Languages:** Blueprints & C++
* **Plugins:** Common UI Plugin

---

## 🚀 How to Run & Install

### Option 1: Try the Demo (Windows)
1. Go to [nadimoua.itch.io/ue-modui](https://nadimoua.itch.io/ue-modui)
2. Download the build
3. Extract the files and run **`UE_ModUI.exe`**

### Option 2: Open as a Full Project in Unreal Engine
1. Download or clone this GitHub repository
2. Make sure the files are **uncompressed**
3. Place the project folder inside your **Unreal Projects** directory
4. Open the `.uproject` file with **Unreal Engine 5.5**

### Option 3: Import Only the Widget System Into Your Own Project
1. First, open UE-ModUI as a project in Unreal Engine 5.5 (make sure the **Common UI** plugin is enabled in your own project as well).
2. In the Content Browser, migrate/move these two folders into your own project's `Content` folder:
   * `mod_System`
   * `Movies`

## 📂 How to Use the Project

Inside the `mod_System` folder, you will find several subfolders Here are the key ones to know:

* **`widgets/`** — Contains the main demonstration widgets.
  * **`WB_MainMenu`**: The complete demo menu showcasing all integrated features.
* **`Base_Widget/`** — Contains all the reusable building blocks designed to be easily dropped into any menu.
  * **`WB_BaseButton_annimated`**: The core button of the modular system. Edit this single widget once, and **every button using it across your project updates automatically**.
  * The other widgets in this folder work the exact same way—they are modular pieces meant to be combined to build full menus.
* **`commonstyles/`** — Contains the Blueprints controlling the styling (buttons, text, etc.). You can customize them or add new style Blueprints to match your game's art direction.

## Challenges & Bugs I Fixed

* **Widget Animations:** I had never worked with Unreal Engine widget animations before, so figuring out how to animate menus and buttons cleanly was a big learning curve.
* **Shipping / Packaging for Windows:** I ran into issues when packaging the project for release. Re-downloading and reinstalling the Windows SDK for Unreal Engine fixed the shipping error.

## AI Disclosure

* **No AI was used in the code Blueprints or logic of this project** All widgets systems and styles were built manually by me in Unreal Engine 5.5
