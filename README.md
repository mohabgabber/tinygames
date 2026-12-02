# TinyGames

Five small games and prototypes from Mohab Gabber’s `projects` repository. Each game runs from its own folder and keeps its original source and assets.

| Game | What it does | Entry point |
| --- | --- | --- |
| [Pygame AI Birds](PygameAIBirds/) | Watches a population of birds learn to pass through gaps in moving pipes | `python script.py` |
| [Space Invadors](SpaceInvadors/) | Two players duel with spaceships on the same keyboard | `python main.py` |
| [Pong](pong/) | Two players rally a ball between paddles and score when it crosses a side | `python main.py` |
| [Death or Truth](deathortruth/) | A branching horror story played by typing choices into the terminal | `python deathortruth.py` |
| [Quiz Game](quizgame/) | A timed terminal quiz that reads questions from a CSV | `go run main.go` |

## Setup

For the Python games, create and activate a virtual environment from the repo root. These are the dependency versions used for the Windows smoke checks.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install pygame==2.6.1 neat-python==0.92 playsound==1.2.2
```

Pong and Space Invadors use [Pygame](https://pypi.org/project/pygame/2.6.1/). AI Birds also uses [neat-python](https://pypi.org/project/neat-python/0.92/), and Death or Truth uses [playsound](https://pypi.org/project/playsound/1.2.2/). The Go quiz uses the Go standard library. Run each entry point from the game’s folder so relative paths to images, music, and question files resolve.

## Pygame AI Birds

Run `python script.py` from [PygameAIBirds](PygameAIBirds/). A feed-forward network decides when each bird jumps based on its vertical position and its distances to the edges of the next opening. NEAT rewards survival and passing pipes, penalizes collisions, and evolves the population over successive generations. The window shows the generation and score. You watch the training run without controlling the birds.

## Space Invadors

Run `python main.py` from [SpaceInvadors](SpaceInvadors/). Both ships start with 10 health. A divider keeps each ship on its half of the screen, and shots that connect take one point of health. A round ends when a ship reaches zero health.

| Ship | Move | Fire |
| --- | --- | --- |
| Yellow, left | W, A, S, D | Left Ctrl |
| Red, right | Arrow keys | Right Ctrl |

Press **R** to restart a round. The project includes its original sprites, background, and sound assets.

## Pong

Run `python main.py` from [pong](pong/). Use **W/S** for the left paddle and **Up/Down** for the right paddle. The ball bounces off the paddles and the top and bottom edges. A point triggers a countdown followed by a new serve. The soundtrack file is included and playback is commented out in the current script.

## Death or Truth

Run `python deathortruth.py` from [deathortruth](deathortruth/). The program starts with an age prompt, then offers optional music. Type `no` to play silently. You begin in an empty house and choose whether to explore or leave. Later prompts lead to different short scenes, and some choices end abruptly because the story is unfinished. The original game contains horror and profanity. Its [GPL license](deathortruth/LICENSE) is included.

## Quiz Game

Run from [quizgame](quizgame/). The optional `-f` flag selects a CSV of question and answer pairs without a header, and `-t` sets the overall time limit in seconds.

```powershell
go run main.go -f default.csv -t 30
```

The included file asks three arithmetic questions. The current prototype increments the score for each submitted answer because its comparison uses two copies of the typed value. The CSV answer column is present for future scoring logic.

## Snapshot notes

This collection was copied from `projects` commit `166d51f82269525f00c6c1335f0bd300c9785e65`. The quiz originally lived under `goexercises/quizgame`. Pong and Space Invadors have a known window-close error in their original event handlers. The games retain their individual notices and assets. Asset origins are unspecified where the original folders include no attribution.
