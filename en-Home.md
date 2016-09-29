# CopyPeste
***

CopyPeste is a research project aiming at analysing the whole package of sources available on OpenBSD's ports tree. There is indeed a serious lack of visibility of its consistency, regarding redundancies, duplications or even vulnerabilities among the projects sources.
In order to perform that research, tools are developed to generate statistics. They are all usable through our [framework](en-Framework) by the usage of a UI (only as a CLI for now).  

CopyPeste is based on a so-called 'modular' architecture. It presents the benefits to be able to create, modify or even delete components of the project without side effects, as they are independents.  

Often named 'agents oriented', this architecture is defined by a set of agents / plug-ins that, beside having their own execution capacity, interact and share informations regarding their own availability and objectives.
The different parts of CopyPeste are then branched to a main component named [Core](en-framework#core). It handles the communication between the [UI](en-ui) and the other parts of the project as:  
- the [internal modules](en-internal-modules);  
- the [analyses modules](en-analyses-modules).

Our project also brings along a database and an algorithm library to power-up the screening of OpenBSD's ports tree.  


## I. Global architecture overview

![Globale](http://i67.tinypic.com/2qth0er.png)


## II. Main components

**1. External components**
***

A major part of CopyPeste is developed in Ruby such as the framework or the analyses modules interfaces.
However, C language is used for the development of algorithms (used by the analyses modules) to improve the execution time.  

On the [database](en-database) side, we are using MongoDB. It is used to save the results of CopyPeste's analyses but also to save informations related to the ports tree structure.

Last, it is important to mention the use of external Ruby gems like FFI (used as Ruby-C interface).


**2. Internal components**
***

CopyPeste is also subdivided into internal components. As a main view, our project modular architecture is in fact only dealing with [modules](en-modules). We can separate those modules into two categories:
- the first represents the dynamically loaded (such as the [graphical modules](en-graphical-modules) and the [analyses](en-analyses-modules) ones);
- the second represents the static modules used by the framework, required into the Ruby VM when the project is executed (the [internal modules](en-internal-modules)).

Notice that the [algorithms libraries](en-algorithms-libraries) are also considered as internal components of the framework since we provide them along.
