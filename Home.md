**Welcome to the XGBoost-Sentiment wiki!**

This is a summary of the Capstone project done during the AICamp "Full stack in DL with AWS".
The goal of the project is to demonstrate proficiency in using AWS SageMaker. In what follows I am going to build a XGBoost model that tries to analyse the sentiment (positive or negative) coming from a movie review extracted from the IMDB movie dataset. The XGBoost algorithm is a supervised learning model.

The dataset can be downloaded from [here](http://ai.stanford.edu/~amaas/data/sentiment/).

**DATASET**

The dataset is made up of 50,000 reviews. Each review contains some stars (score) reflecting the like or dislike of the movie and piece of free text such as:

_My boyfriend and I went to watch The Guardian.At first I didn't want to watch it, but I loved the movie- It was definitely the best movie I have seen in sometime.They portrayed the USCG very well, it really showed me what they do and I think they should really be appreciated more.Not only did it teach but it was a really good movie. The movie shows what the really do and how hard the job is.I think being a USCG would be challenging and very scary. It was a great movie all around. I would suggest this movie for anyone to see.The ending broke my heart but I know why he did it. The storyline was great I give it 2 thumbs up. I cried it was very emotional, I would give it a 20 if I could!_

A review is considered as negative if its score is <= 4 (out of 10) whereas a positive review has a score >= 7 out of 10. 

The dataset is split evenly into 25k train and 25k test sets. The overall distribution of labels is balanced (there are 25,000 positive review and 25,000 negative reviews.

In the entire collection, no more than 30 reviews are allowed for any given movie because reviews for the same movie tend to have correlated ratings. 

**FOLDER STRUCTURE**

There are two top-level directories [train/, test/] corresponding to the training and test sets. Each contains [pos/, neg/] directories for
the reviews with binary labels positive and negative. Within these directories, reviews are stored in text files named following the convention [[id]_[rating].txt] where [id] is a unique id and [rating] is the star rating for that review on a 1-10 scale. 

For example, the file [test/pos/200_8.txt] corresponds to a positive review with score of eight and with unique id 200 that is part of the test set.

**PROCESS**

1. Downloaded the data to local computer;
2. Read the SageMaker specifications for the built-in algorithm;
3. Instance type used is: ml.m4.xlarge with 1 GB as it does not need GPU access;
4. **Feature Extraction:** According to SageMaker documentation, the algorithm needs as input the following files: train.csv, test.csv and validation.csv. This means that the data needs pre-processing which is done locally using Python. The data is read from the 50,000 initial files into the following sets: review_test, review_train, label_test, label_train. "Review_test" contains string data type - positive and negative reviews coming from the test set. "Label_test" contains 0s and 1s. A positive review is labelled as 1 otherwise is 0. The review_test and review_train sets followed a NLP processing: stopwords are removed and the text is split into words (Bag of words) which are used to create a vocabulary.The train set is divided into validation (10,000 entries) and train set (15,000 entries);
5. The three files train.csv, test. csv and validation.csv are uploaded to AWS and stored inside three S3 buckets. The files can be found [here](https://github.com/ailloco/XGBoost-Sentiment/blob/master/csv_files.zip)
6. In SageMaker, created a Training job, provided the buckets as inputs, created IAM role, selected the instance type and tried initially the following hyper-parameters:

        "max_depth":"5",
        "eta":"0.2",
        "gamma":"4",
        "min_child_weight":"6",
        "subsample":"0.7",
        "objective":"binary:logistic",
        "num_round":"500"
![](https://github.com/ailloco/XGBoost-Sentiment/blob/master/Screen%20Shot%202020-07-08%20at%2021.52.33.png)
and fine tuned it until I decreased the validation and train error.

7. Created the Inference model;
8. And these are the results obtained:


![](https://github.com/ailloco/XGBoost-Sentiment/blob/master/Screen%20Shot%202020-07-08%20at%2021.50.50.png)
![](https://github.com/ailloco/XGBoost-Sentiment/blob/master/Screen%20Shot%202020-07-08%20at%2021.50.40.png)