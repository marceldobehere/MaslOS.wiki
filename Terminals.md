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


## disk (ID) partition
This is the partition command/tool. With this command you can manage MRAPS Partitions.
You can use partitions on any existing disk Interface.

### disk (ID) partition create
This will create an MRAPS Partition Interface (Instance) for your Disk Interface.

### disk (ID) partition init
This will initialize a default Partition Table and save it to the disk.

### disk (ID) partition save
This will save the current Partition Table to the disk.

### disk (ID) partition load
This will load the Partition Table from the disk.


### disk (ID) partition create (PARTITION ID) (SIZE IN BYTES) (NAME)
This will create a Partition with a size and a name from an undefined (not in use) partition.

### disk (ID) partition delete (PARTITION ID)
This will set the selected Partition to undefined. (It might get combined with neighbouring undefined Partitions)

### disk (ID) partition wipe (PARTITION ID)
This will wipe the contents of the selected Partition.

### disk (ID) partition resize (PARTITION ID) (SIZE IN BYTES)
This will resize the selected Partition.
The Partition size can (almost) always be decreased, but it can only be increased if the partition after it is undefined.

### disk (ID) partition read (PARTITION ID) (ADDRESS) (AMOUNT IN BYTES)
This will read an arbitrary amount of data from a partition and display it as ASCII Text.

### disk (ID) partition write (PARTITION ID) (STRING) (ADDRESS)
This will write an ASCII string into an arbitrary address in the selected Partition.

### disk (ID) partition edit (PARTITION ID) (PARAMETER) (VALUE)
This will edit a parameter of a Partition.
Parameters:
* `name` - Partition Name
* `description` - Partition Description
* `drive name` - Drive Name
* `hidden` - If the Partition is hidden









