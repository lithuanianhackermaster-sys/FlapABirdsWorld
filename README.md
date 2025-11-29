# FlapyBirdsWorld

A simple, lightweight clone of the famous Flappy Bird game, built using HTML5 Canvas and JavaScript.

## Features

-   **No External Assets:** All graphics are drawn using the HTML5 Canvas API, so there are no images to load.
-   **Responsive UI:** Clean start and game over screens.
-   **High Score:** Saves your best score locally in the browser.
-   **Controls:** Play with mouse click or Spacebar.

## How to Play

1.  Open `index.html` in your web browser.
2.  Press **Space** or **Click** to start the game.
3.  Keep the bird in the air and avoid the pipes!
4.  Try to beat your high score.

## Mobile

FlapyBirdsWorld is mobile-friendly — simply open the page in your phone browser (e.g., via `http://<your-pc-ip>:8000` if you're serving from your desktop) and tap the screen to start and tap to flap. The game automatically scales to a mobile-friendly size and includes touch controls and touch-friendly buttons.

To test on your phone from the same local network:

1. Start the server on your PC:

```powershell
python -m http.server 8000
```

2. Find your PC IP address (Windows):

```powershell
ipconfig
```

3. In your phone browser, open:

```
http://<your-pc-ip>:8000
```

Example: `http://192.168.1.100:8000`

## Custom Icon

If you want to show a custom site icon and app icon, place an `icon.png` file at the project root (replace the existing placeholder). `index.html` looks for `icon.png` and will use it as the page favicon and the in-game small icon. If no `icon.png` is present the game will generate a friendly bird icon automatically.

## Installation

Simply clone the repository and open the `index.html` file.

```bash
git clone https://github.com/yourusername/flappy-bird-clone.git
cd flappy-bird-clone
# Open index.html
```

## License

MIT
