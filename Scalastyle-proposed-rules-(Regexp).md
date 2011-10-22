This page contains proposed rules for Scalastyle. These rules are from Checkstyle, and do not necessarily apply to Scalastyle.
# Regexp
## RegexpSingleline
A check for detecting single lines that match a supplied regular expression. Works with any file type. Rationale: This check can be used to prototype checks
and to find common bad practice such as calling ex.printStacktrace(), System.out.println(), System.exit(), etc.

## RegexpMultiline
A check for detecting that matches across multiple lines. Works with any file type. Rationale: This check can be used to when the regular expression can be span multiple lines.

## RegexpSinglelineScala
This class is variation on <a href="#RegexpSingleline">RegexpSingleline</a> for detecting single lines that match a supplied regular expression
in Scala files. It supports suppressing matches in Scala comments. 
