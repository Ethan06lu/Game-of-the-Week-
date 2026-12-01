# Your App's Name
Game-of-the-Week

My app helps Steam Workers decide which game to put on their front page by having critics and players review the games.
> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
Who your user is, what decision they have to make, and why it's hard without your app. (2-3 sentences)
My user is the company and they have to decide which games to promote. This is hard without my app because then they won't be able to keep up with day to day updates/popular on demand games. This makes it easier to promote games and keep up to date.
## What it does
My app answers three questions:
1. **Sub-question 1:** Which games do players rank the highest?
2. **Sub-question 2:** What do critics say about them?
3. **Sub-question 3:** Which of them have the most players?

## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- Matplotlib for outside tool, Google Colab for running and reading the notebook
- Github for storing and running the project
- Pandas for filtering, storing, and analyzing data

## How to run it
1. Open `Game_Of_The_Week!.ipynb` in Google Colab from this GitHub repository.
2. Run the data-loading cell to read `steam_games.csv` directly from GitHub (`raw.githubusercontent.com/Ethan06lu/Game-of-the-Week-/main/steam_games.csv`).
3. Run the analysis functions and visualization cells to inspect player ratings, critic feedback, and peak concurrent players.


## Example output
TOP PLAYER-RATED GAMES (pct_pos_total)
Rank | Game                        | Pos % | Total Reviews | Metacritic
-----+-----------------------------+-------+---------------+-----------
1    | HoloCure - Save the Fans!   | 99%   | 37,057        | N/A
2    | Stardew Valley              | 98%   | 733,626       | 89
3    | People Playground           | 98%   | 258,453       | N/A
4    | Hades                       | 98%   | 255,511       | 93
5    | Vampire Survivors           | 98%   | 234,756       | 86

HIGHEST PEAK CONCURRENT PLAYERS (peak_ccu)
Rank | Game                        | Peak CCU  | Pos %
-----+-----------------------------+-----------+------
1    | Counter-Strike 2            | 1,212,356 | 86%
2    | Monster Hunter Wilds        | 703,236   | 62%
3    | PUBG: BATTLEGROUNDS         | 616,738   | 59%
4    | Dota 2                      | 555,977   | 81%
5    | Split Fiction               | 201,694   | 98%

CRITIC HIGHLIGHTS (TOP PLAYER-RATED GAMES)
Game           | Pos % | Metacritic | Sample Critic Feedback
---------------+-------+------------+--------------------------------------------------
Stardew Valley | 98%   | 89         | Giant Bomb (5/5), Destructoid (95), CGMagazine (95)
Hades          | 98%   | 93         | IGN (9/10), TheSixthAxis (10/10), Destructoid (9/10)
Balatro        | 98%   | 90         | PC Gamer (91), Xbox Era (10), ScreenRant (5 Stars)

## AI Use Disclosure
I used AI tools while completing this project: Yes. Tools used: Gemini and Claude. What I asked AI for: help debugging GitHub/CSV loading errors, drafting the SteamPromptDat class and matplotlib bar graphs, and formatting the README.md.

What I added, changed, or fixed: I edited and ran the code in Google Colab, connected the dataset from GitHub, checked the outputs, and updated the project description and tables.

What I designed and wrote myself: I came up with the Game Of The Week! idea and sub-questions, wrote some of the Python code and analysis functions myself, and handled the initial setup before Step 2.

I understand every line of code I am submitting: Yes


## Author
Ethan Lu
