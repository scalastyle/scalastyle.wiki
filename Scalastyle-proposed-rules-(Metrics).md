This page contains proposed rules for Scalastyle, category Metrics.

# Metrics
## BooleanExpressionComplexity
Restrict the number of number of &#x26;&#x26;, ||, &#x26;, | and ^ in an expression.
Rationale: Too many conditions leads to code that is difficult to read and hence debug and maintain.
Note that the operators &#x26; and | are not only integer bitwise operators, they are also the <a href="http://java.sun.com/docs/books/jls/third_edition/html/expressions.html#15.22.2">
non-shortcut versions</a> of the boolean operators &#x26;&#x26; and ||.

## ClassDataAbstractionCoupling
This metric measures the number of instantiations of other classes within the given class. This type of coupling is not caused by inheritance or the object oriented paradigm.
Generally speaking, any abstract data type with other abstract data types as members has data abstraction coupling; therefore,
if a class has a local variable that is an instantiation (object) of another class, there is data abstraction coupling.
The higher the DAC, the more complex the data structure (classes) of the system. 

## ClassFanOutComplexity
The number of other classes a given class relies on. Also the square of this has been shown to indicate the amount of maintenence required in functional programs (on a file basis) at least. 

## CyclomaticComplexity
Checks cyclomatic complexity against a specified limit. The complexity is measured by the number of if, while, do, for, ?:, catch, match, and operators &#x26;&#x26; and || (plus one)
in the body of a constructor, method, static initializer, or instance initializer. It is a measure of the minimum number of possible paths through the source
and therefore the number of required tests. Generally 1-4 is considered good, 5-7 ok, 8-10 consider re-factoring, and 11+ re-factor now!

## NPathComplexity
The NPATH metric computes the number of possible execution paths through a function. It takes into account the nesting of conditional statements and multi-part boolean
expressions (e.g., A &amp;&amp; B, C || D, etc.). Rationale: Nejmeh says that his group had an informal NPATH limit of 200 on individual routines; functions that exceeded this
value were candidates for further decomposition - or at least a closer look.

## ScalaNCSS
Determines complexity of methods, classes and files by counting the Non Commenting Source Statements (NCSS). Rougly said the NCSS metric is calculated by counting
the source lines which are not comments, (nearly) equivalent to counting the semicolons and opening curly braces.<br/> The NCSS for a class is summarized
from the NCSS of all its methods, the NCSS of its nested classes and the number of member variable declarations.<br/> The NCSS for a file is summarized from
the ncss of all its top level classes, the number of imports and the package declaration.
Rationale: Too large methods and classes are hard to read and costly to maintain. A large NCSS number often means that a method or class has too many
responsabilities and/or functionalities which should be decomposed into smaller units. 
