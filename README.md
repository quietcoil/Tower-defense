# Reboot Defenders

A tower defense game for the browser, written in **vanilla JavaScript**: no frameworks, no canvas.
The board is a 20×20 HTML table built with the DOM, and everything moves by changing CSS classes.

## How to play

- Enemies spawn every 2.5 s and march along the path, one cell at a time.
- Pick one of the **3 turret types** and click any free cell to place it. Each turret costs **10 coins**.
- Turrets attack the enemies within their range. Each kill gives **+10 coins** and **+1 score**.
- You start with 50 coins. Keep an eye on the timer and your score.

## Run it

No build step. Open `index.html` in a browser, or serve the folder:

```sh
npx serve .     # or: python3 -m http.server
```

## Code

| File | What it does |
|---|---|
| `table.js` | builds the 20×20 board |
| `map.js` | the path, start and end cells |
| `uiGame.js` | money, timer and score panel |
| `enemy.js` | spawning, movement along the path, damage and rewards |
| `turrets.js` | turret types, placement, range and attacks |
| `main.js` | game state, music and timer |

Team project made with [@Nemechix](https://github.com/Nemechix).
