# KoronaKiller

A side scrolling 2D game about the Covid-19 pandemic, built in Python and Pygame by a team of three (Dai Ngo Tan, Lily Li and Divya Lidder) inside the 48 hours of Uncommon Hacks 2021. The submission is on [Devpost](https://devpost.com/software/koronakiller).

![Main menu](docs/menu.png)

## How it plays

You move left and right with the arrow keys, jump with the up arrow, and press space to fire a vaccine across the screen. Three viruses fly in from the right at random heights.

| Event | Health | Score |
| --- | --- | --- |
| A virus touches you | -1 | -1 |
| Your vaccine hits a virus | | +5 |
| You pick up a face mask | +1, up to 5 | +3 |

A face mask appears each time your score lands on a multiple of 10. The game ends when your health reaches zero, and a score in the top 10 can be saved under a name of up to 10 characters.

![Gameplay](docs/gameplay.png)

## How it works

- **Scrolling.** Two copies of the background move left one pixel a frame at 60 frames per second, and each jumps back to the right once it leaves the screen, so the scene never ends.
- **Spawning.** A virus that touches you, is hit by a vaccine or leaves the screen comes back just past the right edge at a random height.
- **Collisions.** Every sprite carries a pixel mask, so a hit counts only when the drawn shapes overlap, not when their bounding boxes do.
- **High scores.** The top 10 are kept in `.highscores.pickle`, which is read when the game ends and when the high score page opens.

The code is in `KoronaKiller/`: `main.py` holds the screens and the game loop, `sprites.py` the player, vaccine, viruses and face mask, and `settings.py` the screen size, frame rate and colours.

## Run it

```
pip install -r requirements.txt
cd KoronaKiller
python main.py
```

Run it from inside `KoronaKiller/`, since the high score file is opened from the current folder.
