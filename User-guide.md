## Installation
Currently only Linux is supported. You need KDevelop and Clang.
- [How to build KDevelop](https://techbase.kde.org/Projects/KDevelop4/HowToCompile). A bit outdated. You need current version (from git master) of both KDevelop and KDevPlatform. You can also use other sources (like live ebuild from kde overlay on Gentoo Linux - very easy approach)
- Clang 3.6. Try to get it from Your distribution (including "devel" package). If not possible - [here](http://clang.llvm.org/get_started.html) is some getting started document.
- Build this plugin. It is forked from kdev-clang plugin (language support based on Clang) so In general proceed instructions for kdev-clang. General approach from first point seems good. [Other stuff](http://milianw.de/blog/katekdevelop-sprint-2014-let-there-be-clang).

It also requires other libraries which are dependencies of the above.

## Use
There are two families of refactorings available:
- Range based
- Point based

List of available refactorings is populated in context menu when You right click somewhere in code.

### Population algorithm
- If some code is selected then we are looking for range based refactoring possibilities for selected range
- If not then we are looking for point based refactoring possibilities in place of Your click.

## Range based refactorings
* Extract variable
* Extract function

Take the lowest AST node for expression containing selection. You have to provide name for new entity. Expression will be extracted and placed above Your code. (as new variable one line above or new function above function containing selected expression)

## Point based refactorings
* Rename (variable or field)
* Change signature (rename, add new parameters, remove existing, change order)
 - Changes every declaration of selected function and it's uses.
 - If new parameters are introduced, existing calls will require further actions.
* Encapsulate field (replace direct uses of field by calls to newly generated accessor/mutator)
 - May choose to generate mutator.
 - Default body of accessor and mutator can be adjusted.
 - Definitions are placed in a class with specified visibility (default: `public`).
 - Visibility of field is changed to `private`.
 - Uses of field are replaced by calls to generated functions.
* Instance to static (non virtual method)
 - Existing method is changed to `static`.
 - cv-qualifiers are removed.
 - If function implementation uses (explicitly or implicitly) `this` pointer, new argument is introduced to replace uses of `this`. (detection may fail if function body is not available at early stage, in such case safe default is to introduce new argument and notify after end if it was really required, Change Signature refactoring can fix that).
 - Type of introduced argument is inferred from type of `this` pointer.
 - Uses of method are changed accordingly to provide explicitly new `this` argument.
* Move (static method to another class)
 - Existing declaration is turned into friend declaration.
 - Declaration is moved to target class.
 - Definition is translated to enable referring to internals of "old" class from "new" method (use qualifiers explicitly to preserve references to "old" class) (may fail if declaration of static method is a definition - it is inherent limitation - unable to translate code which is going to be removed).
 - Uses of method are also translated to refer to its new location.
 - Code may require manual fix - method declaration in "new" class must be known before friend declaration. It may be necessary to include definition of "new" class.

## Limitations and issues
- Only CMake projects are supported (possible solution: [Bear](https://github.com/rizsotto/Bear), but not a common package on Linux distro...)
- Only one project at a time is supported (this limitation is going to be removed, work is going on ComposedCompilationDatabase branch)
- It is very slow. It's inherent limitation of taken approach. It runs like compiler on every translation unit thus it's time is comparable to compilation time. One of biggest issues with this approach...
- It screams about missing `stddef.h` (or similar) files. It's likely that CompilationDatabase contains directives for GCC compiler which has these headers in other place. It should be possible to workaround this issue in ComposedCompilationDatabase (injecting additional include path generated for Clang).