# RC dirt racer

A simple top-down RC car racing game. The whole track stays fixed on one screen while you race three computer cars around it.

**[Play it in your browser](https://strawsondesign.github.io/rcracing/)**

## Controls

| Key | Action |
|---|---|
| Up / W | Gas |
| Down / S | Brake and reverse |
| Left, Right / A, D | Steer |
| R | Put your car back on the track |
| Esc / P | Pause and open the menu |

Touchscreens get on-screen buttons. In the menu, up and down move between items, left and right change settings, and Enter starts or resumes the race.

## Tracks

- **Meadow:** an open course. Stay off the grass, it slows you down.
- **Club plot:** tight lanes divided by solid PVC pipes.
- **Jump park:** long straights packed with tabletops, rollers and a gap double.

## Tips

- On the pipe tracks, hitting or clipping a pipe at speed flips your car, and you have to wait for a turn marshal to run over and right it.
- There is almost no control in the air, so line up before you take off.
- Hold the throttle through a jump and land straight on the downslope for a speed boost.

## Running and changing it

Everything is in `index.html`, with no build step and no image files. Download it and open it in a browser. Speed, grip, gravity, crash limits and track layouts are all near the top of the script.
