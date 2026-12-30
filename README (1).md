# Kerala Bus Simulator 3D: multiplayer server

Room codes, optional passwords, public matchmaking and message relay for two players (driver and conductor).

## Run on your computer
Needs Node.js 18 or newer.

    npm install
    npm start

Open `http://localhost:3000/health`. It should show `{"ok":true,...}`.

## Put it online (example: Render)
1. Upload these files to the top level of a GitHub repository: `package.json`, `server.js`, `README.md`, `.gitignore`.
2. On Render choose New > Web Service and pick the repository.
3. Build command: `npm install`. Start command: `npm start`.
4. Add these environment variables:
   - `ALLOWED_ORIGINS`: your game website, for example `https://my-kerala-bus.netlify.app` (no slash at the end). Add `,null` to also allow the downloaded `index.html` file.
   - `TRUST_PROXY`: `1`
5. Deploy, then open `https://<your-server>/health`.

## Connect the game
In the website's `config.js`, set:

    window.KBS_SERVER = 'https://<your-server>';

Then upload the website again. Use `https` for both.

## Settings
| Variable | Default | Meaning |
|---|---|---|
| PORT | 3000 | set by most hosts |
| ALLOWED_ORIGINS | * | websites allowed to connect |
| TRUST_PROXY | 0 | 1 behind a hosting proxy |
| RECONNECT_MS | 90000 | how long a dropped player's seat is held |
| ABANDONED_MS | 300000 | empty rooms close after this |
| IDLE_MS | 1800000 | silent rooms close after this |
| MAX_ROOMS | 500 | room limit |

## Good to know
- Rooms are kept in memory: a restart closes them. Run one instance only.
- Free hosting plans may sleep when idle, so the first connection can be slow.
- The driver's browser runs the bus physics. The server checks and relays messages; it does not simulate the bus.
