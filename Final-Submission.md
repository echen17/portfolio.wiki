# Who did Palladio write his _Four Books of Architecture_ for?  
## Who was his intended audience? 

For this project, I used Palladio's _Four Books of Architecture_ in Italian. I got my text from archive.org.  https://archive.org/stream/iquattrolibridel01pall/iquattrolibridel01pall_djvu.txt   

##Preparation of text   

The text was split into the four books, resulting in four texts: book1.txt, book2.txt, book3.txt, book4.text. These texts can be found in my github repository in the folder: palladio-raw-ocr.   

##Problems with optical character recognition (OCR)   
* junk text that may have been the result of trying to recognize images as text   
* text that was converted incorrectly  

##Solution to problem: filtering   
The text came with miscellaneous non-alphanumeric characters that needed to be filtered out. There were also lines that ended in hyphens, instead of a continuous string of sentences.    

I first thought that I should filter as much of the junk text as I could because tackling the latter problem. But it ended up being a lot easier if the lines that ended with hyphens were taken care of first, as there were hyphens in the text that did not end a line that also needed to be filtered out.   

###Method of connecting lines that end in hyphens using filter4.sc   
* used the mkString command to connect the lines together   
* used the replaceAll command to replace hyphens with a single space after it with no space   
* split the text in sentences that ended in a period or question mark   

###Filtering out most of the non-alphanumeric characters using filter3.sc   
* used the mkString and replaceAll commands to filter out a class of non-alphanumeric characters of my choice that included ~^*%//[//]|<>)(=_-      

The filtered text can be found in my github repository: book1.1.txt, book2.1.txt, book3.1.txt, and book4.1.txt.    

##Embedded word vector    

I decided that an embedded word vector analysis would be the best way to go about trying to gather data to answer the question that I wanted to answer since embedded word vectors would express mathematically in terms of what words were semantically related to each other. But this to be done, I would need my text to be stemmed.    

###Preparing the text for stemming    
With my filtered text, I was able to run it through my script that utilizes an Italian snowball stemmer that stems the text into a list of stemmed words. This script is called stemmer1.sc in my github repository. Because this script was written for an earlier portfolio review, I also needed to create a string from the list of stemmed words, so I also created a script using the mkString command. This script is called mkString.sc in my repository. The texts that I used for my embedded word vector analysis are called book1-1line.txt, book2-1line.text, book3-1line.text, book4-1line.text.   

###Embedded word vector analysis data   

How I went about choosing the words I analyzed was a simple process of using my script zipf.sc, which allowed me to note which words were used the most in the text. From there, I looked for the non definite articles (i.e. il, la, gli, lo, etc.) and used them for analysis.   

I first chose the term "colonn" to analyze:  
lat 0.3225810166891033  
poetic 0.24967521903598472  
ftucc 0.24227570030207915  (stucco)  
hau 0.21571754893349485  
ornat 0.21012388006137686 (_ornato_=adorned)  
copert 0.2072043583962252 (_coperti_=covered)  
fod 0.2064249724221028  
cortile 0.2053062949045157  
honor 0.20344668125277565  
hor 0.19837092887219457  
term: String = colonn (_colonne_=columns)  

One of the main reasons why I chose this term was that I wanted to get a better understanding of what the embedded word vector was going to tell me. So with "colonn", it wasn't surprising I got words such as "ftucc", which most likely should read "stucc" as the OCR probably thought the "s" was "f" and since this problem was consistent, there wasn't really any problem of the mistake in character recognition for the purpose of this project. These results were not surprising because it is logical for columns to be associated with words such as stucco, portico, and adornment.   

For my next word, I chose "farann":  

lumac 0.29110137191383156 (_lumaca_=snail, which for Italians, a lumaca refers to a winding, spiral staircase, an appearance like a snail's shell)  
pot 0.279351565593644	(_potere_=to be able, can, be allowed, but in the text, uses _potuto_=could)  
dur 0.2751901080477013	(_duro/a_= hard, tough)  
rof 0.2468513346457328	   
gli 0.24498663059273804     
tal 0.2381310295489874    
fit 0.22894442409151938 (_sito_=site)  
intorn 0.22571745858292053 (_intorno_=around)  
tir 0.22121326981705397 (_tirare_=to pull)  
principal 0.21856090267749495   
term: String = farina (_faranno_=will)    

The stemmed word "farann" means will. The results were a bit surprising. I could make assumptions about how will could be related to a staircase, in which it takes will to climb a staircase, but there seems to be missing context between the two words. The relationship between the two words could be connected through a metaphor, but the data that is given does not provide helpful information to help answer my question. I could understand how will and could relate, in which if there is a will, there is a way. This observation may be helpful towards answering the question in which Palladio may be referring to his intended audience's will. If his intended audience were patrons, the correlation of will and could may describe the ability of a patron to commission a building if they were willing to.  

The next word I chose was prim:  

difegn 0.3404617592542335 (_disegna_=design)  
cornic 0.2565357441330426 (_cornice_= frame)    
coron 0.24841882662289902 (_corona_= crown)    
color 0.23772903876701154 (_colore_=color)   
veron 0.23629212711185033 (Verona)   
legnam 0.23518246259142744 (_legname_=timber)    
ci 0.23059140695182984   
cio 0.22761866596706162   
ta 0.22006533904585698   
buon 0.21462981077679968    
term: String = prim   

The word primo means first. The results were not surprising as the last word, as it seems to describe what the first things one has to consider in terms of architecture, such as the design, the frame, as well as color. This may prove to be helpful in answering the question, as these results are distinctly basic architectural terms. From these correlations, it seems that Palladio intended to address very basic concepts of architecture, concepts that all architects should already know. This makes me believe that his intended audience were people who did not have careers in architecture. 

#Conclusions  

I can conclude that from the data that I managed to retrieve from using the spark notebook that the first book in Palladio's _Four Books of Architecture_ was more of an introduction of architecture itself. He seems to utilize basic architectural terminology that most could understand, which leads me to think that his intended audience may have included non architects, such as patrons of architecture, who had the will and the means to commission buildings.  

#Next Steps   
The next steps one could take in order to answering the question of who did Palladio write his _Four Books of Architecture_ for would include more embedded word vector analysis on Book 1, as well as on the other three books. I also suggest to take careful consideration of what each word means. For example, even though _lumaca_ means snail, Palladio was not referring to an actual snail. He was actually referring to an expression that Italians use to describe a winding and spiral staircase.   



