## Feature Engineering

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

![](https://github.com/justinmaojones/DonorsChooseAutoScreening/blob/master/misc/Picture_FeatureEngineering.jpg)

A simplified illustration of some features we would extract from essay data. We identified proxies for prices, emails, and urls and encoded into features, and tokenized essays into unigrams. 

## Sampling
