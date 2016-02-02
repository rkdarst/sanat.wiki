Notes about how to learn things:
* Things should be repeated often, with exponential backoff
* Multiple choice options:
 * Should present similar words, not random other words
* The stages of learning
 * Transcribe the word
 * Multiple choice: write word given similar options
 * Write word with no hints
 * Increase the delay using exponential backoff

Problems with other systems:
* Multiple choice has too different words: you can find word by eliminating other options (solution: present similar words)
* Backoff is not exponential (enough)
* More recent words should have more emphasis