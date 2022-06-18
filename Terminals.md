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
Crashes the Os. (very important, I know)