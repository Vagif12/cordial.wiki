# Default Datasets

Currently, `cordial` supports two default datasets:

### disney:
 a dataset of Disney+ movies and their metadata

### netflix:
a dataset of Netflix movies and their metadata

# Examples:

```python
# Netflix dataset
from cordial.content_recommenders import GraphRecommender
recommender = GraphRecommender('netflix')
print(recommender.recommend('Stranger Things')['result'])
```

```python
# Disney+ dataset
from cordial.content_recommenders import GraphRecommender
recommender = GraphRecommender('disney')
print(recommender.recommend('Toy Story')['result'])
```