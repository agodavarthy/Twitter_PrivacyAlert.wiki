extractSensitiveInfoUOI.py - This is used to get the statistics of the user profile with a specific aspect info
From the UOI user profiles of about 500k, ~11k have positive marital info. 

retrieveTweetsUserUOI.py - This is used to retrieve Tweets for the UOI Users. The input is the passed as 3 command line arguments: 
1) authorization key set, given as a number between 1-6. Since this program has 6 auth keys exclusively for it. 
2) inputfile, including the entire path
3) outputfile, including the entire path

extractTweets.py - This is used to cominbe all the tweets for the user and make it into a single document. 
arguments - 
1. input filename. The path is already set to the folder for the NegSamples. In case that needs to be changed, it can be changed in the file
2. output file
3. Pos or Neg, i.e. 1 or 0

preProcessData.py - This removes @terms, i.e. username info and http, urls from the tweet doc

LuceneIndex_MaritalDoc.java - Index the documents into lucene Index

TermFreqs.java - gets the top terms from the entire indexed corpus, i.e. including all the positive, negative, train and test corpus.

bunchcreator.py, Roc_ggplot_test.py are used for the sklearn package. to train the data and predict on the test data and plot the roc curve. 

