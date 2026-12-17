# Mini Hunter Assassin

A top-down stealth game prototype in Python and pygame. Guards patrol the map,
each with a 90° vision cone that walls block. If a guard sees you, it chases
you; break line of sight and it goes back to patrolling.

The point of the project is the guard AI: field-of-view checks, line-of-sight
against walls and a patrol/pursuit state machine, in under 200 lines.

## Run it

Requires Python 3.8+.

```bash
pip install pygame
python main.py
```

**Controls:** arrow keys to move. Close the window to quit.

## How the guards work

| Behaviour | How it's done |
|---|---|
| Patrol | Each guard walks to a random point, then picks a new one |
| Vision cone | You're seen if you're within 150 px **and** within 45° either side of where the guard is looking |
| Walls block sight | `Rect.clipline` tests the line from guard to player against every wall |
| Pursuit | Once you're seen, the guard chases at higher speed for 10 seconds (300 frames), then gives up |
| Cone drawing | 20 rays per guard, each cut short where it hits a wall |

All the tuning values (`PLAYER_SPEED`, `ENEMY_SPEED`, `PURSUIT_SPEED`,
`DETECTION_RANGE`, `FOV`) are constants at the top of `main.py`.

## Ideas for next steps

- A win condition: sneak up behind a guard to take them down
- A lose condition when a guard catches you
- Levels loaded from a file instead of hard-coded walls

Pull requests are welcome.

## License

[MIT](LICENSE)
