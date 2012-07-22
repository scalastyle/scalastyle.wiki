This page contains proposed rules for Scalastyle, category Size Violations.

# Size Violations
## ExecutableStatementCount
Restricts the number of executable statements to a specified limit.

## AnonInnerLength
Checks for long anonymous inner classes. Rationale: If an anonymous inner class becomes very long it is hard to understand and to see the flow of the method
where the class is defined. Therefore long anonymous inner classes should usually be refactored into a named inner class.

## MethodCount
Checks the number of methods declared in each type. This includes the number of each scope (private, package, protected and public) as well as an overall total.
