Portfolio 2: 


simplewords.sc = a script that produces a string of words of a text, or tokens

* book1-words.txt, book2-words.txt, book3-words.txt, book4-words.txt

stemmer1.sc = a script that uses an italian snowball stemmer, essentially stripping each word of its suffix, resulting in a string of stemmed words

* book1-stemmed.txt, book2-stemmed.txt, book3-stemmed.txt, book4-stemmed.txt

stem2.sc = a script that can be used to align two prepared versions of a text 

1. book1-words.txt and book1-stemmed.txt => book1-words-aligned.txt and book1-stemmed-aligned.txt
2. book2-words.txt and book2-stemmed.txt => book2-words-aligned.txt and book2-stemmed-aligned.txt
3. book3-words.txt and book3-stemmed.txt => book3-words-aligned.txt and book3-stemmed-aligned.txt
4. book4-words.txt and book4-stemmed.txt => book4-words-aligned.txt and book4-stemmed-aligned.txt

Goals for Palladio's Four Books of Architecture:

Filter out the words that are considered nonsense
Filtering out "-" and connecting the lines that were separated by "-"