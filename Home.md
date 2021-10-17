Welcome to the wiki!

## Quick Start
Get pressed buttons.
```python
from gamepad import gamepad

if __name__ == '__main__':
    while True:
        gamepad.tick()
        print(gamepad.buttons)
```