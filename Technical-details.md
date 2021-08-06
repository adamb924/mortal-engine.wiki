## Text Encoding
Use UTF-8... [everywhere](http://utf8everywhere.org/). Other encodings might work, but I wouldn't risk it.

## XML Namespaces
There are three XML namespaces:
* `https://www.adambaker.org/mortal-engine` for [[morphology files]] (and [[writing system files|Tag: writing systems]]).
* `https://www.adambaker.org/mortal-engine/stems` for [[stem files|Tag: stems]].
* `https://www.adambaker.org/mortal-engine/tests` for [[test files]].

Dirty secret: Mortal Engine doesn't even look at the namespace. They're actually just there to help with XSD validation.

## XML Validation
It is well worth figuring out how to tell Visual Studio where the XSD files are, because it will then give you validation as you type, and autocomplete. There are different ways you can do it. The quick-and-dirty way would just to put the files in the [schemata](https://github.com/adamb924/mortal-engine/tree/main/schemata) folder in the same folder you have your files.

Mortal Engine doesn't actually validate your input files when it reads them. You should do that beforehand—continuously, automatically, as Visual Studio Code will do for you. If your files don't validate correctly against the relevant XSDs, the program's behavior is undefined.

## Qt Version
I've been developing this on Qt 5.15.1. If you have Qt 6, I don't think there will be any major incompatibilities, though perhaps they have moved some headers around, or renamed them.