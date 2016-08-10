This document is a work in progress describing key parts of the LanguageAnalyzer system.

Written by Jason Stockwell.


# Goals of LanguageAnalyzer

The general goal is to extract information from text, including meaning, connotation, and grammatical properties. This information could be used to create accurate translations to a new language, extract abstract information, or help a student improve their language skills.

I know very little about Linguistics outside of a basic understanding of the general approach to the Unification theory of Grammar. If I am reinventing concepts, that is just fine as this document is intended to start from first principles anyways, but if certain concepts have names already, please let me know so I can add them to this document.


# Fundamental Components

Here are introduced definitions and concepts useful in discussing higher level aspects of the theoretical systems behind LanguageAnalyzer.

Some concepts are taken from mathematics and physics in order to form an exact logical system to work with.

By using a well defined logical system we can approach language exactly and mitigate the need to develop new methods for each "irregular" part of language. Using the logical system we can normalize many different systems to work with the basic system. This is important for supporting a wide variety of languages which may have unique aspects.

The meaning of sentences must be worked with objectively in order to allow for translation between languages which approach reality differently. This would include things like identifying the subjects, direct objects, etc.

## Text States

A "text state" is essentially the "text" itself. "A man" can be thought of as a state, and it is not equal to the state "The man". For the purposes of completeness, "A man" is also different from "a man" due to the capitalization of "A". Similarly, the two states "A man." and "A man" are different due to the punctuation.

Thus two texts are identical if and only if their string of characters are the same length and each character in order is identical, otherwise they are different.

This allows us to work generally with the concepts of capitalization and punctuation and not approach them with entirely different logics than with "words". Similar methods may be used to approach things like emphasis, tone, and other subtleties usually found in spoken language, but this document is strictly for written text.

Within this document, the word "state" will imply "text state" unless otherwise qualified.

## Text Transformation

A text state may be transformed into another different state by inserting additional text or removing text. These two fundamental transformations can be combined to form more complex transformations like replacing text or changing orders.

## Properties of a State

States may have certain properties which are useful to our logic. The different meanings of a state can be thought of as properties. The meaning of two different states may be identical.

We can also have grammatical properties. A state may be a "grammatically correct full sentence", or a sentence fragment with certain other properties.

These properties are what the logic of the system will be built around.

There are also other properties of a state which aren't exactly meanings. "the house down the road" and "Massachusetts" are both physical locations, though they are not identical. They are also both nouns. We can form the two sentences "I went to the house down the road" and "I went to Massachusetts" by appending the locations to "I went to". By categorizing states by properties such as these, we can form useful hierarchies which allow us to set rules for large numbers of things at once.

## Meaning and Connotation

Meaning is the essence of a text. It's what makes language useful. Between two people communicating, the meaning is hopefully objective to some degree, allowing information to be passed between their unique inner systems. I may like the color blue while you hate it, but when I say "blue" we both know what is implied by the symbol.

Within the realm of meaning there can be subtler or grosser aspects. A connotation is a subtle meaning which augments a more general one. For example, "I am hungry" means the speaker has hunger, while "I am very hungry" means they have more hunger that the first, and "I am extremely hungry" even more so. In all three examples the speaker has hunger, but the all differ in their intensity. The connotation of "extremely" is greater than "very".

Distinguishing between the more general "meaning" and the subtler "connotation" will be important for certain reasons. For instance, with a language translator a user may want to convey that they are hungry. Allowing the user to express that level of hunger with a range of intensities would be desirable, even if the user only input "I am hungry." The translator should give the user the option to qualify their hunger and give a detailed description of what those qualifiers connote.

## Symmetry of Meaning.

A natural language is a system of abstract symbols that can be combined is specific ways in order to convey a somewhat objective meaning.

A text state can have many possible interpretations and so meanings. If one takes one of these specific meanings, there are possible transformations and permutations of that state do not change the meaning. For one of these transformations, we can say that the meaning of the text is symmetric under the transformation.

For example take the text:

"The man was given a stone."

We can reword this to:

"A stone was given to the man."

These two sentences essentially mean exactly the same thing. Perhaps there is a subtle difference between the states which is magnified in spoken language, for example that the second may emphasize the "stone" by putting it first, but this subtlety of meaning is purposefully outside of the scope of this document. There is no real objective difference of meaning or connotation between the two states, so the states have symmetric meanings under transformations which bring one to the other.

In terms of a language translator, both sentences should be interpreted the same way. Just because one is active and the other is passive does not mean the translation should follow this because the connotation of active and passive may be distinct in the target language. Furthermore, translating into English, the user should be able to choose between these two sentences, perhaps to rhyme words in a poem or for whatever reason.

## Grammar of a State

A text state is not necessarily meaningful. It may be a random collection of words like "book fan onion run". The grammatical properties of a state are thus important. A noun has different grammatical properties than a verb, etc. These properties allow us to construct complex syntax, which have their own meanings, and so on and so forth.

## Symmetry of Grammar

Like meaning, we can transform states and still maintain grammatical properties. Grammatical properties are useful in determining whether a text is grammatically correct or not, and also in determining meaning. In fact, properties of grammar and meaning are of the same order within the system built around symmetry. A syntax is identified via grammatical patterns, and that syntax has a meaning.

## Significance of Symmetry under Transformation

Within mathematics and physics, symmetry implies the existence of rules or laws. These rules can be used to look at problems from different perspectives, and lets one work with new abstract concepts.

Similarly, the symmetry of the properties of a text state under certain transformations implies more general patterns which one can use. If two different states have properties which are identical, we can create more general rules. This is extremely important when dealing with language because there may be millions of words and syntax, so by grouping them up into categories we can be more efficient and apply rules to large groups at once.

Furthermore, this can help with editing the databases which hold the properties of a language. A user can start with a sentence with known properties, transform it, and enter the properties of the new state. It is very useful to know what properties have changed and what did not. Software can then logically determine with the help of the user how to add this abstract information to the existing database in the most general way possible.

For instance, if we have "I went to the store", and know that it is a grammatically correct full sentence, we can change it to "I went to the park". If the database already knows that "store" is a noun, it may ask if "park" is a noun. The user will say yes, and the new unknown word will have information automatically added to it. The software could even create a list of example sentences using "park" and ask which make sense in order to determine if it is a noun without needing the user to know what "noun" means.

Using the same example, the software could then insert a different noun into the pattern, yielding perhaps "I went to the philosophy". The user would say "that doesn't make sense" and the software could then utilize the properties of philosophy to systematically determine what categories apply and which do not. Thus, by using symmetry we can systematically extract useful abstract information applicable to the language systems via questions to someone who knows nothing about linguistics but is merely a competent speaker.


#Examples of Analysis

Here we will go through analyses of sample English text states. We will start with an empty language database and build up elements as we go. For now we will ignore prefixes/suffixes/conjugations, capitalization and punctuation.

## Starting from the basics

Firstly, analysis will start by breaking the text into words, and inputting their possible properties. Let us take the text:

    the elf falls

Because we started with an empty database, the system will ask for a property of each word. First is "the", which we will say is an "article". Then for "elf" we can it is a "noun". Lastly we will enter the property "verb" for "falls". These properties are obviously quite general, but they are nonetheless factual.

Next, we can give some properties to word combinations, or rather grammatical syntaxes. All of these word combinations will be _in order_ for the sake of simplicity, and will not be altered by their surroundings. We can somehow select "the" and "elf", and choose to add a property to that combination, which we will call a "noun phrase". Then we can select the new grammatical property "noun phrase" and "falls" as a new combination, and give it the property of "clause".

So far, these word properties and grammatical properties are correct, but still very general. Now we will transform the state to:

    an elf falls

Immediately, the system will not recognize "an". Because "an" has no properties yet, or rather no restrictions in its use, it can go through the database and find potential properties. It knows that an "article" and a "noun" can combine to form a "noun phrase", so it can suggest the property of "article" for potential confirmation. "an" is indeed an article and so we can confirm. The system could then ask if the text "an elf" is a noun phrase, which we can also confirm.














