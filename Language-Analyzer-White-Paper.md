This document is a work in progress describing key parts of the LanguageAnalyzer system.

Written by Jason Stockwell.


# Goals of LanguageAnalyzer

The general goal is to extract information from text, including meaning, connotation, and grammatical properties. This information could be used to create accurate translations to a new language, extract abstract information, or help a student improve their language skills.

I know very little about Linguistics outside of a basic understanding of the general approach to the Unification theory of Grammar. If I am reinventing concepts, that is just fine as this document is intended to start from first principles anyways, but if certain concepts have names already, please let me know so I can add them to this document.


# Fundamental Components

Here are introduced definitions and concepts useful in discussing higher level aspects of the theoretical systems behind LanguageAnalyzer.

Some concepts are taken from mathematics and physics in order to form an exact logical system to work with.

## Text States

A "text state" is essentially the "text" itself. "A man" can be thought of as a state, and it is not equal to the state "The man". For the purposes of completeness, "A man" is also different from "a man" due to the capitalization of "A". Similarly, the two states "A man." and "A man" are different due to the punctuation.

Thus two texts are identical if and only if their string of characters are the same length and each character in order is identical, otherwise they are different.

This allows us to work generally with the concepts of capitalization and punctuation and not approach them with entirely different logics than with "words".

Within this document, the word "state" will imply "text state" unless otherwise qualified.

## Text Transformation

A text state may be transformed into another different state by inserting additional text or removing text. These two fundamental transformations can be combined to form more complex transformations like replacing text or changing orders.

## Symmetry

A natural language is a system of abstract symbols that can be combined is specific ways in order to convey a meaning.

A written text can have many meanings. If one takes one of these meanings, there are possible transformations and permutations of that text do not change the meaning. For one of these transformations, we can say that the meaning of the text is symmetric under the transformation.