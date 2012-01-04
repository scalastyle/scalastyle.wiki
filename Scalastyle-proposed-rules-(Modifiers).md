This page contains proposed rules for Scalastyle, section Modifiers.

# Modifiers

## ModifierOrder
Checks that the order of modifiers conforms to the suggestions in the Scala style guide. The correct order is: to be defined.

## RedundantModifier
[MJF can you have redundant modifiers in Scala? Yes, abstract trait T] Checks for redundant modifiers in:

* interface and annotation definitions,
* the final modifier on methods of final classes, and 
* inner interface declarations that are declared as static

Rationale: The Java Language Specification strongly discourages the usage of "public" and "abstract" for method declarations in interface definitions as a matter of style.
Variables in interfaces and annotations are automatically public, static and final, so these modifiers are redundant as well. As annotations are a form of interface,
their fields are also automatically public, static and final just as their annotation fields are automatically public and abstract.Final classes by definition can not be extended so the final modifier on the method of a final class is redundant. 
