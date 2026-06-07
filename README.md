# 🐍 Snakle - Multiplayer Snake Game

A cartoony multiplayer snake game with Solo, Free-For-All PvP, and Co-op modes.

## Features

- 🎮 **Solo Mode** - 50 levels with progressive difficulty
- ⚔️ **Free For All** - Up to 50 players battle royale
- 🤝 **Co-op** - Team up with up to 50 players
- ⚡ **Upgrades** - 6 unlockable power-ups with progressive unlocks
- 💰 **Coins System** - Earn coins to buy skins, accessories, trails
- 🛍️ **Shop** - 13+ cosmetic items
- 🏗️ **Level Builder** - Create custom levels
- 🌍 **Community Levels** - Play & rate user-made levels
- 👾 **Boss Battles** - Every 10 levels
- 📊 **Leaderboard** - Live rankings across all rooms
- 📱 **Mobile Friendly** - D-pad controls on touch devices
- 🔒 **Offline Play** - Works without internet (LAN only)

## Installation

### Prerequisites
- Node.js 18+ https://nodejs.org/
- Windows 10+, Mac, or Linux

### Quick Setup

1. **Extract the ZIP file**
   ```bash
   unzip snakle.zip
   cd snakle
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Build for your OS**
   - **Windows:** `npm run build-win`
   - **Mac:** `npm run build-mac`
   - **Linux:** `npm run build-linux`

4. **Install the app**
   - Find the installer in the `dist/` folder
   - Windows: `Snakle Setup 3.0.0.exe`
   - Mac: `Snakle-3.0.0.dmg`
   - Linux: `snakle-3.0.0.AppImage`

## Play with Friends

### You (Host)
1. Launch Snakle
2. Click "FFA" or "Coop"
3. Choose "Public" or "Private"
4. Your local IP will be displayed
5. Share: `http://YOUR_IP:3000`

### Friends (Same WiFi)
1. Open browser
2. Go to: `http://YOUR_IP:3000`
3. Enter name
4. Click "Join Room"
5. Enter room code
6. Play!

## Game Modes

| Mode | Description |
|------|-------------|
| 🎮 Solo | Single-player with 50 levels, upgrades, and leaderboard |
| ⚔️ FFA | Free For All - Last snake standing wins |
| 🤝 Co-op | Team mode - Reach score target together |

## Controls

- **Arrow Keys / WASD** - Move
- **Shift** - Activate speed boost (if unlocked)
- **D-Pad** - Mobile/touch controls
- **Swipe** - Touch gesture controls

## Progression

### XP & Levels
- Gain XP from eating fruit
- Level up to unlock upgrades
- Higher player level = more solo levels unlocked

### Upgrades (Unlock at Player Level)
- ⚡ **Turbo Slither** (Lv. 3) - Speed burst
- 💎 **XP Surge** (Lv. 2) - +10-40% XP bonus
- 👻 **Phase Shift** (Lv. 6) - Ghost through tail
- 🧲 **Fruit Magnet** (Lv. 8) - Pull fruits toward you
- 🛡️ **Snake Shield** (Lv. 5) - Survive 1 hit
- 💥 **Boss Buster** (Lv. 10) - Extra boss damage

### Coins
- Earn from:
  - Boss defeats: 20+ coins
  - Level completion: 10+ coins
  - First-time accomplishments
- Spend on shop items

### Shop Items

**Skins**
- Neon Snake (100 coins)
- Golden Serpent (250 coins)
- Rainbow Snake (300 coins)
- Ice Snake (150 coins)
- Fire Snake (150 coins)

**Accessories**
- Crown (50 coins)
- Halo (75 coins)
- Unicorn Horn (100 coins)
- Cool Shades (60 coins)

**Trails**
- Fire Trail (80 coins)
- Sparkle Trail (120 coins)
- Smoke Trail (70 coins)
- Star Trail (150 coins)

## Level Builder

1. Click "Level Builder" in menu
2. Design your 10x10 grid
3. Name it and set difficulty (1-5)
4. Submit for verification
5. If approved, it appears in Community Levels

## Troubleshooting

### npm: command not found
- Node.js not installed
- Restart your PC after installing Node.js

### Port 3000 already in use
- Close Discord, VLC, or other apps using port 3000
- Or restart your PC

### Can't connect to server
- Make sure you're on the same WiFi
- Check Windows Firewall: Allow Snakle through
- Restart the app

### Installer won't run
- Disable antivirus temporarily
- Or add Snakle to antivirus whitelist

## System Requirements

- **OS:** Windows 10+, Mac 10.13+, Linux (Ubuntu 18.04+)
- **RAM:** 512MB minimum
- **Disk:** 100MB
- **Internet:** Not required (LAN only)

## Development

For development mode:
```bash
npm run electron-dev
```

This runs the server and opens the app with dev tools.

## License

MIT

## Credits

Made with ❤️ for snake lovers

---

**Enjoy playing! 🐍**
