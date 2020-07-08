**Welcome to the XGBoost-Sentiment wiki!**

This is a summary of the Capstone project done during the AICamp "Full stack in DL with AWS".
The goal of the project is to demonstrate proficiency in using AWS SageMaker. In what follows I am going to build a XGBoost model that tries to analyse the sentiment (positive or negative) coming from a movie review extracted from the IMDB movie dataset.

The dataset can be downloaded from [here](http://ai.stanford.edu/~amaas/data/sentiment/).

**DATASET**

The dataset is made up of 50,000 reviews. Each review contains some stars (score) reflecting the like or dislike of the movie and piece of free text such as:

_My boyfriend and I went to watch The Guardian.At first I didn't want to watch it, but I loved the movie- It was definitely the best movie I have seen in sometime.They portrayed the USCG very well, it really showed me what they do and I think they should really be appreciated more.Not only did it teach but it was a really good movie. The movie shows what the really do and how hard the job is.I think being a USCG would be challenging and very scary. It was a great movie all around. I would suggest this movie for anyone to see.The ending broke my heart but I know why he did it. The storyline was great I give it 2 thumbs up. I cried it was very emotional, I would give it a 20 if I could!_

A review is considered as negative if its score is <= 4 (out of 10) whereas a positive review has a score >= 7 out of 10. 

The dataset is split evenly into 25k train and 25k test sets. The overall distribution of labels is balanced (25k
pos and 25k neg). 

In the entire collection, no more than 30 reviews are allowed for any
given movie because reviews for the same movie tend to have correlated
ratings. Further, the train and test sets contain a disjoint set of
movies, so no significant performance is obtained by memorizing
movie-unique terms and their associated with observed labels. 



![](https://github.com/ailloco/XGBoost-Sentiment/blob/master/Screen%20Shot%202020-07-08%20at%2021.50.50.png)