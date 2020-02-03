# CODING GUIDE LINES
* keep it simple. Simpler is always better. Reduce complexity as much as possible.
* add logging with lombok log4j2 where needed.
* if getters and setters are needed without lombok, put them to the end of the class without comments or java doc.
* be conssistent with the packaging for all of the microservices (controller, service, repository, util, etc).
* use explanatory variables.
* if you do something a certain way, do all similar things in the same way.

### Methods:

* methods should be grouped by functionality rather than by scope (in order of ussage will be nice).
* keep them as small ass possible
* do one thing
* use descriptive names
* prefer fewer arguments
* use conssistant spacing bewteen methods
* getters and setters should be grouped at the bottom of the class;
* @Overided methods should all be grouped in one section of the class.
* add java doc to the complex methods 

**ON DEVELOPMENT...**


CLEAN CODE CHEATSHEET: https://www.planetgeek.ch/wp-content/uploads/2014/11/Clean-Code-V2.4.pdf



> _"Any fool can write code that a computer can understand. Good programmers write code that humans can understand."
                                                                                               quote by Martin Fowler  