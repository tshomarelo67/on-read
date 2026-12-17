# on-read

Because apparently, texting was a game all along.

A set of three arcade games (Piano, Dodge, Blast) where the tiles are messages from your own chats. Load a chat export from WhatsApp, Telegram, Instagram, Messenger, Snapchat or Discord. Chats are read on your device only and are never uploaded.

Play: https://tshomarelo67.github.io/on-read/

## Layout

- `index.html`, `jszip.min.js`, `fonts/`: the game, served by GitHub Pages. The phone app loads this live copy when online.
- `version.txt`: bumped on every change; the app checks it to know the live site is reachable.
- `app/`: the Capacitor project for the Android and iPhone apps. `app/www/game.html` is the offline copy built into the app.

Build the Android app: `cd app && npm install && npx cap sync android && cd android && ./gradlew assembleDebug`.
