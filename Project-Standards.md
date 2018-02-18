## Code Conventions
[Java Code Convention document by Oracle](http://www.oracle.com/technetwork/java/codeconventions-150003.pdf) is used as a base.
1. Files
   1. Lines in a file should not exceed 2000 lines.
   2. Line length must not exceed 80 characters.
   3. First letter of words in a file name must be uppercase, other letters must be lowercase. `'e.g. HeaderController.java'`
2. Comments
   1. Implementation comments must be written using `/*...*/`.
   2. Documentation comments must be written using `/**...*/`.
   3. Documentation comments must include parameters description if present in the method. `{@link package.class#member label}`.
   3. Documentation comments must include the link of the mentioned object (class or variable).
3. Code Formatting
   1. Four spaces should be used as the unit of indentation.
   2. Each line should contain at most one statement.
   3. One declaration per line is recommended.
   4. Put declarations only at the beginning of blocks.
   5. Methods are separated by a blank line.
   6. Two blank lines should always be used in the following circumstances:
      * Between sections of a source file
      * Between class and interface definitions
   7. One blank line should always be used in the following circumstances:
      * Between methods
      * Between the local variables in a method and its first statement
      * Before a block
4. Naming Conventions:
   1. Constant variable names must be all uppercase and divided by '_' `e.g. TIMEOUT_DURATION `.
   2. Constant variables must be at the top of the class block.
   3. Methods should be verbs `e.g. processUserList()`.
   4. Variables must start with a lowercase first letter and internal words start with capital letters `e.g. userName`.
   5. One-character variable names should be avoided except for temporary “throwaway” variables `e.g. variables used for 'for' statements`.

> A block is any code surrounded by curly braces “{” and “}”.

> Implementation comments are mean for commenting out code or for comments about the particular implementation. Doc comments are meant to describe the specification of the code.

> Code can be formatted by using the default format mechanism (Ctrl + Alt + L) of the editors based on IntelliJ.

> Lint tools provided by the editor must be used before any release to create better builds with more standardized code!

## Issue Management Policy 
Issue management policy goes here.
* Each development task (issue) will have a unique identifier value. For example, a backend implementation task can have id _BE-101_. T