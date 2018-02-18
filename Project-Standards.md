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

## Repository Management Policy
### Commit Messages
Commit messages should consist of 3 parts, separated by underscore "_" and follow the conventions below:
* First part should contain the corresponding task number. E.g _BE-101, MB-102, UI-103_.
* Second part should contain the short item description. E.g _Login Service Implementation_.
* Third part should contain the actual work done in a few words (no more than 8). E.g _"login panel implementation has been completed"_. 

Sample commit message: _BE-101_Login Service Implementation_login panel implementation has been completed_.

### Working with branches
* Each contributor will be working on the same repository. No additional fork is needed.
* **Master** branch will be the only source for release and deployment. 
* Before starting implementation of a new feature or a bug fix, first a new remote branch should be created from the **master** branch in the main repository. Branch names should be short yet self-explanatory, and should start by an appropriate prefix value like **feature** or **bugfix**. E.g _feature/login_service_implementation_, _bugfix/login_redirection_error_. 

### Creating a pull request
* Pull requests are used to notify repository owners about changes you've applied on your branch. 
* **Master** branch is the upstream branch in which all code changes should be gathered. No direct push is allowed to the **master** branch. Only way to update master branch is by creating pull requests. 
* By creating a pull request, you ask for permission to merge your changes in a custom branch to the **master** branch. 
* Following the PR creation, PR owner can ask repository owners for PR review (see [pull request reviews](https://help.github.com/articles/about-pull-request-reviews/)). 
* Other contributors can review your proposed changes, add review comments, contribute to the pull request discussion, and even add commits to the pull request.
* All pull requests should be reviewed and approved by at least 1 repository owner (excluding the PR owner). 
* Conflicts available in a pull request should be resolved by its owner.
* Pull requests should pass all the integration tests before merging.
* Once the reviews are completed and the **PR is approved by a reviewer**, it is ready to be merged to the **master** branch. Any contributor can complete the merge.

