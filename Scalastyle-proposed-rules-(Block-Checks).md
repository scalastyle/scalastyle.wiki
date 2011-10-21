This page contains proposed rules for Scalastyle. These rules are from Checkstyle, and do not necessarily apply to Scalastyle.
# Block Checks
## EmptyBlock
Checks for empty blocks. 
## LeftCurly
Checks for the placement of left curly braces ('{') for code blocks. The policy to verify is specified using property option. Policies eol and nlow take into account property maxLineLength. 
## NeedBraces
Checks for braces around code blocks. 
## RightCurly
Checks the placement of right curly braces ('}') for else, try, and catch tokens. The policy to verify is specified using property option. 
## AvoidNestedBlocks
Finds nested blocks, i.e. blocks that are used freely in the code. Rationale: Nested blocks are often leftovers from the debugging process, they confuse the reader. For example this Check finds the obsolete braces in <source> public void guessTheOutput() { int whichIsWich = 0; { int whichIsWhich = 2; } System.out.println("value = " + whichIsWhich); } </source> and debugging / refactoring leftovers such as <source> // if (conditionThatIsNotUsedAnyLonger) { System.out.println("unconditional"); } </source> A case in a switch statement does not implicitly form a block. Thus to be able to introduce local variables that have case scope it is necessary to open a nested block. This is supported, set the allowInSwitchCase property to true and include all statements of the case in the block. <source> switch (a) { case 0: // Never OK, break outside block { x = 1; } break; case 1: // Never OK, statement outside block System.out.println("Hello"); { x = 2; break; } case 1: // OK if allowInSwitchCase is true { System.out.println("Hello"); x = 2; break; } } </source> 
