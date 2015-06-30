## Starting IPython
* `ipython` - run IPython.
* `ipython qtconsole` - runs ipython in QT window.
* `ipython qtconsole --matplotlib=inline` - runs ipython in QT window with inline plotting
* `ipython notebook` - runs the IPython notebook server
* `ipython --help | less` - IPython man page
* `ipython --help-all | less` - IPython man page with *all* command line options.

## The four most important commands
Thse four commands are shown to you every time IPython starts.

* `?`         -> Introduction and overview of IPython's features.
* `%quickref` -> Quick reference.
* `help`      -> Python's own help system.
* `object?`   -> Details about 'object', use 'object??' for extra details.

## Tab completion
Tab completion, especially for attributes, is a convenient way to explore the structure of any object you’re dealing with. Simply type object_name.<TAB> to view the object’s attributes (see the readline section for more). Besides Python objects and keywords, tab completion also works on file and directory names.
	
## Exploring your objects
Typing object_name? will print all sorts of details about any object, including docstrings, function definition lines (for call arguments) and constructor details for classes. To get specific information on an object, you can use the magic commands %pdoc, %pdef, %psource and %pfile

## Magic functions
IPython has a set of predefined ‘magic functions’. There are two kinds of magics, line-oriented and cell-oriented. Line magics are prefixed with the `%` character and work much like OS command-line calls. Cell magics are prefixed with a double `%%`, and they are functions that get as an argument not only the rest of the line, but also the lines below it in a separate argument.

The following examples show how to call the builtin %timeit magic, both in line and cell mode:

```
In [1]: %timeit range(1000)
100000 loops, best of 3: 7.76 us per loop

In [2]: %%timeit x = range(10000)
   ...: max(x)
   ...:
1000 loops, best of 3: 223 us per loop
```

The builtin magics include:

* Functions that work with code: `%run, %edit, %save, %macro, %recall,` etc.
* Functions which affect the shell: `%colors, %xmode, %autoindent, %automagic,` etc.
* Other functions such as `%reset, %timeit, %%writefile, %load, or %paste`.

You can always call them using the `%` prefix, and if you’re calling a line magic on a line by itself, you can omit even that:
```
run thescript.py
```
You can toggle this behavior by running the `%automagic` magic. Cell magics always have the `%%` prefix.

A more detailed explanation of the magic system can be obtained by calling `%magic`, and for more details on any magic function, call `%somemagic?` to read its docstring. To see all the available magic functions, call `%lsmagic`.

