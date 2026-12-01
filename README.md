# Hidden Gems Finder

My app helps a gamer looking for something new decide which lesser-known games are worth buying by finding highly rated games that relatively few people own, and checking whether they're on sale right now.

> A course project for **MIST 4600: Computer Programming in Business** at the University of Georgia's Terry College of Business (Fall 2026).

## Problem
The user is a gamer looking for their next purchase who is tired of the same blockbusters every storefront pushes to the front. The hard part is finding games that are genuinely well liked but still under the radar, since popularity and quality often get tangled together, and then judging whether the price is a good deal. Storefront charts rank by sales and visibility, so the highly rated games that relatively few people own tend to stay buried.

## What it does
My app answers three questions:
1. **Finding the gems:** Which games have a high positive-review percentage but a low owner count?
2. **Genres:** Which genres hide the most gems, and which are made up mostly of blockbusters?
3. **Price:** Are the gems cheaper or more expensive, on average, than the most-owned games?

It then checks, through the CheapShark API, which of the top gems are on sale right now.

## Data
The [Steam Games Dataset](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) on Kaggle, collected in March 2025. The dataset is shared under the MIT License by its creator, artermiloff. This repo uses `steam_games.csv`, a smaller file made for the course: the 1,000 games with the most reviews.

## Built with
- Python and pandas, in Google Colab
- The CheapShark API, a free public API used to check whether a gem is currently on sale

## How to run it
1. Open the notebook in Google Colab.
2. Put `steam_games.csv` anywhere in your Google Drive. A copy is included in this repo.
3. Runtime -> Run all. The first cell mounts your Drive, finds `steam_games.csv` automatically, and loads it. Approve the Drive permission prompt when it appears.

No API key is needed. CheapShark is free and public, so you only need an internet connection.

## Example output
With a gem defined as 90%+ positive reviews and 1,000,000 or fewer owners, the app finds 261 gems. A sample:

Top gems (highest rated first): HoloCure - Save the Fans! (99%, free), Cats Hidden in Paris (98%, free), OneShot (98%, $9.99), Baba Is You (98%, $14.99).

Gems by genre (top): Indie 166, Adventure 127, Action 122, Simulation 82, RPG 64.

Average price: gems $16.59 vs most-owned $17.00.

## AI Use Disclosure
I used AI tools: Yes
Tools: Claude, Google Gemini
What I asked: Based off my question and sub-questions, draft the notebooks basic code.
What I added, changed, or fixed in the AI's output: The app idea, the user, the decision, and all three sub-questions are my own, from my proposal. I decided to use CheapShark as the outside tool and set the gem thresholds (90% or higher positive reviews and 1,000,000 or fewer owners). I ran the notebook, reviewed the output to make sure it made sense, and fixed a bug myself: find_gems left the appid column out of its result, so the CheapShark lookup crashed with a KeyError when it tried to find each game by its Steam app ID. I added "appid" to the columns find_gems returns, and added a check so the program does not crash when CheapShark has no deal for a game.
What I designed and wrote entirely myself: The Hidden Gems Finder idea. I wanted to create something that was more original and maybe not as thought about.
I understand every line of code I am submitting: Yes

## Author
Nick Nichols · MIST 4600, Fall 2026
