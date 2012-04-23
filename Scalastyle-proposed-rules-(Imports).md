This page contains proposed rules for Scalastyle, category Imports.

# Imports
## AvoidUnderscoreImport
Checks that there are no import statements that use the _ notation.
Rationale: Importing all classes from a package or static members from a class leads to tight coupling between packages or classes and might
lead to problems when a new version of a library introduces name clashes.

## IllegalImport (Partially Done)
Checks for imports from a set of illegal packages. By default, the check rejects all sun.* packages since programs that contain direct calls to the sun.* packages are
<a href="http://java.sun.com/products/jdk/faq/faq-sun-packages.html">not 100% Pure Java</a>. To reject other packages, set property illegalPkgs to a list of the illegal packages. 

Still to be done: cope with renames i.e. import java.util.{List => JList}

## RedundantImport
Checks for redundant import statements. An import statement is considered redundant if: 
* It is a duplicate of another import. This is, when a class is imported more than once.
* The class imported is from the scala package, e.g. importing scala.String.
* The class imported is from the same package.

## UnusedImports
Checks for unused import statements. Scalastyle uses a simple but very reliable algorithm to report on unused import statements.
An import statement is considered unused if:

* It is not referenced in the file. The algorithm does not support wild-card imports like import scala.collection.mutable._;. Most IDE's provide very sophisticated checks for imports that handle wild-card imports.
* It is a duplicate of another import. This is when a class is imported more than once.
* The class imported is from the scala package. For example importing scala.String.
* The class imported is from the same package.
* [MJF Check this is the case for Scala] <b>Optionally:</b> it is referenced in Scaladoc comments. This check is off by default, as it is considered bad practice to introduce a compile time dependency
for documentation purposes only. As an example, the import java.util.Date would be considered referenced with the Javadoc comment {@link Date}. The alternative to avoid introducing a compile time dependency would be to write the Javadoc comment as {@link java.util.Date}.

## ImportOrder
Checks the ordering/grouping of imports. Features are:

* groups imports: ensures that groups of imports come in a specific order (e.g., scala. comes first, then everything else)
* adds a separation between groups : ensures that a blank line sit between each group
* sorts imports inside each group: ensures that imports within each group are in lexicographic order
* sorts according to case: ensures that the comparison between imports is case sensitive
* groups static imports: ensures the relative order between regular imports and static imports (see <a href="property_types.html#importOrder">import orders</a>)

