# Content Recommender Systems

## Graph Recommender

#### An example of Cordial's GraphRecommender
```python
from cordial.content_recommenders import GraphRecommender
recommender = GraphRecommender('netflix')
print(recommender.recommend('Stranger Things')['result'])
```

The Graph Content Recommender System uses the `networkx` and `sklearn` library to create recommendations by doing the following:

1. Preprocesses Features by removes NaNs and converting features to lists
2. Creates a new kmeans feature by using `sklearn`'s Mini-Batch KMeans unsupervised model
3. Using the main text feature(description, plot,summary,etc..) it transforms the text using TFIDF and takes the output of the TFIDF
and uses as input into the Mini Batch KMeans model 
3. Gets cosine similarity between features
4. For the rest, of the features, it creates `networkx` nodes
5. The results are stored under a dictionary key named "result"

### Parameters:

    dataset: dataset name
    feature_names: a list of features to be used to generate recommendations
    search_name: the name of the item you are looking to get recommendations from
    n_recommendations: number of recommendations(default=10)
    indexer: the name of the feature you want to get recommendations from
    text_feature: the feature that describes the item your are trying to recommend(description,plot,overview,etc)

### Output:
a dictionary with the following keys:

    result: the generated recommendations
    n_recommendations: the number of recommendations made
    indexer: the indexer used
    text_feature: the text feature used
    feature_names: the feature names used

### Example 2:

```python
from cordial.content_recommenders import GraphRecommender
recommender = GraphRecommender('disney',feature_names=['genre','actors','writer','director','country'],text_feature='plot')
recommendations = recommender.recommend('Toy Story')['result']
```

## Basic Recommender

```python
# An example with Cordial's BasicRecommender
from cordial.content_recommenders import GraphRecommender,BasicRecommender
recommender = BasicRecommender('disney')
print(recommender.recommend('Toy Story')['result'])
```

This is a basic content recommender. This is not as precise as the Graph Recommender, but is much faster. This recommender does the following:

1. Preprocesses data using basic NLP methods
2. converts features into Bag of Words
3. Gets Cosine Similarities between movies
4. Returns top N recommendations

### Parameters:

    dataset: dataset name
    feature_names: a list of features to be used to generate recommendations
    search_name: the name of the item you are looking to get recommendations from
    n_recommendations: number of recommendations(default=10)
    indexer: the name of the feature you want to get recommendations from
    text_feature: the feature that describes the item your are trying to recommend(description,plot,overview,etc)


### Returns:
    a dictionary with the following keys:

    result: the generated recommendations
    n_recommendations: the number of recommendations made
    indexer: the indexer used
    feature_names: the feature names used


### Example 2:
```python
from cordial.content_recommenders import BasicRecommender
recommender.BasicRecommender('disney',feature_names=['genre','actors','writer','plot'],indexer='title')
print(recommender.recommend('Coco')['result'])
```