Notes about how to learn things:
* Things should be repeated often, with exponential backoff
* Multiple choice options:
 * Should present similar words, not random other words
* The stages of learning
 * Transcribe the word
 * Multiple choice with random words you already know.
 * Multiple choice: options have similar spelling (using ngrams).  Number of options specifies difficulty.
 * Write word with no hints
 * Increase the delay using exponential backoff
* If you get a word wrong, backoff the backoff.  Don't go from "type the word" to "easy multiple choice" immediately, that is too easy.  Give another chance to write it, without hints.  Then go to multiple choice with ngrams, then multiple choice, then ngrams.

Problems with other systems:
* Multiple choice has too different words: you can find word by eliminating other options (solution: present similar words)
* Backoff is not exponential (enough)
* More recent words should have more emphasis
* There is a concept of "needs review" and not, but not an ordering of words by order of importance.  So, you have to wait until it comes "up for review" to get a focus on the word again.  And that is usually too late.
* Don't use the same word twice in a row
* If you know e.g. multiple choice, don't keep asking that - switch to writing (generalize for easier->harder learning progression)