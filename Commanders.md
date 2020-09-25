# Commanders.py

Please confirm that you have installed the following modules:
* treelib

## Starting
We start by importing and creating a Commander object.
```python
from helpers.Commander import Commander

command = Commander("!")
```

## Defining a function as a command
And then, we can define a command
```python
@command() # Register function as a command
def ping():
    print("Pong!")
```

## Calling the command
Call the command by:
```python
command.run("!ping")
```

The console should have this result:
`Pong!`

### ** You can also define a function and use `command.register()`

Also, we provide a Tree object. You can use `command.tree.show()` to show the tree

