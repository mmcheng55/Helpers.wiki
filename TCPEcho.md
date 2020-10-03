# TCPEcho

### Create a client link to create a TCP Echo server Object.
```py
from helpers import TCPEcho
client = TCPEcho()
```

### Create a command
```py
@client.Command()
async def random_number(): # We use random number as an example.
    import random
    return random.randint(0, 10)
```

So, it will print out the result by returning it back.

You will need a client side which send command `random_number`.
Result: `2`

Finally, you will need to run the server by this command.
```py 
client.run()
```