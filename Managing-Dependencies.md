The DDAD library and workbench share two dependencies: [MPIR](http://mpir.org/) and [EasyLogging++](https://github.com/easylogging/easyloggingpp). MPIR is a wrapper around GMP and provides arbitrary precision integer, rational, and floating-point types. EasyLogging++ is a header-only logging library for C++. 

##### The Problem

Many languages have well-supported dependency management systems: Bower for JavaScript, npm for node.js, Maven and Gradle for Java. There is currently no standardized way to do dependency management in C++. This is due to a variety of reasons, some of which are outlined in [this](http://stackoverflow.com/questions/14263324/what-is-the-theoretical-reason-for-c-dependency-production-not-being-automated) StackOverflow post. A sampling include:

> * Implementation differences - C++ is a complicated language, and different implementations have historically varied in how well they support it (how well they can correctly handle various moderate to advanced C++ code). So there's no guarantee that a library could be built in a particular implementation.
> * Platform differences - Some platforms may not support exceptions. There are different implementations of the standard library, with various pros and cons. Unlike Java's standardized library, Windows and POSIX APIs can be quite different. The filesystem isn't even a part of Standard C++.
> * Compilation differences - Static or shared? Debug or production build? Enable optional dependencies or not? Unlike Java, which has very stable bytecode, C++'s lack of a standard ABI means that code may not link properly, even if built for the same platform by the same compiler.
> * Build system differences - Makefiles? (If so, GNU Make, or something else?) Autotools? CMake? Visual Studio project files? Something else?
> * Historical concerns - Because of C's and C++'s age, popular libraries like zlib predate build systems like Maven by quite a bit. Why should zlib switch to some hypothetical C++ build system when what it's doing works? How can a newer, higher-level library switch to some hypothetical build system if it depends on libraries like zlib?

##### Possible Solutions

Below, we discuss possible solutions to managing dependencies and give pros and cons of each approach.

1. Since MPIR and EasyLogging++ both have officially maintained GitHub repositories, we could use `git subtree` to bring the source code into our repository. Git will maintain a direct link to each repository, and updating each dependency can be accomplished with `git subtree pull`. Atlassian has an in-depth article on how to use `git subtree` [here](http://blogs.atlassian.com/2013/05/alternatives-to-git-submodule-git-subtree/).

  | Pros | Cons |
  |-----|------|
  | Makes updating dependencies easy | Requires user to compile dependencies before compiling DDAD |
  | Does not require special initialization after user clones DDAD repository | Increased learning curve: developers must be adept at git in case things go awry |
  | Cross-platform: user is responsible for compiling on their machine | | 

2. Manually take a snapshot of each dependency and copy the source into our repository. This does not involve unusual git commands and there will be no link to the original dependency repository.

  | Pros | Cons |
  |-----|------|
  | Low learning curve: anyone can copy over files | Requires user to compile dependencies before compiling DDAD |
  | Does not require special initialization after user clones DDAD repository | Updating dependencies is a manual process |
  | Cross-platform: user is responsible for compiling on their machine | Documenting dependency versions is a manual process | 

3. Manually build a snapshot of each dependency and copy the binaries into our repository. This does not involve unusual git commands and there will be no link to the original dependency repository. If the user is on supported OS's and compiler versions then they do not need to compile dependencies themselves.

  | Pros | Cons |
  |-----|------|
  | Low learning curve: anyone can copy over files | Not cross-platform: binaries are tied to specific operating systems and specific compiler versions |
  | Does not require special initialization after user clones DDAD repository | Updating dependencies is laborious: developers must compile a new snapshot for all OS and compiler version combinations we wish to support |
  | Users on supported platforms do not need to compile dependencies before compiling DDAD | Documenting dependency versions is a manual process | 

##### Our Strategy

Our strategy is to fix dependencies at a particular version and to distribute them inside our source code repository. This way, developers do not have to do anything complicated in order to compile the project. This is justified as follows:

* We wish to keep the number of dependencies low. Thus, we do not expect to be adding many more beyond MPIR and EasyLogging++.
* MPIR is a stable project that has existed for many years. Although there is active development and GitHub repository, there are not major feature changes that would significantly change the functionality as far as DDAD is concerned.
* EasyLogging++ is a single-header library, so updating this dependency is just a matter of downloading one file and copying it into the project.

What does it mean, exactly, to "distribute MPIR"? There are a number of options:

1. Take a snapshot of the source code and include it in `dependencies/mpir`. Do not distribute compiled binaries; require developers to compile them before compiling DDAD.

  |Pros | Cons |
  |-----|------|
  ||fd|

1. Compile a snapshot of the source code and include the binaries and necessary header files inside `dependencies/mpir`. Directly reference these binaries in the CMake files; developers are not required to do anything except compile DDAD source code.