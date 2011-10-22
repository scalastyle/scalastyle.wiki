## Purpose

This rule detect when pattern-matching against an existing uncapitalized identifier. Since the matching will ignore/shadow the existing identifier, it could be a sign of mistake by the developer.

## Configuration
In any case the check does not pass when the previous case occurs. But there are different configurable resolution for which the check will pass when the code try to match on an existing identifier value:

* backtick: the check will accept backticked identifier.
* constant: the check will accept constant identifier (ie identifier passing the constant check (todo: link)). This could imply backtick if the constant pattern tolerate uncapitalized names.
* backtickOrConstant: one of the previous,ie any explicitation will make the check pass.