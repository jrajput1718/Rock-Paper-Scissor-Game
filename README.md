# Rock-Paper-Scissor-Game


[![Python Version](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Game Type](https://img.shields.io/badge/game-CLI-orange.svg)]()

A colorful, interactive **Rock Paper Scissors** game built with Python featuring ASCII art and terminal colors for an engaging command-line experience!

##  Demo

```
Rock....
Paper....
Scissors....
What would you like the final score to be? 3

which one? Rock, Paper or Scissors? rock
ROCK
 __   __               _       _ 
 \ \ / /__  _   _  __| | ___ | |
  \ V / _ \| | | |/ _` |/ _ \| |
   | | (_) | |_| | (_| | (_) |_|
   |_|\___/ \__,_|\__,_|\___/(_)

Because you choosed rock and computer choosed SCISSORS
Score: You 1 - Computer 0
```

##  Installation

### Prerequisites

- Python 3.6 or higher
- pip (Python package installer)

### Install Dependencies

```bash
pip install pyfiglet termcolor2
```

Or install from `requirements.txt`:

```bash
pip install -r requirements.txt
```

##  Requirements

Create a `requirements.txt` file with:

```
pyfiglet>=0.8.post1
termcolor2>=0.1.0
```

## How to Play

1. **Clone the repository**
   ```bash
   git clone https://github.com/MohammadMehdiErfani/rock-paper-scissors.git
   cd rock-paper-scissors
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the game**
   ```bash
   python game.py
   ```

4. **Choose your weapon**
   - Enter `Rock`, `Paper`, or `Scissors`
   - Type `Q` to quit anytime

5. **Win the game!**
   - First to reach the target score wins!

##  Game Rules

-  **Rock** beats Scissors
-  **Paper** beats Rock  
-  **Scissors** beats Paper
- Same choice = Tie (no points awarded)

##  Usage Example

```python
# Start the game
python game.py

# Set winning score
What would you like the final score to be? 5

# Make your choice
which one? Rock, Paper or Scissors? rock

# Game displays result with ASCII art
# Continue until someone reaches 5 points!
```

##  Color Scheme

-  **Blue** - Game title and instructions
-  **Magenta** - Menu options
-  **Green** - Player wins
-  **Red** - Computer wins
-  **Yellow** - Tie game or errors

##  Technologies Used

- **Python 3** - Core programming language
- **pyfiglet** - ASCII art text generation
- **termcolor2** - Colored terminal output
- **random** - Computer opponent logic

##  Code Structure

```
rock-paper-scissors/
│
├── game.py              # Main game file
├── requirements.txt     # Python dependencies
├── README.md           # Project documentation
└── LICENSE             # MIT License
```

##  Known Issues

- None currently! Report bugs in the [Issues](https://github.com/jrajput1718/Rock-Paper-Scissor-Game/issues) section.

## 🔮 Future Enhancements

- [ ] Add multiplayer mode (2 human players)
- [ ] Implement best-of-N rounds
- [ ] Add difficulty levels (Easy/Medium/Hard AI)
- [ ] Save game statistics and history
- [ ] Add sound effects
- [ ] Create GUI version with Tkinter
- [ ] Add "Rock Paper Scissors Lizard Spock" variant
- [ ] Leaderboard system

##  Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

##  Author

**Jyoti Rajput**

- GitHub: https://github.com/jrajput1718/Rock-Paper-Scissor-Game.git

##  Acknowledgments

- Thanks to the Python community
- Inspired by classic Rock Paper Scissors game


##  Show Your Support

Give a  if this project helped you learn Python!

---

**Happy Gaming! 🎮**

Made with love by Jyoti Rajput
