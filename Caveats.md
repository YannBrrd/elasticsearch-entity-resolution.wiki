### Elasticsearch parametrization

Depending on how your index is parametrized, you shall get strange results. Be aware that Elasticsearch is basically a reverted index. Which means that values to be compared are indexed, analyzed, stemmed... And therefore, if you want to compare eaxtc not analyzed values, you should have somewhere in your index ```not_analyzed``` values. 

Refer to [Elasticsearch documentation](http://www.elasticsearch.org/guide/en/elasticsearch/reference/current/mapping-multi-field-type.html] to get an idea of how to do this. A good idea would be to have a template to have all string values to be multi-field for example. 