# Modules

CopyPeste is based on a modular framework. The aim was to abstract OpenBSD's ports tree of the implementation of the framework to use it in any custom way. Thus, it's up to the author of a CopyPeste module to implement the behaviour he wants for his code. Any developer can then join the project.  

Today, CopyPeste counts three types of modules as:

###  1. Analyses modules

Developed in Ruby using the [algorithms library](en-algorithms-libraries), those modules analyse the source codes of the projects available in OpenBSD ports tree.

For more details, please refer to the [analyses modules](en-analyses-modules) documentation.

###  2. UI modules

The UI modules allow the user to interact with the [core](en-framework#core) and analyses modules through a dedicated UI. Its objective it to retrieve the user's entries, to format their syntax in a way the core can understand them. Once the user command is treated by the core, the UI module will retrieve the request result and render it.  
The UI modules can be implemented in different ways (such as a CLI, a GUI...). However, notice that CopyPeste only brings for now a CLI as default UI.

For further details, please refer to the [ui modules](en-ui-modules) documentation.

###  3. Internal modules

Internal modules are the functionalities the Core brings to every [ui modules](en-modules#ui-modules). They correspond to a set of commands that can be interpreted by the [core](en-framework#core). Once interpreted, the result is returned to the caller, the ui module, for rendering.  
To give you quick view deeper, the loading and the execution of an analysis module are in fact only some functionalities brought by some internal modules!

For further details, please refer to [internal modules](en-internal-modules) documentation.
