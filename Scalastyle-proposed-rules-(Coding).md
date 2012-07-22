This page contains proposed rules for Scalastyle, for the category Coding.

# Coding

## CovariantEquals (Done)
Checks that classes that define a covariant equals() method also override method equals(java.lang.Object).
Inspired by <a href="http://www.cs.umd.edu/~pugh/java/bugs/docs/findbugsPaper.pdf">findbugs</a>.
Rationale: Mistakenly defining a covariant equals() method without overriding method equals(java.lang.Object) can produce unexpected runtime behaviour. 

## EmptyStatement
Detects empty statements (standalone ;). 

## EqualsHashCode (Done)
Checks that classes that override equals() also override hashCode().
Rationale: The contract of equals() and hashCode() requires that equal objects have the same hashCode.
Hence, whenever you override equals() you must override hashCode() to ensure that your class can be used in collections that are hash based. 

## FinalLocalVariable
Checks that local variables that never have their values changed are declared val. The check can be configured to also check that unchanged parameters are declared val. 

## HiddenField
Checks that a local variable or a parameter does not shadow a field that is defined in the same class. 

## IllegalInstantiation
Checks for illegal instantiations where a factory method is preferred. Rationale: Depending on the project, for some classes it might
be preferable to create instances through factory methods rather than calling the constructor.
A simple example is the java.lang.Boolean class. In order to save memory and CPU cycles, it is preferable to use the predefined constants TRUE and FALSE.
Constructor invocations should be replaced by calls to Boolean.valueOf(). Some extremely performance sensitive projects may require the use of factory methods
for other classes as well, to enforce the usage of number caches or object pools.

## MagicNumber (Partially done)
Checks that there are no "magic numbers", where a magic number is a numeric literal that is not defined as a constant. By default, -1, 0, 1, and 2 are not considered to be magic numbers. 
Currently, this just checks for the use of numbers other than those above. It should not warn about the use of magic number if the assignment is a simple val f = 4 in an object.

## MissingSwitchDefault
Checks that pattern matches have "_" clause. Rationale: It's usually a good idea to introduce a default case in every pattern match statement.
Even if the developer is sure that all currently possible cases are covered, this should be expressed in the default branch, e.g. by using an assertion.
This way the code is protected aginst later changes, e.g. introduction of new types in an enumeration type. 

## RedundantThrows
Checks for redundant exceptions declared in throws clause such as duplicates, unchecked exceptions or subclasses of another declared exception.

## SimplifyBooleanExpression
Checks for overly complicated boolean expressions. Currently finds code like if (b == true), b || true, !false, etc.
Rationale: Complex boolean logic makes code hard to understand and maintain.

## SimplifyBooleanReturn
Checks for overly complicated boolean return statements. For example the following code `if (valid()) return false; else return true; `
could be written as ` return !valid(); `
The Idea for this Check has been shamelessly stolen from the equivalent <a href="http://pmd.sourceforge.net">PMD</a> rule.

## NestedForDepth
Restricts nested for blocks to a specified depth (default = 1). 

## NestedIfDepth
Restricts nested if-else blocks to a specified depth (default = 1). 

## NestedTryDepth
Restricts nested try blocks to a specified depth (default = 1). 

## NoClone (Done)
Checks that the clone method is not overridden from the Object class.
Rationale: The clone method relies on strange/hard to follow rules that do not work it all situations.
Consequently, it is difficult to override correctly. Below are some of the rules/reasons why the clone method should be avoided.
<ul> <li> Classes supporting the clone method should implement the Cloneable interface but the Cloneable interface does not include the clone method.
As a result, it doesn't enforce the method override. </li>
<li> The Cloneable interface forces the Object's clone method to work correctly. Without implementing it, the Object's clone method will throw a CloneNotSupportedException. </li>
<li> Non-final classes must return the object returned from a call to super.clone(). </li>
<li> Final classes can use a constructor to create a clone which is different from non-final classes. </li>
<li> If a super class implements the clone method incorrectly all subclasses calling super.clone() are doomed to failure. </li>
<li> If a class has references to mutable objects then those object references must be replaced with copies in the clone method after calling super.clone(). </li>
<li> The clone method does not work correctly with final mutable object references because final references cannot be reassigned. </li>
<li> If a super class overrides the clone method then all subclasses must provide a correct clone implementation. </li> </ul>
Two alternatives to the clone method, in some cases, is a copy constructor or a static factory method to return copies of an object.
Both of these approaches are simpler and do not conflict with final fields. The do not force the calling client to handle a CloneNotSuportException.
They also are typed therefore no casting is necessary. Finally, they are more flexible since they can take interface types rather than concrete classes.
Sometimes a copy constructor or static factory is not an acceptable alternative to the clone method.
The example below highlights the limitation of a copy constructor (or static factory).
Assume Square is a subclass for Shape. ` Shape s1 = new Square(); System.out.println(s1 instanceof Square); //true `
...assume at this point the code knows nothing of s1 being a Square that's the beauty of polymorphism but the code wants to copy the Square which is declared as a Shape, its super type...
` Shape s2 = new Shape(s1);
//using the copy constructor System.out.println(s2 instanceof Square); //false `
The working solution (without knowing about all subclasses and doing many casts) is to do the following (assuming correct clone implementation).
` Shape s2 = s1.clone(); System.out.println(s2 instanceof Square); //true `
Just keep in mind if this type of polymorphic cloning is required then a properly implemented clone method may be the best choice.
Much of this information was taken from Effective Java: Programming Language Guide First Edition by Joshua Bloch pages 45-52.
Give Bloch credit for writing an excellent book. This check is almost exactly the same as the {@link NoFinalizerCheck} 

## NoFinalizer (Done)
Verifies there are no finalize() methods defined in a class.

## SuperClone
Checks that an overriding clone() method invokes super.clone(). Reference: <a href="http://java.sun.com/j2se/1.4.2/docs/api/java/lang/Object.html#clone()">Object.clone()</a>. 

## SuperFinalize
Checks that an overriding finalize() method invokes super.finalize(). Reference: <a href="http://java.sun.com/docs/books/tutorial/java/data/garbagecollection.html">Cleaning Up Unused Objects</a>. 

## IllegalCatch
Catching java.lang.Exception, java.lang.Error or java.lang.RuntimeException is almost never acceptable.
Rationale: Junior developers often simply catch Exception in an attempt to handle multiple exception classes.
This unfortunately leads to code that inadvertantly catchs NPE, OutOfMemoryErrors, etc.

## IllegalThrows
This check can be used to ensure that types are not declared to be thrown. Declaring to throw java.lang.Error or java.lang.RuntimeException is almost never acceptable.

## PackageDeclaration
Ensure a class has a package declaration, and (optionally) whether the package name matches the directory name for the source file.
Rationale: Classes that live in the null package cannot be imported. Many novice developers are not aware of this.

## ReturnCount
Restricts the number of return statements. Default = 2.
Rationale: Too many return points can be indication that code is attempting to do too much or may be difficult to understand.

## IllegalType
Checks that particular class are never used as types in variable declarations, return values or parameters.
Includes a pattern check that by default disallows abstract classes.
Rationale: Helps reduce coupling on concrete classes. In addition abstract classes should be thought of a convenience base class implementations
of interfaces and as such are not types themselves. 

## DeclarationOrder
[MJF] TODO to be updated to fit in with Scala Style guide
According to <a href="http://java.sun.com/docs/codeconv/html/CodeConventions.doc2.html#1852"> Code Conventions for the Java Programming Language</a> , the parts of a class or interface declaration should appear in the following order: <ol> <li> Class (static) variables. First the public class variables, then the protected, then package level (no access modifier), and then the private. </li> <li> Instance variables. First the public class variables, then the protected, then package level (no access modifier), and then the private. </li> <li> Constructors </li> <li> Methods </li> </ol> 

## ExplicitInitialization
Checks if any class or object member explicitly initialized to default for its type value (null for object references, zero for numeric types and char and false for boolean.
Rationale: each instance variable gets initialized twice, to the same value.
Java initializes each instance variable to its default value (0 or null) before performing any initialization specified in the code.
So in this case, x gets initialized to 0 twice, and bar gets initialized to null twice. So there is a minor inefficiency.
This style of coding is a hold-over from C/C++ style coding, and it shows that the developer isn't really confident that Java really initializes instance variables to default values.

## MultipleStringLiterals
Checks for multiple occurrences of the same string literal within a single file.
Rationale: Code duplication makes maintenance more difficult, so it can be better to replace the multiple occurrences with a constant.

## MultipleVariableDeclarations
[MJF] update for Scala style guide
Checks that each variable declaration is in its own statement and on its own line.
Rationale: <a href="http://java.sun.com/docs/codeconv/html/CodeConventions.doc5.html#2991"> the SUN Code conventions chapter 6.1</a> recommends that declarations should be one per line/statement. 

## RequireThis
Checks that code doesn't rely on the "this" default, i.e. references to instance variables and methods of the present object are explicitly of the form "this.varName" or "this.methodName(args)".

## UnnecessaryParentheses
Checks for the use of unnecessary parentheses. 

## OneStatementPerLine
Checks there is only one statement per line. The following line will be flagged as an error:
` x = 1; y = 2; // Two statements on a single line.` 


## LazyValOverriding

Avoid null during initialization of overriding val: see https://github.com/paulp/scala-faq/wiki/Initialization-Order.
override val (with no 'lazy') or override def when abstract definition is a val and we are not in an early initialization block.

### Configuration

* early-init: accept only early-initialization block
* lazy val: accept only lazy val
* both