# 🎲 Guess the Number 1.0

An arcade "Guess the Number" game built with Python (Tkinter) featuring an upgrade system, theme shop, online PvP mode, and a multilingual interface (RU / EN).

## ✨ Features
- **8 Game Modes:** Easy, Normal, Hard, Blitz 15s, Hardcore, Bot Duel, Survival, and Minesweeper (with a hidden mine on the field).
- **1v1 Online Duel:** Multiplayer via MQTT with instant invite link generation (`guessthenumber://room/...`).
- **Progression & Economy:** Levels, ranks, permanent upgrades (Luck, Greed, Intuition), Wheel of Fortune, and a "Daily Safe" mini-game.
- **Customization:** 9 built-in themes (including VIP Space and Cyberpunk) plus a custom theme color editor.
- **Visualization & Localization:** Interactive possible-range bar and instant switching between **English** and **Russian** in Settings.

## 🚀 How to Run
1. Download the pre-built Windows release from the **[Releases](../../releases)** tab and run `GuessTheNumber_v10.exe`.
2. Or run directly from source:
   ```bash
   pip install paho-mqtt
   python GuessTheNumber_v10.py
   ```
