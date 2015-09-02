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
`Refactoring` is a base class for all refactoring tools implementations. Current design is very simple. Implementation has to provide two methods:

1. `QString name() const` - returns human readable name of refactoring. Displayed to user in context menu.
2. `llvm::ErrorOr<clang::tooling::Replacements> invoke(RefactoringContext *ctx)` - implementation of refactoring. `RefactoringContext` is passed in `ctx` parameter - ready to be used by implementation. Task of this method is to prepare `Replacements` and return them (or error). In most cases implementation will create some `FrontendActionFactory` and pass it to `run` method of `RefactoringTool` instance obtained using `RefactoringContext`.

Two commonly used ways to get `FrontendActionFactory` is to:

1. Manually create `RecursiveASTVisitor` instance (CRTP) and a few boxes for it and wrap it using `newFrontendActionFactory`.
2. Use AST Matchers. Create `MatchFinder`, feed it with appropriate matchers and callbacks and wrap it using `newFrontendActionFactory(&finder_instance)`.

Implementation of `invoke` method must take care of variety of task including:

- obtaining additional information from user (if necessary)
- handling errors (like inappropriate input from user)
- handling cancel (user was unable to provide necessary information for the process)
- schedule refactoring
- return result

To simplify implementation, `Refactoring` class provides a few helper methods:

- `cancelledResult` - if user canceled, something must be returned. Quite reasonable object can be obtained using this method and returned as a result.
- `newBusyDialog` - creates modal dialog showing information to the user: "refactoring is in progress"
- `uiLockerCallback` - creates callback for `schedule*` method (from `RefactoringContext`). Callback will store result of refactoring in given object and close given dialog (created using `newBusyDialog`)

It is much simpler to use `RefactoringContext` `schedule*` instead of two above methods directly:

- `schedule(task, callback)` - applies initialized `RefactoringTool` on `task` in background and applies result on `callback` in foreground when `task` finishes.
- `scheduleOnSingleFile(task, filename, callback)` - as above but `RefactoringTool` will run action over only one file - `filename`
- **`scheduleRefactoring(task)`** - convenience method on top of `schedule` (and also `newBusyDialog` and `uiLockerCallback` from `Refactoring`). Creates modal dialog to block GUI, (`uiLocker = Refactoring::newBusyDialog()`), `Replacements` instance (`result`), `schedule`s `task` with callback `uiLockerCallback(uiLocker, result)`, blocks (GUI) on `uiLocker`. Callback breaks lock after `task` finish. Function returns `result`. `task`s result type must be convertible to `Replacements`. Its result is stored in `result` and returned by this method. **This is the most important method from `RefactoringContext`.** Almost all refactoring implementations want to invoke this method. Common usage looks like this:
```c++
Replacements invoke(RefactoringContext *ctx) {
   // ...
   return ctx->scheduleRefactoring([](RefactoringTool &tool) { /* use tool here and return Replacements */ });
}
```
- `scheduleRefactoringWithError(task)` - as above but `task` may return error (`ErrorOr<Replacements>`). So this function can too. Solid function traits could merge these functions...

In fact big piece of architecture exists only to enable convenient use of `RefactoringTool` as in above example. 

# What can be improved
