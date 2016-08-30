#Overview

1. [Motivation](#motivation)
2. [How it works](#how-it-works)
3. [Evaluation](#evaluation)
4. [Usage](#usage)

#Motivation

Everybody uses Wikipedia. Wikipedia is great because it provides most knowledge of the world accessible to anyone. Wikipedia is based on collaboration of users. The problem is, that not all knowledge of the users is part of Wikipedia. This is because they don't know that it is missing or they just don't realize that they could contribute it. Therefore, we developed a system that makes recommendations for users on Wikipedia which articles they could edit. We had three main goals when developing this system:

- Making good recommendations
- Making fast recommendations
- Develop a scalable system

We want to make recommendations which actually help the users find articles to contribute to to improve Wikipedia's quality. Wikipedia is continuously growing and 100,000 edits are made per day (more than 1 per second) and we want to be able to make recommendations in real-time. Furthermore, the more than 800,000,000 edits of more than 28,000,000 users on roughly 5,000,000 articles form a very large data basis which still grows and we want our implementation to be able to handle this and scale for even more data.

#How it works

The Wikipedia data is very large and therefore we need a computing framework which handles large amounts of data. Because Spark already offers many machine learning algorithms in its Spark MLlib suite, we decided to go with Spark instead of Flink. To make recommendations for articles to edit on Wikipedia, we decided to take a modular approach. There are different methods of doing such recommendations, but each has its weaknesses. Therefore, we aimed to work at different approaches and finally combine their results. That way, we expected to eliminate the weaknesses and emphasize the strengths of the different approaches. Furthermore, computing models to make recommendations is expensive. We therefore decided to compute the models offline and load them into memory when they are needed. That way we can do real-time recommendations. Although the data, and therefore also the models, changes, this step does not result in much worse predictions, because the models will only be affected a little bit and are valid for some time. Thus, the system architecture looks like this:

![architecture](https://cloud.githubusercontent.com/assets/2177801/18098461/90eb54a0-6ee2-11e6-9a98-1b1dc02ea13d.PNG)

##LDA

The most obvious approach for us was to find articles based on the content of the articles a user has edited in the past. Every user we make recommendations for has some articles in his edit history and we try to identify the topics of these articles and select other articles which are of the same topics. To do so, we need a topic model. Spark provides an implementation of the most common used topic model: Latent Dirichlet Allocation (LDA). It takes a Document-Term-Matrix as input and clusters terms based on co-occurrences in the documents. These clusters are regarded as topics in our model. Instead of assigning exactly one topic to a term, the probability that a term belongs to a specific topic is computed. That way, a topic distribution for every document can be computed and saved to disk. Having this model, we can retrieve the topic distribution of the edit history of a user. Next, we retrieve the top articles for this topic distribution. The articles are ranked based on the corresponding probability and finally recommended to the user.

There were several challenges when dealing with LDA. First of all, the data needed to be parsed and transformed into the correct schema. Wikipedia just offers dumps of the articles containing Wiki-Markup, so we needed to parse it. At first, we tried processing it our selves but the results weren't promising so we decided to use Sweble for this task. We also were able to filter irrelevant articles, such as user pages and disambiguation pages, because we don't think they are relevant for this use case. After retrieving the raw text, we did some preprocessing, including stopword removal and stemming. Without preprocessing the data, the results weren't good because words of the same stem weren't treated equally and stopwords were the most important terms for every topic. With the preprocessed data, we were able to build a document-term-matrix and input this data to the LDA algorithm. Spark offers to different implementations: Expectation Maximization (EM) and Online Variational Bayes. EM is the recommended version and offers some utility methods so we first tried this one. It soon turned out that the version didn't scale when increasing data size. Therefore, we switched to the Online implementation. It processes data in chunks and reduces memory consumption so we were able to process all the data. The EM implementation did not only compute the model but also fitted the documents to give us the topic distributions. For the Online implementation, we needed to do this on our own. The advantage was that we could compute the model on a smaller corpus, which is faster, but fit it on the whole corpus since it only stores terms and their topic distribution. Another difficult thing was that topic models aren't recommender systems on their own but we needed to adapt the information they provide to do so. Therefore, we combined the topic distribution and calculated the total probabilities for both, the topics of a user and the documents which fit to these topics. It was still difficult to control the number of topics and the number of iterations LDA should use. Both parameters easily increase computation time but also improve the results. We finally decided to use 1000 topics and 10 iterations. Another thing we tried was using Pseudo Relevance Feedback. Many users have only few articles in their history which worsens the recommendations. By making a second pass of recommendations for the first set of top recommendations, this fact can be eliminated. This is still a critical thing since it can lead to a topic shift but we were able to improve our results by about 10%. Having done all this, we were able to do recommendations using topic models. For results, see below.

We really struggled with computing the LDA model. It turned out that memory was the crucial part for model computation. Using a Spark cluster with 10 workers and 2GB of memory for each worker was not enough so we decided to use Spark local mode with 60GB of memory and 16 cores. That way, we were able to compute the model in about 4 hours.

![lda](https://cloud.githubusercontent.com/assets/2177801/18098519/d4cb07c4-6ee2-11e6-9d23-54c8402a82e9.PNG)

##Collaborative Filtering

The second approach we tried is Collaborative Filtering (CF). Collaborative Filtering does not care about the articles themselves like LDA does, but about their similarity based on the users who edited them. CF is a classic recommender algorithm and frequently used. It requires a matrix organization of the data with a column for each article and a row for each user. The value of the cells originally corresponds to the rating of the article by the user. In our case, we don't have such an explicit rating and needed to build our own. We first decided to just take the number of edits the user had on an article, but this didn't took typos and minor edits into account. Therefore, we decided to calculate the rating based on the number of bytes a user changed in an article. It turned out to be a much better rating system. Having the user-article matrix, we were able to compute the model. Spark MLlib already provides an implementation of CF and the computed model can be saved to disk. Because saving and loading of the model did not work as advertised by Spark, we implemented our own version which performed well. Spark MLlib also provides methods to make recommendations. The basic approach is just to fill the empty cells in the rather sparse user-article matrix.

At first, the results were not that great so we tried to figure out why. 8% of all Wikipedia edits are made by bots. These bots usually edit articles across all topics and domains and so every user is somehow similar to a bot. Wikipedia provides a list of most bots and we were able to filter them out and improve our results. There are also some parameters for computing the model and we tried different configurations to achieve better results. The results Collaborative Filtering delivered will follow later.

We were able to compute in about 20 minutes on a 10 worker Spark cluster with 2GB of memory for each worker and 20 cores. Surprisingly, the computation on Spark local mode with 10GB of memory, 4 cores and an SSD instead of HDDs took just 15 minutes. Nevertheless, both configurations are fast enough to periodically recompute the model and reflect changes in the data.

##Other ideas

Another idea we had to make recommendations was based on Wikipedia categories. We assumed that categories are good classifiers for articles and the similarity of articles based on categories gives good recommendations. We weren't able to finish this part since we hadn't had enough resources. The obstacles we identified were mainly related to the tree organization of Wikipedia categories and the differing depths of the branches of this tree.

Other approaches one could think of make use of the link structure within Wikipedia. PageRank proved to be useful when dealing with linked data and we assume that this is also applicable in our context.

![cf](https://cloud.githubusercontent.com/assets/2177801/18098549/fd7268a2-6ee2-11e6-8797-cbc669bb369e.PNG)

##Combination

As pointed out before, we assume that combining different approaches eliminates the weaknesses of the individual approaches. One could either use the scores computed by each approach for combination or just the ranking. Even after this decision, it is not easy to aggregate either the scores or ranks. When dealing with different scores, combination is not trivial. CF for example outputs values which are in no specific interval whereas LDA returns probabilities which are of course in the interval from 0.0 to 1.0. Therefore, one needs to figure out whether to build an average, multiply scores or do something totally different and how to weigh the different approaches. For results, see below.

#Evaluation

Evaluation of recommender systems is not easy. To evaluate the quality of the recommendations, one needs a ground truth which contains real information about which articles users edited later. Then recommendations can be made using previous data (training data) and the recommendations are compared with the ground truth (test data). In our case we split the data into two parts, before and after 2012. We then made recommendations based on the earlier data and compared it to the latter. The problem here is that the test data was created without making recommendations. It just contains the articles the users edited on their own. If there is no match between our recommendations and the ground truth, it does not mean that it is a bad recommendation. We don't know if the user would have had edited the article if we recommended it to him. Thus, to fully evaluate our recommendations, we would have needed to do a user study on Wikipedia which wasn't possible to us. Therefore, we focused on measuring recall at high levels and see how many of the actual edited articles we cover by that. Precision is as expected very low because there aren't many actual edits for the users and hitting them is fairly unlikely. We also measured the time one recommendation takes to evaluate our second goal, real-time recommendations. Lastly, we did some scaling experiments to see how the approaches evolved when using more data.

Our recall measurements were made using different numbers of recommendations (up to 5,000). We did this for LDA and CF and compared it to random recommendations. If one would make 5,000 random recommendations from 5,000,000 articles, the chance to randomly cover all articles of the ground truth is expected to be 0.1%. As can be seen in the diagram below, both LDA and CF deliver much better results. LDA gets about 5% recall and CF even outperforms this with about 13% recall. These results are significantly better than random recommendations and we think that this proves that our recommendations actually work. The recall curves flatten as expected since it gets harder to recommend the remaining articles.

![recall](https://cloud.githubusercontent.com/assets/2177801/17891053/dd411cc6-6939-11e6-821c-6af7a80b382b.png)

For time measurements we assumed that a user is capable of looking at 10 recommendations to see which articles he could further edit. We then measured the average time it takes to make these recommendations for LDA and CF and compared it to the Wikipedia velocity. As pointed out before, there is 1 edit made one Wikipedia per second. As can be seen in the diagram, making recommendations using CF is really fast. It definitely meets the goal. LDA is a little slower than Wikipedia's velocity. This is because there needs to be done some further processing of the model data. Therefore, LDA by itself is not meeting the goal. However, this can be achieved by not making recommendations for every edit. Not every user has edited enough articles to get good recommendations and not every edit is relevant.

![time](https://cloud.githubusercontent.com/assets/2177801/17891043/d0bc0678-6939-11e6-9144-7ec3259efb00.png)

The combination of LDA and CF did not prove to be useful. Neither did multiplying or averaging the scores improved the results in comparison to CF nor did rank fusion helped here. That's why we suggest just to stick with CF because it outperforms LDA and every combination we tried.

![combination](https://cloud.githubusercontent.com/assets/2177801/17891060/e45505f4-6939-11e6-9cc2-bebbc74135cf.png)

We also made some scaling experiments for both LDA and CF. For CF we scaled the number of nodes available to our Spark cluster and computed the CF model. The diagram below shows that increasing the number of nodes scales the time needed for combination super-linearly. This is because not only the number of cores increases but also the total amount of memory available to the cluster. It can also be seen that memory is the crucial part for CF computation, since the runtime increases when using 20 cores. This is because we only had access to 10 workers and using 20 cores means that two cores had to share the memory one had access to before. Nevertheless, it can be seen that up to a certain level, CF computation is really scalable.

![scale out cf](https://cloud.githubusercontent.com/assets/2177801/18097913/3e474ce2-6ee0-11e6-8b9e-60d234fd386c.png)

For LDA we did not focus on scaling the resources available for computation but investigating how a larger document corpus impacts the quality of the results. AS pointed out before, model computation was not easy for us and thus we decided to focus on data size. As can be seen below, the runtime scales linearly when increasing the data size which is really nice. In contrast to this, recall first significantly rises but soon reaches an upper bound. This shows that it is acceptable to use just a sample size of 20% of the data to fit a model much faster than before but achieve comparable results. This approach somehow solves the problems we had computing the model and makes LDA somehow scalable.

![scaling lda](https://cloud.githubusercontent.com/assets/2177801/18097923/4cad6690-6ee0-11e6-858c-5fc6b3f609d7.png)

#Usage

All of the following classes can be submitted to Spark. Use `mvn clean package` to build the jars. They will be located either in the core\target or parsing\target folder. For almost every file path Spark syntax can be used to reference multiple files.

##App

de.hpi.mmds.wiki.App in core

Use this class to make recommendations using both LDA and CF. A LDA model and CF model need to be trained before and saved to file. The -data option should specify the files outputted from EditParser.

~~~
Usage: <main class> [options]
  Options:
    --help
       
       Default: false
  * -cf
       Path to CF model
  * -data
       Path to historical data to make recommendations
    -fs
       File system to use. May be either an HDFS URL or local
       Default: local
    -how-many
       Number of recommendations to make
       Default: 10
  * -lda
       Path to LDA model
~~~

##CFApp

de.hpi.mmds.wiki.CFApp in core

Use this class to make recommendations using CF. A CF model needs to be trained before and saved to file. The -data option should specify the files outputted from EditParser.

~~~
Usage: <main class> [options]
  Options:
    --help
       
       Default: false
  * -data
       Path to historical data to make recommendations
    -fs
       File system to use. May be either an HDFS URL or local
       Default: local
    -how-many
       Number of recommendations to make
       Default: 10
  * -path
       Path to CF model
~~~

##CFDemo

de.hpi.mmds.wiki.CFDemo in core

Use this class to train a CF model. The -data, -history, and -test option should specify the files outputted from EditParser. Evaluation is also possible given some test and historical data.

~~~
Usage: <main class> [options]
  Options:
    --help
       
       Default: false
    -alpha
       Weighting parameter for CF
       Default: 1.0
    -data
       Path to edit data
    -evaluate
       Evaluate model using ground truth and historical data
       Default: false
    -fs
       File system to use. May be either an HDFS URL or local
       Default: local
    -history
       Path to historical data to use for evaluation
    -iterations
       Number of iterations for CF
       Default: 10
    -lambda
       Regularization parameter for CF
       Default: 0.01
    -log
       Path to file where evaluation results should be logged
  * -path
       Path to save and read model from
    -rank
       Rank of matrix to use for CF
       Default: 25
    -test
       Path to test data for evaluation
~~~

##LDAApp

de.hpi.mmds.wiki.LDAApp in core

Use this class to make recommendations using LDA. A LDA model needs to be trained before and saved to file. The -data option should specify the files outputted from EditParser.

~~~
Usage: <main class> [options]
  Options:
    --help
       
       Default: false
  * -data
       Path to historical data to make recommendations
    -fs
       File system to use. May be either an HDFS URL or local
       Default: local
    -how-many
       Number of recommendations to make
       Default: 10
  * -path
       Path to LDA model
~~~

## LDADemo

de.hpi.mmds.wiki.LDADemo in core

Use this class to train a LDAmodel. The -data, -history, and -test option should specify the files outputted from EditParser. Evaluation is also possible given some test and historical data.

~~~
Usage: <main class> [options]
  Options:
    --help
       
       Default: false
    -data
       Path to document data
    -evaluate
       Evaluate model using ground truth and historical data
       Default: false
    -fs
       File system to use. May be either an HDFS URL or local
       Default: local
    -history
       Path to historical data to use for evaluation
    -iterations
       Number of iterations for LDA
       Default: 10
    -log
       Path to file where evaluation results should be logged
    -num-topics
       Number of topics to use for LDA
       Default: 400
  * -path
       Path to save and read model from
    -sample
       Ration how many documents should be used for model training. Must be in
       interval [0.0, 1.0]
       Default: 1.0
    -test
       Path to test data for evaluation
~~~

##EditParser

de.hpi.mmds.wiki.parsing.edits.EditParser in parsing

Use this class to parse Wikipedia edit history into a CSV format. This class will automatically download the data if not available in the folder.

~~~
Usage: <main class> [options]
  Options:
    --help
       
       Default: false
  * -input
       Input data dir
  * -output
       Output data dir
    -split
       Date where to split test and training data in the format dd.MM.yyyy
       Default: 01.01.2012
    -version
       Version of Wikipedia data to use
       Default: 20160407
~~~

##ArticleParser

de.hpi.mmds.wiki.parsing.articles.ArticleParser in parsing

Use this class to parse Wikipedia article content into a document-term matrix. Download the file from Wikipedia dumps, e.g. https://dumps.wikimedia.org/enwiki/20160407/enwiki-20160407-pages-articles.xml.bz2, and extract the file.

~~~
Usage: <main class> [options]
  Options:
    --help
       
       Default: false
  * -input
       Input data dir
  * -output
       Output data dir
~~~