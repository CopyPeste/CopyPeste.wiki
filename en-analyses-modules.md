# Analyses modules

They can perform several different analyses on OpenBSD's ports tree.  

Here a list of the today's available modules and their development progression:

| Name | Development status | Description |
|------|--------------------|-------------|
|[Find Duplicate Files](#find-duplicate-files)|Optimisation|This module is in charge to find the duplicate files|
|[Search project similarities](#search-project-similarities)|In Progress|This module aims to calculate a percentage of similarities across several projects|
|[Find Content Files](#find-content-files)|In progress|This module aims to check if a code is present in any other file|

***

## Modules descriptions

### Find Duplicate Files

This module is in charge to save in the database every possible duplication, more or less total, of the files available in the ports tree. To do so, it will use a scanner of the ports tree generated on the first run of CopyPeste. This mean that this module will read from the database a huge amount of data and put it in memory.

Notice that today the number of duplicated files and their proportions is unknown. Thus, the amount of data that will be inserted is unknown too and can't really be estimated either. However we could provide a small calculus. If we admit that the number of duplication is at 5% of its consistency, the number of records in the database could be up to several thousands of entries.

### Search Project Similarities

Will come.

### Find Content Files

Will come.

## Development

Analyses modules, developed in Ruby, must respect a given format to be loaded correctly by the core's mechanisms.

First of all, all the files related to an analysis module must be in the folder 'CopyPeste/public/modules/analysis/'. Plus, the name of the sub folder must match the name of the module. For example, le analysis module 'fdf' is in the folder 'CopyPeste/public/modules/analysis/fdf/' and loaded interface must be in 'CopyPeste/public/modules/analysis/fdf/fdf.rb'.

The interface must contain some given elements required to ensure its behaviour.  
Here is an example:

```ruby
nameAnalysisModule do
  description {
    "This is an analysis module for CopyPeste."
  }

  author { "Team Algo" }

  usage { "Just run it!" }

  init { module.new() }

  impl {
  class module

      attr_accessor :options
      attr_accessor :show

      def initialize
      @options = {
          "option1" => {
            :helper => "Option 1",
            :allowed => [0, 1],
            :value => 0
          },
          "option2" => {
            :helper => "Option 2",
            :allowed => [0, 1],
            :value => 0
          }
        }
      end

     def run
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

First of all, the 'options' attribute must be accessible both by a getter and a setter. It must contain a hash hosting the options available. Every options must provide the following sub hash:
* helper: a String with a description of the option;
* allowed: an Iterable containing the possible values. If missing, any value is permitted;
* value: the default value (may be set later by the user).

The 'show' attribute, also accessible both by a getter and a setter, must provide a Ruby Proc allowing the module to interact with the UI module in case it needs to render something. It may be used as follow:

```ruby
@show.call <Some message>
```

Also, a public method 'run' must be implemented. It is the entry point of the execution of the module.

### Ruby requires

Since the modules are loaded dynamically, paths to files may be incorrect when used through the 'require_relative' keyword. Thus, it is necessary to use the [Require tool](en-framework#dynamic-requires) CopyPeste provides.
