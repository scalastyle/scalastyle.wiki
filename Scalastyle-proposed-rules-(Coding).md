
This page contains proposed rules for Scalastyle. These rules are from Checkstyle, and do not necessarily apply to Scalastyle.
# Coding
## ArrayTrailingComma
Checks that array initialization contains a trailing comma. <source> int[] a = new int[] { 1, 2, 3, }; </source> The check allows to not add a comma if both left and right curlys are on the same line. <source> return new int[] { 0 }; </source> Rationale: Putting this comma in makes it easier to change the order of the elements or add new elements on the end. 
## AvoidInlineConditionals
Detects inline conditionals. An example inline conditional is this: <source> String a = getParameter("a"); String b = (a==null || a.length&lt;1) ? null : a.substring(1); </source> Rationale: Some developers find inline conditionals hard to read, so their company's coding standards forbids them. 
## CovariantEquals
Checks that classes that define a covariant equals() method also override method equals(java.lang.Object). Inspired by <a href="http://www.cs.umd.edu/~pugh/java/bugs/docs/findbugsPaper.pdf">findbugs</a>. Rationale: Mistakenly defining a covariant equals() method without overriding method equals(java.lang.Object) can produce unexpected runtime behaviour. 
## DoubleCheckedLocking
The &quot;double-checked locking&quot; idiom (DCL) tries to avoid the runtime cost of synchronization. An example that uses the DCL idiom is this: <source> public class MySingleton { private static theInstance = null; private MySingleton() {} public MySingleton getInstance() { if ( theInstance == null ) { // synchronize only if necessary synchronized( MySingleton.class ) { if ( theInstance == null ) { theInstance = new MySingleton(); } } } } } </source> The problem with the DCL idiom in Java is that it just does not work correctly. Using it introduces bugs that are extremely hard to track down and reproduce. The <a href="http://www.cs.umd.edu/~pugh/java/memoryModel/DoubleCheckedLocking.html"> &quot;Double-Checked Locking is Broken&quot; Declaration</a> has an in depth explanation of the exact problem which has to do with the semantics of the Java memory model. The DoubleCheckedLocking check will find source code where a test is wrapped in a synchronized block that is wrapped in the same test, like in the example above. 
## EmptyStatement
Detects empty statements (standalone ;). 
## EqualsAvoidNull
Checks that any combination of String literals with optional assignment is on the left side of an equals() comparison. The check also processes String.equalsIgnoreCase() invocations (which can be suppressed). Rationale: Calling the equals() method on String literals will avoid a potential NullPointerException. Also, it is pretty common to see null check right before equals comparisons which is not necessary in the below example. For example: <source> String nullString = null; nullString.equals(&quot;My_Sweet_String&quot;); </source> should be refactored to: <source> String nullString = null; &quot;My_Sweet_String&quot;.equals(nullString); </source> Limitations: If the equals method is overridden or a covariant equals method is defined and the implementation is incorrect (where s.equals(t) does not return the same result as t.equals(s)) then rearranging the called on object and parameter may have unexpected results Java's Autoboxing feature has an affect on how this check is implemented. Pre Java 5 all IDENT + IDENT object concatenations would not cause a NullPointerException even if null. Those situations could have been included in this check. They would simply act as if they surrounded by String.valueof() which would concatenate the String null. The following example will cause a NullPointerException as a result of what autoboxing does. <source> Integer i = null, j = null; String number = "5" number.equals(i + j); </source> Since, it is difficult to determine what kind of Object is being concatenated all ident concatenation is considered unsafe. 
## EqualsHashCode
Checks that classes that override equals() also override hashCode(). Rationale: The contract of equals() and hashCode() requires that equal objects have the same hashCode. Hence, whenever you override equals() you must override hashCode() to ensure that your class can be used in collections that are hash based. 
## FinalLocalVariable
Checks that local variables that never have their values changed are declared final. The check can be configured to also check that unchanged parameters are declared final. 
## HiddenField
Checks that a local variable or a parameter does not shadow a field that is defined in the same class. 
## IllegalInstantiation
Checks for illegal instantiations where a factory method is preferred. Rationale: Depending on the project, for some classes it might be preferable to create instances through factory methods rather than calling the constructor. A simple example is the java.lang.Boolean class. In order to save memory and CPU cycles, it is preferable to use the predefined constants TRUE and FALSE. Constructor invocations should be replaced by calls to Boolean.valueOf(). Some extremely performance sensitive projects may require the use of factory methods for other classes as well, to enforce the usage of number caches or object pools. 
## IllegalToken
Checks for illegal tokens. Rational: Certain language features often lead to hard to maintain code or are non-obvious to novice developers. Other features may be discouraged in certain frameworks, such as not having native methods in EJB components. 
## IllegalTokenText
Checks for illegal token text. 
## InnerAssignment
Checks for assignments in subexpressions, such as in String s = Integer.toString(i = 2);. Rationale: With the exception of for iterators, all assignments should occur in their own toplevel statement to increase readability. With inner assignments like the above it is difficult to see all places where a variable is set. 
## MagicNumber
Checks that there are no &quot;magic numbers&quot;, where a magic number is a numeric literal that is not defined as a constant. By default, -1, 0, 1, and 2 are not considered to be magic numbers. 
## MissingSwitchDefault
Checks that switch statement has &quot;default&quot; clause. Rationale: It's usually a good idea to introduce a default case in every switch statement. Even if the developer is sure that all currently possible cases are covered, this should be expressed in the default branch, e.g. by using an assertion. This way the code is protected aginst later changes, e.g. introduction of new types in an enumeration type. 
## ModifiedControlVariable
Check for ensuring that for loop control variables are not modified inside the for block. An example is: <source> for (int i = 0; i &lt; 1; i++) { i++; } </source> Rationale: If the control variable is modified inside the loop body, the program flow becomes more difficult to follow. An option is to replace the for loop with a while loop. 
## RedundantThrows
Checks for redundant exceptions declared in throws clause such as duplicates, unchecked exceptions or subclasses of another declared exception. 
## SimplifyBooleanExpression
Checks for overly complicated boolean expressions. Currently finds code like if (b == true), b || true, !false, etc. Rationale: Complex boolean logic makes code hard to understand and maintain. 
## SimplifyBooleanReturn
Checks for overly complicated boolean return statements. For example the following code <source> if (valid()) return false; else return true; </source> could be written as <source> return !valid(); </source> The Idea for this Check has been shamelessly stolen from the equivalent <a href="http://pmd.sourceforge.net">PMD</a> rule. 
## StringLiteralEquality
Checks that string literals are not used with == or &#33;=. Rationale: Novice Java programmers often use code like: <source> if (x == &quot;something&quot;) </source> when they mean <source> if (&quot;something&quot;.equals(x)) </source> 
## NestedForDepth
Restricts nested for blocks to a specified depth (default = 1). 
## NestedIfDepth
Restricts nested if-else blocks to a specified depth (default = 1). 
## NestedTryDepth
Restricts nested try blocks to a specified depth (default = 1). 
## NoClone
Checks that the clone method is not overridden from the Object class. Rationale: The clone method relies on strange/hard to follow rules that do not work it all situations. Consequently, it is difficult to override correctly. Below are some of the rules/reasons why the clone method should be avoided. <ul> <li> Classes supporting the clone method should implement the Cloneable interface but the Cloneable interface does not include the clone method. As a result, it doesn't enforce the method override. </li> <li> The Cloneable interface forces the Object's clone method to work correctly. Without implementing it, the Object's clone method will throw a CloneNotSupportedException. </li> <li> Non-final classes must return the object returned from a call to super.clone(). </li> <li> Final classes can use a constructor to create a clone which is different from non-final classes. </li> <li> If a super class implements the clone method incorrectly all subclasses calling super.clone() are doomed to failure. </li> <li> If a class has references to mutable objects then those object references must be replaced with copies in the clone method after calling super.clone(). </li> <li> The clone method does not work correctly with final mutable object references because final references cannot be reassigned. </li> <li> If a super class overrides the clone method then all subclasses must provide a correct clone implementation. </li> </ul> Two alternatives to the clone method, in some cases, is a copy constructor or a static factory method to return copies of an object. Both of these approaches are simpler and do not conflict with final fields. The do not force the calling client to handle a CloneNotSuportException. They also are typed therefore no casting is necessary. Finally, they are more flexible since they can take interface types rather than concrete classes. Sometimes a copy constructor or static factory is not an acceptable alternative to the clone method. The example below highlights the limitation of a copy constructor (or static factory). Assume Square is a subclass for Shape. <source> Shape s1 = new Square(); System.out.println(s1 instanceof Square); //true </source> ...assume at this point the code knows nothing of s1 being a Square that's the beauty of polymorphism but the code wants to copy the Square which is declared as a Shape, its super type... <source> Shape s2 = new Shape(s1); //using the copy constructor System.out.println(s2 instanceof Square); //false </source> The working solution (without knowing about all subclasses and doing many casts) is to do the following (assuming correct clone implementation). <source> Shape s2 = s1.clone(); System.out.println(s2 instanceof Square); //true </source> Just keep in mind if this type of polymorphic cloning is required then a properly implemented clone method may be the best choice. Much of this information was taken from Effective Java: Programming Language Guide First Edition by Joshua Bloch pages 45-52. Give Bloch credit for writing an excellent book. This check is almost exactly the same as the {@link NoFinalizerCheck} 
## NoFinalizer
Verifies there are no finalize() methods defined in a class. 
## SuperClone
Checks that an overriding clone() method invokes super.clone(). Reference: <a href="http://java.sun.com/j2se/1.4.2/docs/api/java/lang/Object.html#clone()">Object.clone()</a>. 
## SuperFinalize
Checks that an overriding finalize() method invokes super.finalize(). Reference: <a href="http://java.sun.com/docs/books/tutorial/java/data/garbagecollection.html">Cleaning Up Unused Objects</a>. 
## IllegalCatch
Catching java.lang.Exception, java.lang.Error or java.lang.RuntimeException is almost never acceptable. Rationale: Junior developers often simply catch Exception in an attempt to handle multiple exception classes. This unfortunately leads to code that inadvertantly catchs NPE, OutOfMemoryErrors, etc. 
## IllegalThrows
This check can be used to ensure that types are not declared to be thrown. Declaring to throw java.lang.Error or java.lang.RuntimeException is almost never acceptable. 
## PackageDeclaration
Ensure a class is has a package declaration, and (optionally) whether the package name matches the directory name for the source file. Rationale: Classes that live in the null package cannot be imported. Many novice developers are not aware of this. 
## JUnitTestCase
Ensures that the setUp(), tearDown()methods are named correctly, have no arguments, return void and are either public or protected. Also ensures that suite() is named correctly, have no arguments, return junit.framewotk.Test, public and static. Rationale: often times developers will misname one or more of these methods and not realise that the method is not being called. 
## ReturnCount
Restricts the number of return statements. Default = 2. Ignores specified methods (equals() by default). Rationale: Too many return points can be indication that code is attempting to do too much or may be difficult to understand. 
## IllegalType
Checks that particular class are never used as types in variable declarations, return values or parameters. Includes a pattern check that by default disallows abstract classes. Rationale: Helps reduce coupling on concrete classes. In addition abstract classes should be thought of a convenience base class implementations of interfaces and as such are not types themselves. 
## DeclarationOrder
According to <a href="http://java.sun.com/docs/codeconv/html/CodeConventions.doc2.html#1852"> Code Conventions for the Java Programming Language</a> , the parts of a class or interface declaration should appear in the following order: <ol> <li> Class (static) variables. First the public class variables, then the protected, then package level (no access modifier), and then the private. </li> <li> Instance variables. First the public class variables, then the protected, then package level (no access modifier), and then the private. </li> <li> Constructors </li> <li> Methods </li> </ol> 
## ParameterAssignment
Disallow assignment of parameters. Rationale: Parameter assignment is often considered poor programming practice. Forcing developers to declare parameters as final is often onerous. Having a check ensure that parameters are never assigned would give the best of both worlds. 
## ExplicitInitialization
Checks if any class or object member explicitly initialized to default for its type value (null for object references, zero for numeric types and char and false for boolean. Rationale: each instance variable gets initialized twice, to the same value. Java initializes each instance variable to its default value (0 or null) before performing any initialization specified in the code. So in this case, x gets initialized to 0 twice, and bar gets initialized to null twice. So there is a minor inefficiency. This style of coding is a hold-over from C/C++ style coding, and it shows that the developer isn't really confident that Java really initializes instance variables to default values. 
## DefaultComesLast
Check that the default is after all the cases in a switch statement. Rationale: Java allows default anywhere within the switch statement. But it is more readable if it comes after the last case. 
## MissingCtor
Checks that classes (except abtract one) define a ctor and don't rely on the default one. 
## FallThrough
Checks for fall through in switch statements Finds locations where a case contains Java code - but lacks a break, return, throw or continue statement. The check honores special comments to supress the warning. By default the text "fallthru", "fall through", "fallthrough", "falls through" and "fallsthrough" are recognized (case sensitive). The comment containing this words must be a one-liner and must be on the last none-empty line before the case triggering the warning or on the same line before the case (urgly, but possible). <source> switch (i){ case 0: i++; // fall through case 1: i++; // falls through case 2: { i++; } // fallthrough case 3: i++; /* fallthru */case 4: i++ break; } </source> Note: the check works in assumption that there is no unreachable code in the case. 
## MultipleStringLiterals
Checks for multiple occurrences of the same string literal within a single file. Rationale: Code duplication makes maintenance more difficult, so it can be better to replace the multiple occurrences with a constant. 
## MultipleVariableDeclarations
Checks that each variable declaration is in its own statement and on its own line. Rationale: <a href="http://java.sun.com/docs/codeconv/html/CodeConventions.doc5.html#2991"> the SUN Code conventions chapter 6.1</a> recommends that declarations should be one per line/statement. 
## RequireThis
Checks that code doesn't rely on the &quot;this.&quot; default, i.e. references to instance variables and methods of the present object are explicitly of the form &quot;this.varName&quot; or &quot;this.methodName(args)&quot;. 
## UnnecessaryParentheses
Checks for the use of unnecessary parentheses. 
## OneStatementPerLine
Checks there is only one statement per line. The following line will be flagged as an error: <source> x = 1; y = 2; // Two statments on a single line.</source> 
