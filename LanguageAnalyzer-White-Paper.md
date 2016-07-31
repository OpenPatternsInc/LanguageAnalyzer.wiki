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

This allows us to work generally with the concepts of capitalization and punctuation and not approach them with entirely different logics than with "words". Similar methods may be used to approach things like emphasis, tone, and other subtleties usually found in spoken language, but this document is strictly for written text.

Within this document, the word "state" will imply "text state" unless otherwise qualified.

## Text Transformation

A text state may be transformed into another different state by inserting additional text or removing text. These two fundamental transformations can be combined to form more complex transformations like replacing text or changing orders.

## Meaning and Connotation

Meaning is the essence of a text. It's what makes language useful. Between two people communicating, the meaning is hopefully objective to some degree, allowing information to be passed between their unique inner systems. I may like the color blue while you hate it, but when I say "blue" we both know what is implied by the symbol.

Within the realm of meaning there can be subtler or grosser aspects. A connotation is a subtle meaning which augments a more general one. For example, "I am hungry" means the speaker has hunger, while "I am very hungry" means they have more hunger that the first, and "I am extremely hungry" even more so. In all three examples the speaker has hunger, but the all differ in their intensity. The connotation of "extremely" is greater than "very".

Distinguishing between the more general "meaning" and the subtler "connotation" will be important for certain reasons. For instance, with a language translator a user may want to convey that they are hungry. Allowing the user to express that level of hunger with a range of intensities would be desirable, even if the user only input "I am hungry." The translator should give the user the option to qualify their hunger and give a detailed description of what those qualifiers connote.

Exact meaning, which includes even subtle connotations, is a significant property of a state, and is what some logic of LangugeAnalyzer will be built around.

## Symmetry of Meaning.

A natural language is a system of abstract symbols that can be combined is specific ways in order to convey a somewhat objective meaning.

A text state can have many possible interpretations and so meanings. If one takes one of these specific meanings, there are possible transformations and permutations of that state do not change the meaning. For one of these transformations, we can say that the meaning of the text is symmetric under the transformation.

For example take the text:

"The man was given a stone."

We can reword this to:

"A stone was given to the man."

These two sentences essentially mean exactly the same thing. Perhaps there is a subtle difference between the states which is magnified in spoken language, for example that the second may emphasize the "stone" by putting it first, but this subtlety of meaning is purposefully outside of the scope of this document. There is no real objective difference of meaning or connotation between the two states, so the states have symmetric meanings under transformations which bring one to the other.

In terms of a language translator, both sentences should be interpreted the same way. Just because one is active and the other is passive does not mean the translation should follow this because the connotation of active and passive may be distinct in the target language. Furthermore, translating into English, the user should be able to choose between these two sentences, perhaps to rhyme words in a poem or for whatever reason.

There may be symm










