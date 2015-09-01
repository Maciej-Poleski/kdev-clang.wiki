# Design

## Glue to existing code
`KDevRefactorings` is a class used as "glue code" between Plugin API (`ClangSupport`) and (optional) refactorings. It comes in two versions with the same interface:
- Disabled - used when Refactorings cannot be build (because of wrong Clang version or non-unix platform)
- Enabled

Enabled `KDevRefactorings` contains:
- `fillContextMenu` - hook used to inject refactoring actions into context menu of kdev-clang plugin
- `RefactoringContext` - described in detail below. Provides important functionality to be used by implementation of refactorings. 
- `RefactoringManager` - described in detail below. Basically its task is to decide which refactoring actions are applicable "here" when context menu is requested.

### RefactoringManager
Its interface is very simple. Contains `fillContextMenu` function which is invoked from `KDevRefactorings`s `fillContextMenu`. Its task is to schedule simple discovery and leave placeholders in context menu to be filled with refactorings when list will be ready.

### RefactoringContext
Primary environment for all operations involving Clang. It is used virtually in two cases:

1. To run some action over single file (translation file) - used mainly by `RefactoringManager`, but also for refactorings which know in advance on which file (only one) action is to be run.
2. To run some action over all files in project(s) (all translation units including even generated sources like `moc` files in Qt). Used mainly by implementation of refactoring tool.

Current implementation chose approach of using `clang::tooling::RefactoringTool` as an "action runner" (which is not necessary "the one way" to do that). It means that `RefactoringContext` has to manage a `RefactoringTool` (which is exposed by interface) for use by implementations. More details on `RefactoringTool` below (internals).

`RefactoringContext` provide a few (important) convenience methods. The most important of them are `schedule*` which are used to invoke refactoring action on background and wait for result (with GUI blocked by modal dialog, but not freezed). It is a big TODO to enable interruption of this process (which may be very long). There are also methods providing basic communication with user (reporting error/information). 

## Internals

The idea is to use Clang to get AST for source code, decide on changes which are required, translate them to KDevelop form (`DocumentChangeSet`) and commit them.

It follows well advertised approach of building `RefactoringTool` and running `FrontendAction` over AST. (and that's the first mistake...). But lets start from the beginning.

We want to build `RefactoringTool`. What do we need?
- CompilationDatabase
 - When opened project is (re)configured we get new `compile_commands.json` file.
 - We use this file to build CompilationDatabase. Clang provides something like `CompilationDatabase giveMeNewCompilationDatabase(string pathToBuildDir)`
- List of Translation Units we want our `FrontendAction` be run on.
 - For `RefactoringManager` (described below) and simple "local" refactorings we want our action be run on single file
 - For "fully fledged" refactorings we take list of files from generated `CompilationDatabase`. All of them.
- Cache
 - RefactoringTool will create default `FileManager`. We cannot change that.
 - But we still have some files opened in editor and unsaved changes in them.
 - We take all opened files and `mapVirtualFile` on created `RefactoringTool`.
 - Every time something is changed in any opened document we consider cache as _dirty_ and have to rebuild `RefactoringTool` (because there is no way to remove mapped file)


# How does it work
## What happens when You right click?
The first step is to decide what can be done "here". There is one special AST Visitor implemented manually just for this task. When You right click, we have information in which file (document) click occurred. We check in order:

1. If this file is a main file for some TU in our `CompilationDatabase`. In such case, we will invoke Visitor just on this file.
2. If not, try to find buddy. Basically when You right click in header file - it is not main file for any TU. But it is very common to have header file and source file for some class. We try to pick appropriate source file for given header file and proceed as above.
3. If both of above tries failed, we fallback to run Visitor over all TUs in `CompilationDatabase`. (if You have to wait extremely long after right click, it is likely that this is the case)

Visitor looks for some specific AST nodes and if:

- We have AST node of interesting type
- And its location in source code is "compatible" with location of right click (or range)

special code is invoked to create selected instances of `Refactoring` implementations and send them to `ContextMenuMutator` which task is to embed these refactorings in already opened context menu.

## What is `Refactoring` 

# What can be improved
