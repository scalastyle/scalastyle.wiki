This page contains proposed rules for Scalastyle. These rules are from Checkstyle, and do not necessarily apply to Scalastyle.
# Annotations
## AnnotationUseStyle
This check controls the style with the usage of annotations. 
## MissingDeprecated
Verifies that both the java.lang.Deprecated annotation is present and the @deprecated Javadoc tag is present when either is present. 
## MissingOverride
Verifies that the java.lang.Override annotation is present when the {@inheritDoc} javadoc tag is present. 
## PackageAnnotation
This check makes sure that all package annotations are in the package-info.java file. According to the Java JLS 3rd ed. The JLS does not enforce the placement of package annotations. This placement may vary based on implementation. The JLS does highly recommend that all package annotations are placed in the package-info.java file. See <a href="http://java.sun.com/docs/books/jls/third_edition/html/j3TOC.html"> Java Language specification, sections 7.4.1.1</a>. 
## SuppressWarnings
This check allows you to specify what warnings that SuppressWarnings is not allowed to suppress. You can also specify a list of TokenTypes that the configured warning(s) cannot be suppressed on. Limitations: This check does not consider conditionals inside the SuppressWarnings annotation. <br/> For example: @SupressWarnings((false) ? (true) ? "unchecked" : "foo" : "unused") According to the above example, the "unused" warning is being suppressed not the "unchecked" or "foo" warnings. All of these warnings will be considered and matched against regardless of what the conditional evaluates to. 
