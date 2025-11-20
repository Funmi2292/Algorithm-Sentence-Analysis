Algorithm: Sentence Analysis

Initialize counters

LENGTH ← 0

WORDS ← 1

VOWELS ← 0

Read a character CH

While CH is not . do:

LENGTH ← LENGTH + 1

If CH is a vowel (a, e, i, o, u, A, E, I, O, U) then
→ VOWELS ← VOWELS + 1

If CH = ' ' then
→ WORDS ← WORDS + 1

Read the next character CH

Stop when CH = '.'

Display:

"Length of the sentence = ", LENGTH

"Number of words = ", WORDS

"Number of vowels = ", VOWELS