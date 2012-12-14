The file `make` uses to define its build rules.

A simple rule has targets, dependencies, and commands:

    # Variables use '='. By convention these are ALL_CAPS
    VARIABLE=string of characters 

    # Rules use ':'. Notice one tab indention (spaces don't work)
    <targets>: <dependencies>          
    	<command1>
    	<command2>
    	...

Example: Create the following files.

d.txt: 

    log: all is well
    log: error my mistake

Makefile:

    t.txt: d.txt
    	grep -i 'error' d.txt > t.txt

Now run:

    make t.txt

This searches d.txt (dependency file) for any line that contains the string 'error'. This result is then put into t.txt (target file). t.txt should now be:

    log: error my mistake