**Welcome to the wiki!**
***
Made for such a controller.

![Gamepad PS1](https://nextgame.net/upload/iblock/a23/buy-geympad-provodnoy-dual-shock-seryy-ps-one-for-aksessuary.jpg)

But you can try on another one.
## Quick Start
Print a list of all the buttons pressed on the gamepad.
```python
from gamepad import gamepad

if __name__ == '__main__':
    while True:
        gamepad.tick()
        print(gamepad.buttons)
```