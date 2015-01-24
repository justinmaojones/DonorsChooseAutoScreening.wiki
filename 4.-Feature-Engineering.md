# Feature Engineering

The majority of the dataset is text-based. The underlying intuition behind these methods is that text in approved proposals and text in rejected proposals will have unique characteristics. These characteristics are found by coercing the text data into a numerical format and then putting it into a classification model.

### Natural Language Processing

We used the Python Natural Language Toolkit (NLTK) package http://www.nltk.org/ to perform the majority of our NLP operations. A summary of the NLTK operations we performed is as follows:

* **Removed stop words, symbols, and punctuations**: Words such as “the”, “and”, “a”, etc., typically known as “stop words” and punctuation, would be so common in both approved and rejected proposals that they should be removed.  Also, symbols, such as "*" and unicode special characters were removed.

* **Tokenized each essay into unigrams**: Tokenizing means converting strings into a list of words, which is much easier to work with for the operations that follow.

* **Stemming**: Each token was stemmed using an implementation of Porter’s stemming algorithm. Common words with different suffixes and prefixes were converted to a common format. For example, “produced” and “production” would be converted to “produc”. These words are similar enough to naively assume that they are the same. 

We also tested use of lemmatization, but eventually discarded it, because it took an extremely long time to run and did not produce measurable improvements in model results.

### TF-IDF

The list of terms resulting from these processes can be analyzed to find terms that are distinctive of either approved or rejected proposals. To do this, we used the [term frequency-inverse document frequency](http://scikit-learn.org/stable/modules/feature_extraction.html) framework (TFIDF) in Scikit-Learn.
TFIDF produces a sparse matrix that weights each word in the word lists. Words that appear frequently in a document are weighted higher. Words that appear frequently in all documents are weighted lower. The weights are normalized and smoothed by the Scikit-Learn package.
TFIDF required use of sparse array formats. A lesson learned: never use boolean indexing on a scipy sparse matrix.
Predictive information could not be gleaned from terms that appeared only once across all documents; they were removed from consideration. 

### Additional Features

* **Essay length**. In general, essays that are descriptive and written more in detail are likely to be approved. The length of each essay is a good proxy for this criterion.
* **Missing fields**. Proposals are only approved if essay, need statement, and title are complete. Any project proposal with a missing field presents a strong signal for additional review and possible rejection.
* **All caps**. Essays that include a lot of “shouting” are generally undesirable. This can be an indicator of poorly written essays and possible spams.
* **Mentions of amount of money requested in essays**. Teachers are not allowed to manually put in the amount of money requested. This amount should be calculated automatically based on the materials requested. Both the count of and binary indication of “$” sign is used as an indicator of whether the essay contains any mention of amount of money requested.
* **Email addresses present in essays**. Teachers are not allowed to include email addresses in the essays. The count of “@” symbol is used as a proxy for emails present in the essays.
* **URLs present in essays**. Website links are also not allowed in essays. We counted the number of times any of the following strings show up in essays. The list of strings we searched for included: “www”, “.com”, .”org”, and “.edu”. 

All numerical variables were normalized and smoothed using the [Scikit-Learn Normalize](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.normalize.html) package. Binary variables were not normalized. 

We also considered several other features such as spell-checking and  topic analysis using the [gensim library](https://pypi.python.org/pypi/gensim). Ultimately, we decided against using these features. Time and data constraints were the biggest factors limiting the features we engineered. 

![](https://github.com/justinmaojones/DonorsChooseAutoScreening/blob/master/misc/Picture_FeatureEngineering.jpg)

A simplified illustration of some features we would extract from essay data. We identified proxies for prices, emails, and urls and encoded into features, and tokenized essays into unigrams. 

# Systematic vs. Random Sampling

To split the data into training and test sets, we set a pivot date such that all proposals created before that date would belong to the training set and the rest would belong to the test set. Proposals with null ‘created date’ values were thrown out (there were only a few of these). The advantage over a random split was twofold. First, the split more closely represents the actual production environment. Secondly, splitting on a date would allow us to generate time-based features. Although we did not include any time-based features in the model we built, we believe some features could be very powerful. For example, each teacher is associated with an average of 5 projects. This suggests that many teachers are repeat users of the site for hosting projects. It intuitively makes sense that teachers who have a track record of historical successes are likely to be approved in the future and teachers that are new to the site might encounter more problems with getting their projects approved. 

Our pivot date - May 1st, 2013 - was set to place 70% of rejected proposals into the training set and 30% into test. We split on rejected proposals rather than the whole dataset because the dataset is only 3% rejects - they were the limiting factor. Of the approved proposals before that date, we took a random subset so they would match the rejected proposals in number, and thereby improve modeling results.
