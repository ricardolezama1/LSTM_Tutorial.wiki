Welcome to the LSTM_Tutorial wiki!


Below is a feature matrix illustrating syntactic transformations in the context of linguistic features, akin to conventional linear algebra matrices:

Feature Matrix:

| Sentence | Lexical Categories (Features) | Transformation |
|----------|-------------------------------|-----------------|
| The cat is on the mat. | [Det, Noun, Verb, Prep, Det, Noun] | Original Sentence |
| The cat is lying on the mat. | [Det, Noun, Verb, Verb, Prep, Det, Noun] | Substitution: "lying" instead of "on" |
| A dog sleeps on the sofa. | [Det, Noun, Verb, Prep, Det, Noun] | Generalization: "dog" instead of "cat" |
| The dogs are sleeping on the sofa. | [Det, PluralNoun, Verb, GerundVerb, Prep, Det, Noun] | Pluralization: "dogs" and gerund form of "sleep" |
| Cats like fish. | [PluralNoun, Verb, Noun] | Simplification: Removing a determiner ("the") |
| Fish are liked by cats. | [PluralNoun, Verb, Verb, Prep, PluralNoun] | Passive