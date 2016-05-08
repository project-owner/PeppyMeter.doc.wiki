To start PeppyMeter run the command:
```
> python peppymeter.py
```
If the current data source is 'pipe' and because of any reason the program cannot connect to the named pipe the message 'Cannot connect to the pipe' will be printed out to the standard output. The meter UI still will be displayed but it will always show volume level '0'.

If everyting is OK you should be able to see UI with the animated meter reflecting the changing volume level.

To stop the PeppyMeter either press keys Ctrl-C on the keyboard or close the window where program is running.