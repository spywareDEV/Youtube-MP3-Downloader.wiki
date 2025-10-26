# 🎧 Welcome to the YouTube MP3 Downloader Wiki!

Bienvenue sur le Wiki officiel du projet **YouTube MP3 Downloader**, créé par [SpyWare](https://github.com/spywareOPSEC) 🕶️

Ce Wiki contient toute la documentation du projet :
- 🚀 Présentation & fonctionnalités
- ⚙️ Guide de compilation
- 🧩 Utilisation
- 🧭 Feuille de route (roadmap)
- 💬 Contribution & support

---

## 🧠 À propos du projet

**YouTube MP3 Downloader** est un petit utilitaire en **C++17** permettant de télécharger et convertir l’audio des vidéos YouTube au format **MP3**, via une interface console rapide et simple.

🧑‍💻 Développé par : **SpyWare**  
📜 Licence : [GNU GPLv3](https://www.gnu.org/licenses/gpl-3.0.fr.html)

---

## 📦 Téléchargement

➡️ **[Dernière release ici](https://github.com/spywareOPSEC/Youtube-MP3-Downloader/releases/latest)**  
Télécharge simplement le fichier `.exe`, pas les archives source.

---

## ⚙️ Compilation

### Prérequis
- g++ (avec support du C++17)
- ffmpeg installé et disponible dans le PATH

### Commande
```bash
g++ -std=c++17 -O2 -o youtube_downloader.exe src\main.cpp
