# Kisan's Light Arena — Android APK (GitHub Auto-Build)

Unity ki zaroorat nahi hai — GitHub Actions is repo se khud **Android `.apk`** build karke **Releases** mein publish kar dega jahan se tu aur tere dost seedha download kar sakte ho.

## APK Kaise Banaye (3 Steps)

1. **GitHub pe nayi Public repository bnao** (naam: `KisanLightArena`, README unchecked rakho).
2. **Is zip ko extract karo** aur saari files (`.github` folder samet!) apni repo mein upload/push karo:
   - **Git se (fastest):**
     ```bash
     git init
     git add .
     git commit -m "Initial Kisan Light Arena"
     git branch -M main
     git remote add origin https://github.com/<TERA_USERNAME>/KisanLightArena.git
     git push -u origin main
     ```
   - **Ya GitHub Web UI se:** Repo mein **Add file → Upload files** pe click karo aur saare files + `.github` folder drag-and-drop karke **Commit changes** karo.
3. **APK Download karo (~3–4 min baad):**
   - Repo ke **Actions** tab mein green tick aane ka wait karo.
   - Fir repo ke **Releases** section mein jao → **`KisanLightArena.apk`** dikhega.
   - Wahi link apne dosto ko WhatsApp pe bhej do — koi GitHub login ki zaroorat nahi!

## Game Features
- **3D Arena + Live AR Camera Mode** (rear camera background toggle)
- **Solo Bot Arena** (up to 5 AI bots) & **Friends Multiplayer** (up to 6 players via Room Code)
- **4 Weapons + BGMI-style XP Unlock (`100 × level²`):** Pistol (Lv 1), AK47 (Lv 3), Shotgun (Lv 5), Sniper (Lv 10) + optional *Unlock All* mode
- **2.5x Headshot Multiplier**, **Health Packs** (+25 HP, 45s respawn), **Inhalers** (2 max, +25 HP, 3s cooldown), 3-min round timer & radar minimap.
