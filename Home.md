#Overview

1. [Motivation](#motivation)
2. [How it works](#how-it-works)
3. [Evaluation](#evaluation)
4. [Usage](#usage)

#Motivation

Everybody uses Wikipedia. Wikipedia is great because it provides most knowledge of the world accessible to anyone. Wikipedia is based on collaboration of users. The problem is, that not all knowledge of the users is part of Wikipedia. This is because they don't know, that it isn't there or they just don't realize that they could contribute it. Therefore, we developed a system that makes recommendations for users on Wikipedia which articles they could edit. We had three main goals when developing this system:

- Making good recommendations
- Making fast recommendations
- Develop a scalable system

We want to make recommendations which actually help the users find articles to contribute to to improve Wikipedia's quality. Wikipedia is continuously growing and 100,000 edits are made per day (more than 1 per second) and we want to be able to make recommendations in real-time. Furthermore, the more than 800,000,000 edits of more than 28,000,000 users on roughly 5,000,000 articles form a very large data basis which still grows and we want our implementation to be able to handle this and scale for even more data.

#How it works

The Wikipedia data is very large and therefore we need a computing framework which handles large amounts of data. Because Spark already offers many Machine Learning algorithms in its Spark MLlib suite, we decided to use with Spark instead Flink. To make recommendations for articles to edit on Wikipedia, we decided to take a modular approach. There are different methods of doing such recommendations but each has its weaknesses. Therefore, we aimed to work at different approaches and finally combine their results. Thereby, we expected to eliminate weaknesses and emphasize strengths. Furthermore, computing models to make recommendations is expensive. We therefore decided to compute the models offline and load them into memory when they are needed. Thereby we can do real-time recommendations. Although the data, and therefore also the models, changes, this step does not result in much worse predictions, because the models won't completely change and are valid for some time.

##LDA

The most obvious approach for us was to find articles based on the content of the articles. Every user we make recommendations for has some articles in his edit history and we try to identify the topics of these articles and select other articles which are of the same topics. To do so, we need a topic model. Spark provides an implementation the most common used topic model: Latent Dirichlet Allocation (LDA). It takes a Document-Term-Matrix as input and clusters terms based on co-occurrences in the documents. These clusters are regarded as topics in our model. Instead of assigning exactly one topic to a term, the probability that a term belongs to a specific topic is computed. Thereby, a topic distribution for every document can be computed and saved to disk. Having this model, we can retrieve the topic distribution of the edit history of a user. Next, we retrieve the top articles for this topic distribution. The articles are ranked based on the corresponding probability and finally recommended to the user.

There were several challenges when dealing with LDA. First of all, the data needed to be parsed and transformed into the correct schema. Wikipedia just offers dumps of the articles containing Wiki-Markup, so we needed to parse it. At first, we tried processing it our selves but the results weren't promising so we decided to use Sweble for this task. We also were able to filter irrelevant articles, such as user pages and disambiguation pages, because we don't think they are relevant for this use case. After retrieving the raw text, we did some preprocessing, including stopword removal and stemming. Without preprocessing the data, the results weren't good because words of the same stem weren't treated equally and stopwords were the most important terms for every topic. With the preprocessed data, we were able to build a document-term-matrix and input this data to the LDA algorithm. Spark offers to different implementations: Expectation Maximization (EM) and Online Variational Bayes. EM is a newer version and offers some utility methods so we first tried this one. It soon turned out that the version didn't scale when increasing data size. Therefore, we switched to the Online implementation. It processes data in chunks and reduces memory consumption so we were able to process all the data. The EM implementation did not only compute the model but also fitted the documents to give us the topic distributions. For the Online implementation, we needed to this on our own. The advantage was, that we could compute the model on a smaller corpus, which is faster, but fit it on the whole corpus since it only stores terms and their topic distribution. Another difficult thing was that topic models aren't recommender systems on their own but we needed to adapt the information they provide to do so. Therefore, we combined the topic distribution and calculated the total probabilities for both, the topics of a user and the documents which fit to these topics. What was still difficult, is to control the number of topics and the number of iterations LDA should use. Both parameters easily increase computation time but also improve the results. We finally decided to use 1000 topics and 10 iterations. Having done all this, we were able to do recommendations using topic models. For results, see below.

##Collaborative Filtering

The second approach we tried is Collaborative Filtering (CF). Collaborative Filtering does not care about the articles themselves like LDA does, but about their similarity based on the users who are edited to them. CF is a classic recommender algorithm and frequently used. It requires a matrix organization of the data with a column for each article and a row for each user. The value of the cells originally the rating of the article by the user. In our case, we don't have such an explicit rating and needed to build our own. We first decided to just take the number of edits of the user on this article, but this didn't took typos and minor edits into account. Therefore, we decided to calculate the rating based on the number of bytes a user changed in an article. It turned out to be a much better rating system. Having the user-article matrix, we were able to compute the model. Spark MLlib already provides an implementation of CF and the computed model can be saved to disk. Because saving and loading of the model did not work as advertised by Spark, we implemented our own version which performed well. Spark MLlib also provides methods to make recommendations. The basic approach is just to fill the empty cells in the rather sparse user-article matrix.

At first, the results were not that great so we tried to figure out, why. 8% of all Wikipedia edits are made by bots. These bots usually edit articles across all topics and domains and so every user is somehow similar to a bot. Wikipedia provides a list of most bots and we were able to filter them out and improve our results. There are also some parameters for computing the model and we tried different configurations to achieve better results. The results the Collaborative Filtering delivered will follow later.

##Other ideas

Another idea we had to make recommendations was based on Wikipedia categories. We assumed that categories are good classifiers for articles and the similarity of articles based on categories gives good recommendations. We weren't able to finish this part since we hadn't had enough resources. The obstacles we identified were mainly related to the tree organization of Wikipedia categories and the differing depths of the branches of this tree.

Other approaches one could think of make use of the link structure within Wikipedia. PageRank proved to be useful when dealing with linked data and we assume that this is also applicable in our context.

##Combination



#Evaluation

![time](https://cloud.githubusercontent.com/assets/2177801/17891043/d0bc0678-6939-11e6-9144-7ec3259efb00.png)

![recall](https://cloud.githubusercontent.com/assets/2177801/17891053/dd411cc6-6939-11e6-821c-6af7a80b382b.png)

![combination](https://cloud.githubusercontent.com/assets/2177801/17891060/e45505f4-6939-11e6-9cc2-bebbc74135cf.png)

#Usage