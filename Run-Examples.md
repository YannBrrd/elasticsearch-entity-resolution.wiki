### Without threshold

#### Request

```javascript
{
    "size" : 4,
    "query" : {
    "function_score" : {
     "query" : {
       "match_all" : { }
     },
     "script_score": {
       "script" : "entity-resolution",
       "lang" : "native",
       "params" : {
         "entity" : {
           "fields" : [ {
             "field" : "city",
             "value" : "South",
             "cleaners" : [ {
               "name" : "no.priv.garshol.duke.cleaners.TrimCleaner"
             }, {
               "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
             } ],
             "high" : 0.95,
             "comparator" : {
               "name" : "no.priv.garshol.duke.comparators.JaroWinkler"
             },
             "low" : 0.1
           }, {
             "field" : "state",
             "value" : "ME",
             "cleaners" : [ {
               "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
             } ],
             "high" : 0.95,
             "comparator" : {
               "name" : "no.priv.garshol.duke.comparators.JaroWinkler"
             },
             "low" : 0.1
           }, {
             "field" : "population",
             "value" : "26000",
             "cleaners" : [ {
               "name" : "no.priv.garshol.duke.cleaners.DigitsOnlyCleaner"
             } ],
             "high" : 0.95,
             "comparator" : {
               "name" : "no.priv.garshol.duke.comparators.NumericComparator"
             },
             "low" : 0.1
           }, {
             "field" : "position",
             "value" : "43,70",
             "cleaners" : [ {
               "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
             } ],
             "high" : 0.95,
             "comparator" : {
               "name" : "no.priv.garshol.duke.comparators.GeopositionComparator",
               "params" : {
                 "max-distance" : "100"
               }
             },
             "low" : 0.1
           } ]
         }
       }
     }
   }
  }
}
```

#### Response

```javascript
{
  "took" : 151,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "failed" : 0
  },
  "hits" : {
    "total" : 10,
    "max_score" : 0.97579086,
    "hits" : [ {
      "_index" : "test",
      "_type" : "city",
      "_id" : "3",
      "_score" : 0.97579086, "_source" : {"city":"South Portland","state":"ME","population":25002,"position":"43.631549,70.272724"}
    }, {
      "_index" : "test",
      "_type" : "city",
      "_id" : "5",
      "_score" : 0.29081574, "_source" : {"city":"Portland","state":"ME","population":66194,"position":"43.665116,70.269086"}
    }, {
      "_index" : "test",
      "_type" : "city",
      "_id" : "10",
      "_score" : 0.057230186, "_source" : {"city":"Boston","state":"MA","population":617594,"position":"42.321597,71.089115"}
    }, {
      "_index" : "test",
      "_type" : "city",
      "_id" : "2",
      "_score" : 0.049316783, "_source" : {"city":"South Burlington","state":"VT","population":17904,"position":"44.451846,73.181710"}
    } ]
  }
}
```


### Passing objects as params

#### Request

```javascript
{
  "size" : 4,
  "query" : {
    "function_score" : {
      "query" : {
        "match_all" : { }
      },
      "functions" : [ {
        "script_score" : {
          "script" : "entity-resolution",
          "lang" : "native",
          "params" : {
            "entity" : {
              "fields" : [ {
                "field" : "city",
                "value" : "South",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.TrimCleaner"
                }, {
                  "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.JaccardIndexComparator",
                  "objects" : {
                    "object" : {
                      "name" : "comparator",
                      "class" : "no.priv.garshol.duke.comparators.Levenshtein"
                    }
                  }
                },
                "low" : 0.1
              }, {
                "field" : "state",
                "value" : "ME",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.JaroWinkler"
                },
                "low" : 0.1
              }, {
                "field" : "population",
                "value" : "26000",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.DigitsOnlyCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.NumericComparator"
                },
                "low" : 0.1
              }, {
                "field" : "position",
                "value" : "43,70",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.GeopositionComparator",
                  "params" : {
                    "max-distance" : "100"
                  }
                },
                "low" : 0.1
              } ]
            }
          }
        }
      }, {
        "script_score" : {
          "script" : "entity-resolution",
          "lang" : "native",
          "params" : {
            "entity" : {
              "fields" : [ {
                "field" : "city",
                "value" : "South",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.TrimCleaner"
                }, {
                  "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.JaccardIndexComparator",
                  "objects" : {
                    "object" : {
                      "name" : "comparator",
                      "class" : "no.priv.garshol.duke.comparators.Levenshtein"
                    }
                  }
                },
                "low" : 0.1
              }, {
                "field" : "state",
                "value" : "ME",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.JaroWinkler"
                },
                "low" : 0.1
              }, {
                "field" : "population",
                "value" : "26000",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.DigitsOnlyCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.NumericComparator"
                },
                "low" : 0.1
              }, {
                "field" : "position",
                "value" : "43,70",
                "cleaners" : [ {
                  "name" : "no.priv.garshol.duke.cleaners.LowerCaseNormalizeCleaner"
                } ],
                "high" : 0.95,
                "comparator" : {
                  "name" : "no.priv.garshol.duke.comparators.GeopositionComparator",
                  "params" : {
                    "max-distance" : "100"
                  }
                },
                "low" : 0.1
              } ]
            }
          }
        }
      } ],
      "score_mode" : "max",
      "boost_mode" : "replace"
    }
  }
}
```

### With threshold && using stored configuration

#### Request

```javascript
{
  "size": 4,
  "min_score" : 0.7,
  "query": {
    "function_score": {
      "boost_mode": "replace",
      "query": {
        "match_all": {
          
        }
      },
      "script_score": {
        "script": "entity-resolution",
        "lang": "native",
        "params": {
          "entity": {
            "configuration": {
              "index": "entity",
              "type": "entity-configuration",
              "name": "test"
            },
            "fields": [
              {
                "field": "city",
                "value": "South"
              },
              {
                "field": "state",
                "value": "ME"
              },
              {
                "field": "population",
                "value": "26000"
              },
              {
                "field": "position",
                "value": "43,70"
              }
            ]
          }
        }
      }    
    }
  }
}
```

#### Response
```javascript
{
  "took" : 46,
  "timed_out" : false,
  "_shards" : {
    "total" : 5,
    "successful" : 5,
    "failed" : 0
  },
  "hits" : {
    "total" : 1,
    "max_score" : 0.97579086,
    "hits" : [ {
      "_index" : "test",
      "_type" : "city",
      "_id" : "3",
      "_score" : 0.97579086, "_source" : {"city":"South Portland","state":"ME","population":25002,"position":"43.631549,70.272724"}
    } ]
  }
}
```
