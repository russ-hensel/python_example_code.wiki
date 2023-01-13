### White Space 
I do not use pep 8 coding standards for white space, I do not plan to change this very soon, please bear with me.  I will add some code so you can blacken the code with black which should be able to satisfy you, I hope.

### Functions
* All examples should use a function to call the example, that way one # can comment it out and "turn it off"
* All examples should have a name that begins with "ex_"
* There are often "helper" functions that are not examples in and off them selves, but are used by examples, do not name with "ex_"
* Some helpers are in a file ex_helpers.py and are used over and over, one for example uses eval to print the code and show the result.
* ex_ functions should not be very long as this can quickly become confusing.
* ex_ functions should not use complex code unless it is an example of that code.  eval_and_print in ex_helpers is a bit more advanced than I like, but it is just too useful.
* ex_ functions do not have doc strings because they start with a print that is in effect the doc string.

### Naming
Use good name like "real" code.  f is not a file, even file may be problematic as is it a file handle, a file name, or perhaps even a path object.

### Code -> Output
* Try to make the relationship between the code and its output clear, I use eval so I can print the code with its output.