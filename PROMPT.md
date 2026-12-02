# TinyGames

Maintain a single collection of independent games imported from the `projects` repository. `PygameAIBirds` is an automated NEAT training demo, `SpaceInvadors` and `pong` are two-player Pygame games, `deathortruth` is an interactive Python story, and `quizgame` is a Go CLI exercise. The root README describes entry points, controls, dependencies, provenance, and known issues.

Run games from their own directories so relative asset paths resolve. Preserve original licenses, notices and bundled source assets. Keep unrelated games independent when fixing a bug. For graphics smoke checks, run with SDL dummy audio and video drivers and confirm the game draws frames. For the terminal games, verify with controlled input and a short timeout.
