# Who did Palladio write his _Four Books of Architecture_ for? 
## Who was the intended audience? 

For this project, I used Palladio's _Four Books of Architecture_ in Italian. I got my text from archive.org. https://archive.org/stream/iquattrolibridel01pall/iquattrolibridel01pall_djvu.txt

#Preparation of text

The text was then split into the four books, resulting in four texts: book1.txt, book2.txt, book3.txt, book4.text. These texts can be found in my github repository in the folder: palladio-raw-ocr.

##Problems with optical character recognition (OCR)
* junk text that may have been the result of trying to recognize images as text 
* text that was converted incorrectly

##Solution to problem: filtering
The text came with miscellaneous non-alphanumeric characters that needed to be filtered out. There were also lines that ended in hyphens, instead of a continuous string of sentences. 

I first thought that I should filter as much of the junk text as I could because tackling the latter problem. But it ended up being a lot easier if the lines that ended with hyphens were taken care of first, as there were hyphens in the text that did not end a line that also needed to be filtered out. 

###Method of connecting lines that end in hyphens using filter4.sc
-used the mkString command to connect the lines together
-used the replaceAll command to replace hyphens with a single space after it with no space
-split the text in sentences that ended in a period or question mark

###Filtering out most of the non-alphanumeric characters using filter3.sc
-used the mkString and replaceAll commands to filter out a class of non-alphanumeric characters of my choice that included ~^*%//[//]|<>)(=_-

#Embedded word vector

I decided that an embedded word vector analysis would be the best way to go about trying to gather data to answer the question that I wanted to answer since embedded word vectors would express mathematically in terms of what words were semantically related to each other. But this to be done, I would need my text to be stemmed.

##Preparing the text for stemming
With my filtered text, I was able to run it through my script that utilizes an Italian snowball stemmer that stems the text into a list of stemmed words. This script is called stemmer1.sc in my github repository. Because this script was written for an earlier portfolio review, I also needed to create a string from the list of stemmed words, so I also created a script using the mkString command. This script is called mkString.sc in my repository. 

I was then ready to use the spark notebook to begin my embedded word vector analysis. 




