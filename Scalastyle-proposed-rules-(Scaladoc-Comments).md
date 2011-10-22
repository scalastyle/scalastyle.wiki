This page contains proposed rules for Scalastyle, category Scaladoc.

# Scaladoc Comments
## ScaladocPackage
Checks that each Scaladoc package has a Scaladoc file (package.html) used for commenting.

## ScaladocType
Checks Scaladoc comments for class and interface definitions.

## ScaladocMethod
Checks the Scaladoc of a method or constructor.

## ScaladocVariable
Checks that variables have Scaladoc comments. 

## ScaladocStyle
Validates Scaladoc comments to help ensure they are well formed. The following checks are performed:

* Ensures the first sentence ends with proper punctuation (That is a period, question mark, or exclamation mark, by default). Scaladoc automatically places the first sentence
in the method summary table and index. With out proper punctuation the Scaladoc may be malformed. All items eligible for the {@inheritDoc} tag are exempt from this requirement.
* Check text for Scaladoc statements that do not have any description. This includes both completely empty Scaladoc, and Scaladoc with only tags such as @param and @return.
* Check text for incomplete HTML tags. Verifies that HTML tags have corresponding end tags and issues an "Unclosed HTML tag found:" error if not. An "Extra HTML tag found:" error
is issued if an end tag is found without a previous open tag.
* Check that a package Scaladoc comment is well-formed (as described above) and NOT missing from any package-info.java files.
* Check for allowed HTML tags. The list of allowed HTML tags is "a", "abbr", "acronym", "address", "area", "b", "bdo", "big", "blockquote", "br", "caption", "cite", "code", "colgroup", "del", "div", "dfn", "dl", "em", "fieldset", "h1" to "h6", "hr", "i", "img", "ins", "kbd", "li", "ol", "p", "pre", "q", "samp", "small", "span", "strong", "sub", "sup", "table", "tbody", "td", "tfoot", "th", "thread", "tr", "tt", "ul".

These checks were patterned after the checks made by the <a href="http://java.sun.com/j2se/javadoc/doccheck/index.html">DocCheck</a> doclet available from Sun. 

## WriteTag
Outputs a Scaladoc tag as information. Can be used e.g. with the stylesheets that sort the report by author name. To define the format for a tag, set property tagFormat
to a regular expression. This check uses two different severity levels. The normal one is used for reporting when the tag is missing.
The additional one (tagSeverity) is used for the level of reporting when the tag exists. 
