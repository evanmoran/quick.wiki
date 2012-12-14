The file `make` uses to define its build rules.

Variables and Rules:

    # Variables use '='. By convention these are ALL_CAPS
    MY_VARIABLE=string of characters 

    # Rules use ':'. Notice one tab indention (spaces don't work)
    <targets>: <dependencies>          
    	<command1>
    	<command2>
    	...

