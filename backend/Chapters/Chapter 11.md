# ElasticSeearch 
 or
	 Full text search

> Speed, relevance and typo-immune

![[Pasted image 20261222141532.png]]


A leading `%` in a LIKE/ILIKE expression _disables_ B-tree index usage. Postgres will read every single page of the heap.


## Inverted Index 

“Instead of going through every document to find the term, maintain a map from every term to the documents that contain it.”

##### How 

1. Tokenization 
2. Normalization  /Lowercasing
3. Stop word removal
4. **Stemming / Lemmatisation**: reduce words to their root: “running” -> “run”,
5. **Index entry creation**: for each resulting term, record the document ID and position

![[Pasted image 20261222142011.png]]

## Elastic search 

Elasticsearch is a distributed, JSON-document search engine built on top of **Apache Lucene**: the battle-tested Java library that implements the inverted index and BM25 scoring

- **Schema-less JSON documents**: like MongoDB, you store JSON. Fields are auto-detected (or explicitly mapped).
- **Near real-time**: newly indexed documents are searchable within ~1 second (configurable).
- **Horizontal scaling**: data is split into _shards_ (sub-indexes), each shard is a complete Lucene index. More nodes = more throughput.
- **Powerful query DSL**: JSON-based. Supports full-text, fuzzy, range, geo-distance, aggregations, etc.
![[Pasted image 20261222142446.png]]

![[Pasted image 20261222142455.png]]



## BM25 
Best match 25
relative to relevance scoring

![[Pasted image 20261222142700.png]]

## Typo tolerance 

for fuzzy search 


![[Pasted image 20261222142826.png]]

![[Pasted image 20261223115502.png]]**using ELK for log management**

## Postgres full text search

![[Pasted image 20261223115719.png]]


![[Pasted image 20261223115805.png]]