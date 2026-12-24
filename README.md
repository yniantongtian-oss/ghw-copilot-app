# Campus Optics Lab Adventure

A short command-line choose-your-own-adventure about a student lost in the
campus optics lab on the night before a hackathon deadline. Choices can add
items to your inventory, which unlocks additional routes.

Run with Python 3:

```sh
python3 adventure.py
```

Enter a choice number to continue, `u` to step back, or `q` to quit.
Undo restores the previous room and its inventory. You can backtrack more
than once before an ending, including after picking up an item.

Run the tests with:

```sh
python3 -m unittest -v
```
