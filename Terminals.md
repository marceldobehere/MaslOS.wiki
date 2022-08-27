Terminals are normal windows.
The cool thing is that ya can interact with em and enter commands.
Also the commands are split into Tasks so ya could execute for example to sleep commands at different terminals and it should work no problemo.

There are a few commands already which do a lot of things.

# Terminal commands

commands usually look like this
`(command) (argument 1) (argument 2) ...`

if a command or an argument has spaces, you can use quotes. (Of course. escape sequences work in quotes too!)

Here is a list of the commands:


## cls
Clears the terminal screen.

## echo (message)
Echoes a message.

## sleep (time in milliseconds)
Sleeps for the given time.

## exit
Exits the OS.


## login (username)
Logs into some account. (Might require you to enter a password)


## set (parameter name) (value)
Sets a parameter to a value.
[Here is a list of parameters for the set command](https://github.com/marceldobehere/MaslOS/wiki/Parameters-and-values-for-the-set-command)

## get (parameter name)
Displays a paramater.
[Here is a list of parameters for the get command](https://github.com/marceldobehere/MaslOS/wiki/Parameters-for-the-get-command)


## substr (string) (starting index)
Displays a string starting from that index. (for testing)


## malloc
Mallocs like 20480 bytes of memory. (used for testing)

## crash
Crashes the OS. (very important, I know)

## disk
This is the disk command.
You can use it to read/write/get data about disks.
(use `get "disk count"` to get the amount of disks)

there are a few subcommands within disk

### disk (ID) read (amount of bytes)
This will read an arbitrary amount of bytes starting from sector 0 and will print it as ascii characters.

### disk (ID) write (character) (amount of times) 
This will write the character an arbitrary amount of times into the disk starting from sector 0.

### disk create (sector count)
This will create a ram disk with an arbitrary amount of sectors. (1 Sector is 512 bytes)

### disk (ID) get (property)
This will get some data from the disk.
Properties:
* `max sector count` - Maximum amount of sectors the disk has



