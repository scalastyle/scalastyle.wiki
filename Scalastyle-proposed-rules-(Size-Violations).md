This page contains proposed rules for Scalastyle. These rules are from Checkstyle, and do not necessarily apply to Scalastyle.
# Size Violations
## ExecutableStatementCount
Restricts the number of executable statements to a specified limit.

## FileLength
Checks for long source files.
Rationale: If a source file becomes very long it is hard to understand. Therefore long classes should usually be refactored into several individual classes that focus on a specific task.

## LineLength
Checks for long lines. Rationale: Long lines are hard to read in printouts or if developers have limited screen space for the source code,
e.g. if the IDE displays additional information like project tree, class hierarchy, etc. 

## MethodLength
Checks for long methods and constructors. Rationale: If a method becomes very long it is hard to understand. Therefore long methods should usually be refactored into
several individual methods that focus on a specific task. 

## AnonInnerLength
Checks for long anonymous inner classes. Rationale: If an anonymous inner class becomes very long it is hard to understand and to see the flow of the method
where the class is defined. Therefore long anonymous inner classes should usually be refactored into a named inner class. See also Bloch, Effective Java, p. 93.

## ParameterNumber
Checks the number of parameters of a method or constructor.

## OuterTypeNumber
[MJF This could be a maximum rather than one]
Checks for the number of types declared at the <i>outer</i> (or <i>root</i>) level in a file. Rationale: It is considered good practice to only define one outer type per file.

## MethodCount
Checks the number of methods declared in each type. This includes the number of each scope (private, package, protected and public) as well as an overall total.
