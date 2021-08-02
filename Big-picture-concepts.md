# Morphology
“Morphology” means the same thing that it does in lingustics. It's a system that maps between morphological structure and phonological or orthographic forms.

In Mortal Engine, every morphology consists of one or more morphological models.

# Model
Many (all?) languages have different morphological systems for nouns, verbs, numbers, etc. In Mortal Engine, you represent this by having different models for different categories. You'll have one model for nouns, another model for verbs, and so forth.

# Writing System
A writing system is just a way to represent the language. It could be orthographic, or IPA, or anything you like. 

One of the neat things you can do with Mortal Engine is transduce between writing systems easily. You could use it to convert a text from one orthography to another, or from orthography to phonetic transcription, or from phonetic transcription to orthography.

# Parsing
A parsing in Mortal Engine is just a string of morphemes. These are always written like this: `[Stem][Plural][Accusative]`