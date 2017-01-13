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

First of all, all the files related to an analysis module must be in the folder 'CopyPeste/public/modules/analysis/'. Plus, the name of the sub folder must match the name of the module. For example, the analysis module 'fdf' is in the folder 'CopyPeste/public/modules/analysis/fdf/' and loaded interface must be in 'CopyPeste/public/modules/analysis/fdf/fdf.rb'.

A module only needs to inherit from `CopyPeste::Modules::Analysis` and to implement the required methods.  
It will be registered into the framework automatically.  
Here is an example of the most basic implementation:
```ruby
class MyModule < CopyPeste::Modules::Analisis
  attr_reader :authors # must be return a [String]
  attr_reader :version # must return a [String]
  attr_reader :description # must return a [String]
  attr_accessor :options # a [Hash] containing the options

  ##
  # Operation of the module
  # @param [AnalysisResult] result the record to save data on
  # @return [Boolean] true if execution succeed, false otherwise
  # @note The persistence is ensured by the framework
  def run(result)
    true
  end
end
```

### Link between the core and the analysis module

First of all, the 'options' attribute must be accessible both by a getter and a setter. It must contain a hash hosting the options available. Every options must provide the following sub hash:
* helper: a String with a description of the option;
* allowed: an Iterable containing the possible values. If missing, any value is permitted;
* value: the default value (may be set later by the user).

```ruby
@show.call <Some message>
```

### Ruby requires

Since the modules are loaded dynamically, paths to files may be incorrect when used through the 'require_relative' keyword. Thus, it is necessary to use the [Require tool](en-framework#dynamic-requires) CopyPeste provides.
