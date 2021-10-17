Welcome to the wiki!
![Gamepad PS1](https://nextgame.net/upload/iblock/a23/buy-geympad-provodnoy-dual-shock-seryy-ps-one-for-aksessuary.jpg)
## Quick Start
Print a list of all the buttons pressed on the gamepad.
```python
from gamepad import gamepad

if __name__ == '__main__':
    while True:
        gamepad.tick()
        print(gamepad.buttons)
```