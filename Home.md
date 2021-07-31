# Introduction
Mortal Engine is a morphological engine, which allows you to create morphological models of languages, so that you can test the model, use it for spellchecking, transduce between different writing systems, etc. It is available both as a library and as a command line utility. All of the inputs to the program are in XML, and an effort has been made to make the format intuitive.

# Developer stuff

## License
Mortal Engine is released under the GNU General Public License v3.0.

## Building
Mortal Engine's only dependency is [Qt](https://www.qt.io/), which you can download for free, and use under the LGPL license.

I have developed and tested Mortal Engine on Windows, but I don't know of any reason it wouldn't work on other systems.

With Qt installed, it can be built with these commands:

```
qmake -config release
mingw32-make
```

For Linux-like systems, change `mingw32-make` to `make`.

# Background & Name
My initial interest was in creating a spellchecking system for an agglutinative language. [Hunspell](http://hunspell.github.io/) is great, but it limits you to two suffixes. So initially the goal was to create a full model that could be compiled into something Hunspell-compatible; it was going to be called Meta-Hunspell. As one would expect, however, I quickly thought of more interesting things to do with a morphological engine, and I've never come back to the Meta-Hunspell idea. I was just about to rename the project “Morphological Engine,” when the Bard provided a little inspiration for the current, more colorful name. Also, it can be a bit of a killer to use.