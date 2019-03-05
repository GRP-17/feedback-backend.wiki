# Understanding Elasticsearch

# Curling Searchbox
## Settings
`curl -XPUT 'http://paas:df39a7ec80cb55446068d0e6cfde6680@gloin-eu-west-1.searchly.com/test' -d '
{
    "settings": {
      "analysis": {
        "analyzer": {
          "evolutionAnalyzer": {
            "tokenizer": "standard",
            "filter": [
              "standard",
              "lowercase",
              "custom_stop",
              "custom_shingle"
            ]
          }
        },
        "filter": {
          "custom_stop": {
              "type": "stop",
              "stopwords": "_english_"
          },
          "custom_shingle": {
              "type": "shingle",
              "min_shingle_size": "2",
              "max_shingle_size": "4"
          }
        }
      }
    }
}'`