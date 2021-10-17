Welcome to the wiki!

## Quick Start
Print a list of all the buttons pressed on the gamepad.
```python
from gamepad import gamepad

if __name__ == '__main__':
    while True:
        gamepad.tick()
        print(gamepad.buttons)
```