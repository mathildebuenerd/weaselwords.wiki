## General idea
The basis of the idea is to search for differents words or expressions that I judge to be potentially ambiguous. These "potentially ambiguous" judgment relies on rather-objective criterias such as numerically vague expressions or use of conditional; but also on more subjective criterias such as repetition or use of the lexical field of Apocalypse.

Here is some non-exhaustive categories of words or expressions I am looking for.

### Hazardous words
+ Numerically vague expressions.
Examples : some, many, most, several, a lots of...
+ Adverbs that weaken.
Examples : probably, certainly...

### Figures of speech
+ Repetition.
Examples : There is many, many proofs of...
+ Use of passive voice.
Example : it is known, it is said...
+ Use of conditional.
Example : it may have...

### Equivocal lexical fields
+ Lexical field of Apocalypse.
Example : chaos, crisis, migration wave, disastrous effects...
+ Lexical field of Good and Evil.
Example : great, fantastic / immoral, odious, sinful...
+ Lexical field of truth.
Example : true, wrong, truly...


## How does it works now
For now the project works with pure javascript and the analysis is only based on a research for specific words stored in a list. These words are taken from the categories listed above.

## How it could be improved
At the beginning or the project I planned to use RiTa.js to perform the text analysis, but finally I decided to focus more on the meaning of the words than on a super-accurate grammatical analysis. I made this decision for both practical and conceptual reasons. 

After all, the project is quite stuck because of the slow speed of the script, on long web pages it can take few seconds to scan the whole page. So for now the idea is to find a way to optimize the process in such a way as to permit the script to look for more words.