# Who did Palladio write his _Four Books of Architecture_ for? 
## Who was the intended audience? 

For this project, I used Palladio's _Four Books of Architecture_ in Italian. I got my text from archive.org. https://archive.org/stream/iquattrolibridel01pall/iquattrolibridel01pall_djvu.txt

#Preparation of text

The text was then split into the four books, resulting in four texts: book1.txt, book2.txt, book3.txt, book4.text. These texts can be found in my github repository in the folder: palladio-raw-ocr.

##Problems with optical character recognition (OCR)
*junk text that may have been the result of trying to recognize images as text 
*text that was converted incorrectly

##Solution to problem: filtering
The text came with miscellaneous non-alphanumeric characters that needed to be filtered out. There were also lines that ended in hyphens, instead of a continuous string of sentences. 

I first thought that I should filter as much of the junk text as I could because tackling the latter problem. But it ended up being a lot easier if the lines that ended with hyphens were taken care of first, as there were hyphens in the text that did not end a line that also needed to be filtered out. 

###Method of connecting lines that end in hyphens using filter4.sc
-used the mkstring command to connect the lines together
-used the replaceAll command to replace hyphens with a single space after it with no space
-split the text in sentences that ended in a period or question mark



