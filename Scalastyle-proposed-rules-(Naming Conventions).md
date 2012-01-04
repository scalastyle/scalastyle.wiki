This page contains proposed rules for Scalastyle, category Naming Conventions.

# Naming Conventions

## MethodNames
Checks that the method names follow the regular expression [a-z][a-zA-Z]*

### Parameters
* regex: the regular expression to use
* ignoreNonAlphaMethodNames: if true, only check method names with alphanumeric characters in, so def +() will not be checked, but def foo+() will be.

## ClassNames (Done)
Checks that the class names follow the regular expression [A-Z][a-zA-Z]*

### Parameters
* regex: the regular expression to use

## ObjectNames (Done)
Checks that the object names follow the regular expression [A-Z][a-zA-Z]*

### Parameters
* regex: the regular expression to use

## FieldNames
Checks that the field names follow the regular expression [a-z][a-zA-Z]*

### Parameters
* regex: the regular expression to use

## VariableNames
Checks that the variable names follow the regular expression [a-z][a-zA-Z]*

### Parameters
* regex: the regular expression to use

## TypeParameterNames
Checks that the type parameter names follow the regular expression [A-Z]

### Parameters
* regex: the regular expression to use

## TypeParameterNames
Checks that the type parameter names follow the regular expression [A-Z]

### Parameters
* regex: the regular expression to use
