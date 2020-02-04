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

### Scripts:
* keep all scripts under /resources/scripts
* create and drop scripts will be kept under /resources/scripts/base
* all other scripts will be kept under /resources/scripts/version
* for each version, a folder will be created under /resources/scripts/version/{version_number} where {version_number} is the equivalent of the number of the sprint
* naming convention for the base scripts is: create_{name_of_the_table}
* naming convention for the version scripts is: {type_of_script}_{name_of_the_table}_{task_id} where {type_of_script} can be for example alter_table and {task_id} is like SEC_XXX

Example of packages:
* /resources/scripts/version/1.0 (Sprint 1) and so on ...

Example of script name:
* alter_skills_SEC-9.sql


**ON DEVELOPMENT...**


CLEAN CODE CHEATSHEET: https://www.planetgeek.ch/wp-content/uploads/2014/11/Clean-Code-V2.4.pdf



_"Any fool can write code that a computer can understand. Good programmers write code that humans can understand."_
                                                                                               quote by Martin Fowler  