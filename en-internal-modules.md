# Internal modules

Those modules, unlike the [ui modules](en-modules#ui-modules) and the [analyses modules](en-modules#analyses-modules), aren't loaded dynamically. They are loaded the static way, when CopyPeste is started.  
They all afford CopyPeste a different functionality. They are triggered via the ui module running.

A list is available [here](en-framework#core).

Those modules are implemented by CopyPeste team since they are considered as internal components and not public ones. However, anyone is more welcome to participate and to propose any functionality.

## Development

Internal modules, developed in Ruby, must respect a given format to ensure their behaviour.  

First of all, they must be in the folder 'CopyPeste/lib/copy_peste/command/'.  
If you need several files, go for a folder named as your module. The files will be required a component of the core itself. Just be sure to respect the namespace structure.

Those modules must be Ruby modules. They extend the behaviour of an instance of the Command class (CopyPeste/lib/copy_peste/command.rb).

### Interface

Internal modules must implement those 3 methods:
* run: holds the code to execute when called;
* init: initialize the command behaviour and what will be needed during the execution;
* helper: used by the internal module 'help' to display the usage.

### Available attributes

Since those Ruby modules are extended by an instance of the Command class, they profit its attributes. The available ones are:
* cmd: contains as a String the name of the internal module called;
* opts: contains an Iterable of arguments of the command;
* graph_com: contains the methods required to format the hash intended to be given to the [ui module](en-modules#ui-modules) running;
* core_state: holds the state of the core to ensure the persistence between each call of internal module (CopyPeste/lib/copy_peste/core/core_state.rb).
