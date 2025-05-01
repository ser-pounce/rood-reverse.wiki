# About decompilation

Decompilation is the process of reconstructing the original source code of a program by analyzing binary machine code and data, and is part of a broader process known as [reverse engineering](https://en.wikipedia.org/wiki/Reverse_engineering#Software).

## Why decompile a video game?

The primary motivation for decompilation, at least for this project, is to facilitate porting to other platforms (aka "interoperability"). Games can of course be played with an emulator, which can offer a variety of improvements over the original hardware such as improved resolution, framerates, color precision and more, but a full decompilation is currently the only method that can overcome _all_ of the limitations of the original hardware while remaining faithful to the original implementation.

## Byte-matching decompilation

The gold standard in video game decompilation is known as byte-matching decompilation. A slightly easier method of decompilation involves approximating the behavior of a video game by analyzing its binary code, but not necessarily reaching a guarantee that the resulting source code is completely accurate. Byte-matching decompilation on the other hand is an attempt to derive source code that can be recompiled with the same tools originally used during development, and produces binary code identical to the original release. Not only does this provide an iron-clad guarantee that the source code is as accurate as possible, but it also makes it easier to make modifications that will still work with the original hardware if desired.

# PlayStation 1 Executable Decompilation

Decompiling a PS1 executable is an iterative process that requires guesswork, trial and error, and some luck. The decompilation pipeline is split into X major tasks.

## Splitting the executable file

The first step in decompilation is determining the structure of the executable. Generally speaking, executables contain regions of executable machine code, data to use during operations, and metadata about the executable itself. While not strictly necessary, splitting these regions before attempting to determine any further structure or responsibilities makes the subsequent steps far more manageable.

PS1 executables, at least those for Vagrant Story, are flat binary files with a PS1-specific header and no symbols, relocations, or other metadata. This somewhat complicates the splitting process as the only information available when approaching a new file is the entry point.

While it's possible to perform splitting manually with custom code, [Splat](https://github.com/ethteck/splat) is a general-purpose, videogame-oriented binary splitter with a superb feature set for assisting binary splitting.