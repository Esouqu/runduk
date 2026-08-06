# Runduk

A browser-based collection game where you control Juggernaut to collect runes on a 5x5 grid.

## 🎮 Gameplay

Control the Juggernaut character to collect runes scattered across the grid. The goal is to collect as many runes as possible in the shortest time.

### Controls

- **Arrow Keys** (↑ ↓ ← →) - Move the Juggernaut character
- **Start Button** - Begin the game with a countdown
- **Stop Button** - End the current session and reload

### Features

- **Score Tracking**: Collect runes to increase your score
- **Best Score**: Your highest score is saved in localStorage
- **Timer**: Track how long it takes to complete your run
- **Sound Effects**: 
  - Footstep sounds when moving
  - Pickup sounds when collecting runes
  - Background music

## 📁 Project Structure

```
runduk/
├── index.html          # Main HTML file
├── style.css           # Styles and animations
├── script.js           # Game logic
├── images/             # Game assets
│   ├── hero_sprites/   # Character sprites
│   ├── items/          # Item images
│   └── ...             # Other game graphics
├── sounds/             # Audio files
│   ├── footstep_*.mpeg # Footstep sound effects
│   ├── pickup.mpeg     # Rune pickup sound
│   └── runduk.mpeg     # Background music
└── README.md           # This file
```

## 🚀 How to Play

1. Open `index.html` in a web browser
2. Click the **Start** button to begin
3. Use arrow keys to move the Juggernaut
4. Collect runes by moving over them
5. Try to beat your best score!

## 🛠️ Technologies Used

- HTML5
- CSS3 (with animations)
- Vanilla JavaScript
- Web Audio API

## 📝 Notes

- The game uses a 5x5 grid system
- Best scores are persisted using localStorage
- Sound volume is adjustable in the code
- The game features Russian language UI elements

## 📄 License

This project is open source.
