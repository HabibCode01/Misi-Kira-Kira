# 🧮 Misi Kira-Kira: Pengembaraan Matematik ⏱️

![Unity](https://img.shields.io/badge/Unity-100000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Mirror](https://img.shields.io/badge/Mirror_Networking-412991?style=for-the-badge&logo=databricks&logoColor=white)
![EduGame](https://img.shields.io/badge/Educational_Game-blue?style=for-the-badge)

**Misi Kira-Kira** is a 2D interactive educational mobile game (Edu-Game) designed specifically to help Standard 5 (Darjah 5) students master Mathematics. Built based on the official school syllabus (Bab 3: Wang & Bab 4: Masa dan Waktu), the game combines exciting RPG battles, high-speed car racing, and real-time multiplayer mechanics to make learning math fun, competitive, and highly engaging!

---

## ✨ Key Features

* 📚 **Interactive Learning Notes:** Quick, visual revisions for basic operations (Add, Subtract, Multiply, Divide) in Money and Time conversions before jumping into the action.
* ⚔️ **Money (Wang) - RPG Battle Mode:** Answer objective math questions correctly to trigger dynamic 2D Melee dashes or Ranged attacks. Wrong answers will result in the enemy countering!
* 🏎️ **Time (Masa & Waktu) - Racing Mode:** Control a car and race to the finish line by solving Time calculations. The faster and more accurate you answer, the further your car accelerates forward.
* 👥 **Real-Time Multiplayer (1v1):** Challenge a friend via Local Area Network (LAN/Wi-Fi Hotspot) using Mirror Networking. Both players answer questions simultaneously, where correct answers instantly deduct the opponent's health in real-time.
* 👤 **Dynamic Character Selection:** Choose your favorite hero or vehicle before entering the battle or race, with persistent data state saved seamlessly using `PlayerPrefs`.
* ✅ **Tested & Validated:** Successfully playtested with real Standard 5 pupils during the SULAM (Sinergi Universiti dan Komuniti) program at SK Seri Telok to ensure usability, fun, and educational impact.

---

## 🛠️ Tech Stack

### Game Engine & Networking
* **Engine:** Unity 2D (Target Platform: Android)
* **Language:** C#
* **Networking:** Mirror Multiplayer Framework (for real-time LAN synchronization over Wi-Fi/Hotspot)
* **Data Management:** Unity ScriptableObjects (for flexible Quiz and Question data integration)

### UI & Visuals
* **Interface:** Unity Canvas, Mobile-friendly Safe Areas & TextMeshPro
* **Animations:** Unity Animator (Dynamic State Machines for Dash, Attack, Hit, Die, Win)
* **Movement Logic:** Coroutines & `Vector2.Lerp` (for smooth UI and character translations)

---

## 📸 Screenshots

| Main Menu & Notes | Character Selection | RPG Battle (Wang) | Racing Mode (Masa) |
| :---: | :---: | :---: | :---: |
| <img src="screenshots/main_menu.png" width="200"/> | <img src="screenshots/character_select.png" width="200"/> | <img src="screenshots/rpg_battle.png" width="200"/> | <img src="screenshots/racing_mode.png" width="200"/> |

---

## 📥 Try the Prototype (Playable Android Build)

> **⚠️ Academic Project Disclaimer:** 
> *Misi Kira-Kira is an educational game development project created for academic purposes (Projek Sarjana Muda & SULAM) at the Faculty of Computer Science and Information Technology (FSKTM), UTHM. This is a prototype build and **not an official commercial release on the Google Play Store**.*

If you would like to test the game mechanics or the multiplayer features on your Android device, you can download the prototype build:

**Step 1: Download the Game (.apk)**
* Go to the [releases page](../../releases/) of this repository on your Android phone.
* Download the `MisiKiraKira-Prototype-v1.0.apk` file to your device.

**Step 2: Install the Application**
* Open your phone's File Manager and tap on the downloaded `.apk` file.
* If prompted, go to Settings and enable **"Install unknown apps"** or **"Allow from this source"** for your file manager/browser.
* Proceed with the installation and launch the game.

**Step 3: Explore the Mechanics & Multiplayer**
* **Single Player:** Play the RPG or Racing modes directly from the main menu.
* **Multiplayer:** Connect two Android devices to the **same Wi-Fi network** (or connect one phone to another phone's Mobile Hotspot). Tap "Host" on the first device and "Join" on the second device to start a 1v1 math battle!
