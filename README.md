# GHOST — Web Text Adventure

A spooky, audio-rich text adventure built with **Python and Pygame**, designed to run in a browser through **Pygbag**. Explore a haunted campus, investigate rooms, collect clues and valuable items, encounter supernatural threats, and find your way back home.

## 🎮 Game Overview

You begin at an old ATO frat house. Your journey takes you through locations including the past frat house, Abbos Alley, Walsh-Elliot, the Vice Chancellor's office, Johnson Hall, All Saints Church, and the forest. Each room has its own story, and the choices you make determine how you progress.

Your goal is to explore carefully, gather enough points, and make it back home. Look around for objects and clues, and pay attention to the help text before heading into the later areas.

## ✨ Features

- **Room-to-room exploration:** Travel through a connected map of campus-inspired locations.
- **Narrative-driven gameplay:** Read room descriptions, dialogue, and story events loaded from separate text files.
- **Interactive choices:** Use a keyboard menu to explore, move, collect items, talk to characters, and respond to encounters.
- **Score and inventory:** Collect story items and keep track of your progress.
- **Atmospheric audio:** Background music and sound effects are associated with locations and encounters.
- **Browser-ready build:** The game is packaged for web play with Pygbag and deployed using GitHub Pages.

## 🕹️ Controls

| Key | Action |
| --- | --- |
| **Enter** | Begin from the title screen / select a menu option |
| **↑ / ↓** | Move through the available choices |
| **Esc** | Quit the game |

The current build uses a menu-based interface. Available choices change depending on your location, inventory, and game state.

## 🚀 Run Locally

### Requirements

- Python 3.12 (the GitHub Pages workflow uses Python 3.12)
- Pygame
- Pygbag

### Setup

Clone the repository and move into its root directory:

```bash
git clone https://github.com/Sidid-C/-dungeon-game-.git
cd -dungeon-game-
```

Install the dependencies:

```bash
python -m pip install pygame pygbag
```

Run the game locally:

```bash
python main.py
```

To test the browser version with Pygbag:

```bash
python -m pygbag .
```

## 🌐 Web Deployment

This repository includes a GitHub Actions workflow at `.github/workflows/pages.yml`.

- A push to the `main` branch triggers the build and deployment workflow.
- The workflow installs Pygbag, builds the web package, and deploys the `build/web` output to GitHub Pages.
- You can also start the workflow manually from the **Actions** tab using **Build and publish dungeon game**.

Once GitHub Pages is enabled and the workflow succeeds, open the Pages URL shown in the workflow deployment or in **Settings → Pages**.

## 📁 Project Structure

```text
.
├── .github/
│   └── workflows/
│       └── pages.yml          # GitHub Pages build and deployment
├── Sound_Ghost/               # Game backgrounds, title image, music, and audio
├── text.ghost/                # Room descriptions, dialogue, clues, and story text
├── main.py                    # Pygame game engine and gameplay logic
├── web_text_adventure.ipynb   # Earlier notebook version / activity record
├── ACTIVITY.md                # Project activity instructions
└── README.md                  # Project overview and setup
```

## 🧰 Built With

- [Python](https://www.python.org/)
- [Pygame](https://www.pygame.org/)
- [Pygbag](https://pygame-web.github.io/)
- [GitHub Pages](https://pages.github.com/)
- [GitHub Actions](https://github.com/features/actions)

## 📚 README Inspiration

The documentation structure—overview, features, controls, setup, and project files—was informed by examples from other GitHub game projects:

- [olincollege/DungeonCrawler](https://github.com/olincollege/DungeonCrawler) — Python/Pygame dungeon-game overview and setup sections.
- [gracemcken/the-cave](https://github.com/gracemcken/the-cave) — text-adventure project documentation structure.

These links are documentation references; this project's game code and story are maintained in this repository.

---

Have fun exploring **GHOST**!
