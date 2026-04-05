# ProPad 🎮

A Switch Pro Controller-style mobile web app for two-player gaming — no ads, no subscriptions.

## Setup (2 minutes)

1. **Fork / upload** `controller.html` to your GitHub repo
2. Enable **GitHub Pages** (Settings → Pages → Source: main branch)
3. Your controller is live at `https://yourusername.github.io/yourrepo/controller.html`

## How to Use

1. **Player 1** opens the URL, taps **P1**, types a room name (or leave blank to auto-generate), taps **HOST**
2. **Player 2** opens the **same URL**, taps **P2**, types the same room code, taps **JOIN**
3. Both phones connect — start playing!

## Controls

| Control | Description |
|---|---|
| Left/Right Stick | Analog joystick (drag) |
| D-Pad | Digital directional pad |
| A / B / X / Y | Face buttons |
| LB / RB | Bumpers |
| LT / RT | Triggers (with fill animation) |
| − / + | Select / Start |
| ⌂ | Home |
| L3 / R3 | Stick click |

## How it Works

Uses **PeerJS** (free WebRTC peer-to-peer library) so button presses are sent directly phone-to-phone with minimal latency. No server required after pairing — it's purely P2P.

## Game Integration

Button events are dispatched to `window` as a custom `propad` event:

```js
window.addEventListener('propad', (e) => {
  const { type, btn, state, axis, x, y, player } = e.detail;
  // type: 'btn' | 'stick'
  // btn: 'A','B','X','Y','LB','RB','LT','RT','UP','DOWN','LEFT','RIGHT','MINUS','PLUS','HOME','L3','R3'
  // state: 1 (down) | 0 (up)
  // axis: 'left' | 'right'  (for sticks)
  // x, y: -1.0 to 1.0       (for sticks)
  // player: 1 | 2
});
```

## Notes

- Works best saved to Home Screen on iOS (Add to Home Screen → full screen mode)
- Latency display in top-right corner
- Both players must be on the internet (uses PeerJS STUN/TURN servers)
- No data is stored anywhere — purely client-side
