Battlefield 2 provides for a Python "administrative" module; this module
can do pretty much anything, but the Python code that ships with BF2
serves two basic roles:

  - It implements the BF2 RCon ("Remote Console") interface
  - It implements several in-game automatic administration functions;
    the standard module automatically balances the number of players on
    each team, and handles punishment of players for killing teammates
    ("TK"ing).

The `sv.adminScript` server configuration directive tells the BF2 game
engine which administrative module should be loaded as the engine is
starting up; this directive gives the name of the Python module to load
in the `Battlefield 2 Server/admin` directory; the default
administrative module that ships with BF2 is called, appropriately,
`default`:

``` 
 sv.adminScript "default" 
```

You can create your own administrative modules; just put them in the
`Battlefield 2 Server/admin` directory and change the setting for
`sv.adminScript` in the `ServerSettings.con` file. One example of a
custom administrative module can be found
[here](Scripts:Modified_admin_script "wikilink") (in this case, it's an
expansion of the `default` module that adds more features).

## Module Methods

Any administrative module, including `default`, has three methods which
are called by the game engine itsef:

  - init()  
    The game engine calls this method while it is [starting
    up](Big_Picture "wikilink"); in the `default` module, this method
    reads the admin configuration file (`default.cfg`), initializes the
    admin system, registers to receive
    [RemoteCommand](Event_Reference#Command_Events "wikilink") events,
    etc.
  - shutdown()  
    The game engine calls this method when the server is shutting down
    (shutting down completely--not just after each game round). In the
    `default` module this method just closes the TCP socket used for
    receiving RCon commands from the network.
  - update()  
    The game engine calls this method roughly every 30ms; in the
    `default` module, this method checks for any new input arriving over
    the network TCP RCon socket.

## RCon

BF2 includes an "RCon" (Remote Console) function that allows many
administrative functions that can be done from the regular console (the
black-and-white curses interface on the machine running the BF2 server)
to be done from a "remote console"--either from within a BF2 game client
(accessed by a player pressing the "\~" key), or via a TCP network
interface.

The RCon interface is implemented completely in Python, with the code in
the `Battlefield 2 Server/admin` directory. The game engine provides
five facilities that this Python code uses:

  - As part of it's [start-up procedure](Big_Picture "wikilink"), the
    server imports the Python module in the `admin` directory specified
    by the `sv.adminScript` directive. This is normally the `default`
    module, but the fact