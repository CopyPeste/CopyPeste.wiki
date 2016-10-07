# UI modules

Those modules allows the users to interact with the framework and then the analyses modules.

Here is a list of the UI modules available today:

|Name|Description| 
|:---:|:-------:|
| Console | This default UI module is a CLI, provided within CopyPeste project. |

## Available UI modules description

### CopyPeste Console

CopyPeste console is the default UI launched we propose within the project. It is configurable in the framework configuration file at 'CopyPeste/copy_peste.yml' in the variable 'modules/graphics/defaults'.

This UI is available will be shown if the configuration file isn't modified (regarding this part, at least) and when CopyPeste is launched. It can be done via:

```bash
./bin/copy_peste
```

A prompt, similar to the bash prompt, will be displayed in the terminal of the user and will be waiting for input.

|Commande|parameter(s)|Description|
|--------|------------|-----------|
| help   | None       | Displays the functionalities impemented for this ui module. |
| lam    | None       | Lists the analysis modules available. |
| exit   | None       | Exists properly CopyPeste framework. |
| use    | [n°1 - Name of the analysis module to load] | Pick the analysis module to load. |
| show_opts | None    | Displays the available options of the analysis module loaded and related informations. |
| set_opts | [n°1 - Option name] [n°2 - New value] | Updates loaded analysis modules' selected option's value. |
| run    | None | Starts the executionof the loaded analysis module with the set options. |

## Development

UI modules, developed in Ruby, must respect a given format to be loaded correctly by the core's mechanisms.

First of all, all the files related to an UI module must be in the folder 'CopyPeste/public/modules/graphics/'. Plus, the name of the sub folder must match the name of the module. For example, the UI module 'console_mode' is in the folder 'CopyPeste/public/modules/graphics/console_mode/' and loaded interface must be in 'CopyPeste/public/modules/graphics/console_mode/console_mode.rb'.

The interface must contain some given elements required to ensure its behaviour.  
Here is an example:

```ruby
nameGraphicalModule do
  description {
    "This is a console mode graphical module for CopyPeste."
  }

  author { "Team Framework" }

  usage { "Just run it!" }

  init { module.new() }

  impl {
    class module

       def initialize
       end

       def loop
       end

       def running?
       end

       def exec
       end
       
       def get_events
       end

       def set_debug_mode(bool)
       end

    end

  }
```

### Blocks

Blocks names 'description', 'authors' and 'usage' must return a String. They will be used for formatting or identification purpose.

The 'init' block endorse the role of providing the core the instance of the class handling the execution of the module.

The 'impl' block is where the developer can add the code of his module. It is where the class instantiated in the 'init' block must be defined (or at least available).

### Link between the core and the analysis module

The instance of the class built in the 'init' block must implement an interface to ensure an expected behaviour.

First of all, a method 'loop' must be implemented. It will be called by the core to render and retrieve the inputs coming from the user. Indeed, thi method must return a hash containing the informations related to the action the core has to make. This hash must be formatted as follow:


### Le lien entre core et module graphique

Tout d’abord, une méthode **loop** devra être créée. Celle-ci sera appelée par le core afin de réaliser l’affichage et récupérer les interactions utilisateurs. En effet, cette méthode doit retourner un hash contenant les informations sur l’action que le core doit réaliser. Ce hash devra être formaté comme suit:

``` ruby
hash = {
  :cmd => "",
  :opts => []
}
``` 

This hash will contain the name of the commands implemented by the [core](en-framework#core), as a String. It will also contain the options associated to this command as an iterable.

Then, the core will run the methods 'set_debug_mode' and 'get_events':
* the first one specifies if the debugging messages must be shown by the ui module when rendering;
* the second returns to the core a hash containing the event associated to an internal module name to execute.

For example, the hash returned by the ui module 'console mode':

``` ruby
events_to_command = {
    "exit" => "exit",
    "help" => "help",
    "lam" => "list_analysis_modules",
    "set_opts" => "set_analysis_mod_options",
    "show_opts" => "show_analysis_mod_options",
    "use" => "use_analysis_module",
    "run" => "run_analysis_module"
    }
```

Also, this same class must provide to the core a 'exec' method. The aim of it is to interpret different requests issued by the core but also by the analyses modules.  
This method must take a hash as parameter, containing the request to handle. These received hashes will respect this format: 

| Code | source   | type               | Description | hash |
|:----:|:--------:|:------------------:|:-----------:|:----:|
| 10   | core (1) | Rendering (0)      | Rendering request coming from the core. |`{:code => code, :data {:output => <message>}}` |
| 11   | core (1) | informational (1)  | Receive an informational message issued by the core. | `{:code => code, :data {:output => Information}}` |
| 12   | core (1) | error (2)          | Receive an error issued by the core. |`{:code => code, :data {:error_code => <error code>, :error_msg => <error message>}}` |
| 13   | core (1) | command result (3) | Receive the result of a command. | `{:code => code, :data {:cmd => <command source>, :output => <command result>, :isError => <boolean>}}` |
|20    | analyses module (2) | Rendering (0) | Rendering request issued by an analyses module. |`{:code => code, :data {:output => <message to display>}}`|
| 21   | analyses module (2) | informational (1) |  Rendering request issued by an analyses module. |`{:code => code, :data {:output => <Information>}}` |
| 22   | analyses module (2) | erreur (2) | Receive an error issued by a analyses module. | `{:code => code, :data {:error_code => <error code>, :error_msg => <error message>}}`|

Once retrieved, the ui module will be able to perform and answer the requests.

Lastly, a method 'running?' must be implemented. It is used by the code to knows if the user asked for the end of the framework. It will a boolean.

### Ruby requires

Since the modules are loaded dynamically, paths to files may be incorrect when used through the 'require_relative' keyword. Thus, it is necessary to use the [Require tool](en-framework#dynamic-requires) CopyPeste provides.
