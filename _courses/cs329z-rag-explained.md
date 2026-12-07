---
title: "CS329Z: RAG explained"
date: 2026-12-07
---

![Figure 01]({{ '/assets/courses/cs329z-rag-explained/figure-01.png' | relative_url }})

- Retriever will retrieve a small top k documents from a potential pool of great size
- MIPS (maximum inter product search) tries to find the vector x with maximises the dot product between a query q and x.
- Backpropogation will update the query encoder
- The generator generates the answer given the query and document

![Figure 02]({{ '/assets/courses/cs329z-rag-explained/figure-02.png' | relative_url }})

- The retreiver and generator are jointly trained to minimise negative marginal log-likelihood with a ground truth answer

![Figure 03]({{ '/assets/courses/cs329z-rag-explained/figure-03.png' | relative_url }})

- BERT is a type of encoder used in earlier products, q(x) is the query encoder using BERT and d(z) is the document encoder using BERT
- d(z)^T q(x) produces a scalar number, used as score p(z|x)
- x and z are concatenated during prefil when generating from BART
- The generator can be modeled with a transformer, and can be encoder-decoder or decoder only like an LLM

![Figure 04]({{ '/assets/courses/cs329z-rag-explained/figure-04.png' | relative_url }})

## Indexing: chunking and contextual retrieval

- Large documents need to be chunked up to be easier to manage and more useful
- Fixed size chunking is non optimal as it may be too small or large and will have to have an overlap to ensure sentences aren't lost at a chunk boundary (10-20%)
- Semantic chunking: segment via logical boundaries like sentences and sections
- Context enriched chunking: additional metadata or summaries are added per chunk
- Ai driven dynamic chunking: use an LLM to chunk it up

![Figure 05]({{ '/assets/courses/cs329z-rag-explained/figure-05.png' | relative_url }})

- Contextual retrieval will use tokens from the query in the response, eg instead of saying 3% growth, will give the start and end absolute amount and then say 3% growth
- TF-IDF multiplies term frequency (TF = number of times term appears in document/ total words in document) by inverse document frequency (IDF = number of documents/ number of times term appears in corpus), this prioritises terms that appear commonly in one file but not others
- BM25 is an improved version of TF-IDF which introduces saturation, beyond a certain point, additonal counts of the term contribute less to the score [https://www.geeksforgeeks.org/nlp/what-is-bm25-best-matching-25-algorithm/](https://www.geeksforgeeks.org/nlp/what-is-bm25-best-matching-25-algorithm/)
- Contextual retrieval is achieved by adding the prompt to contextualise every chunk and concatenising it with the chunk, before being run through embedder and TF-IDF/BM25, MIPS can then find the bests chunk given a query

![Figure 06]({{ '/assets/courses/cs329z-rag-explained/figure-06.png' | relative_url }})

- Late chunking embeds the entire document without chunking and then splits it up chunks, this preserves more of the document level semantics which are lost in naive chunking

![Figure 07]({{ '/assets/courses/cs329z-rag-explained/figure-07.png' | relative_url }})

- Using a tree structure which embeds chunks, clusters them and recursively summarises the clusers is useufl for when the answer is spread across the document

![Figure 08]({{ '/assets/courses/cs329z-rag-explained/figure-08.png' | relative_url }})

![Figure 09]({{ '/assets/courses/cs329z-rag-explained/figure-09.png' | relative_url }})

- Sometimes representing the information as a graph is best, eg a knowledge graph
- Allows you to index across multiple modes and works well when answer is a graph like DNA
- Vector search: given a query vector return the top-k of N chunk vectors, however to do this exactly would require O(N*d) per query (d is dimesnion of vectors), and has to dot product every emebdding vector with query
- Aproximate nearest neighbour trades some recall for speed achieved via Inverted File Index (IVF): cluser the index, probe for nearest centroids, Product Quantisation (PQ): compress each vector into a shorter vector reducing d, HNSW: create a muti dimensional proximity graph, and greedily descent fro a coarse layer

![Figure 10]({{ '/assets/courses/cs329z-rag-explained/figure-10.png' | relative_url }})

- HNSW: insert one vector at a time , pick its top layer at random, most vectors will stay in layer 0, but some will be given chance to have higher layers, then link it to the M nearest neighbours at each level, and a link to another cluster so cluster doesn't get isolated

![Figure 11]({{ '/assets/courses/cs329z-rag-explained/figure-11.png' | relative_url }})

## Retreival

![Figure 12]({{ '/assets/courses/cs329z-rag-explained/figure-12.png' | relative_url }})

- In BM25 if a term makes up more than 50% of terms in corpus, it will have a negative score

![Figure 13]({{ '/assets/courses/cs329z-rag-explained/figure-13.png' | relative_url }})

- A higher K1 will allow more repeats before saturation

![Figure 14]({{ '/assets/courses/cs329z-rag-explained/figure-14.png' | relative_url }})

![Figure 15]({{ '/assets/courses/cs329z-rag-explained/figure-15.png' | relative_url }})

- Dense passage retreival can update the encoders using negative log softmax of the positive retrievals compared to the negative retrievals (p+) are positive retrievals for correct passage, (p-) are the negative retrievals for incorrect passage
- The loss calculates the probability that the positive passage (p+) is teh correct passage amongst all passages, it wants to make the correct positive much higher value than all the incorrect passages, and make it so the dot product with the passage being correct is as high as possible relative to the dot product with the incorrect passages, rewarding the correct passage and penalising the rest. In most examples only one correct passage

![Figure 16]({{ '/assets/courses/cs329z-rag-explained/figure-16.png' | relative_url }})

- Hit@k and Failed@k do not take into consideration place in top k, wheras nDCG@k uses the rank positions

![Figure 17]({{ '/assets/courses/cs329z-rag-explained/figure-17.png' | relative_url }})

- Hybrid search: as the two approaches (BM25 and DPR) faile differently, BM25 misses paraphrase and DPR misses literals like error codes, an approach is to run both retrievers and fuse the ranked lists,
- Reciprocal rank function will merge positions instead of raw scores

![Figure 18]({{ '/assets/courses/cs329z-rag-explained/figure-18.png' | relative_url }})

- Cross encoder uses 1 encoder for both query and passage, and can use attention across both to do further processing and get better embedding vectors

![Figure 19]({{ '/assets/courses/cs329z-rag-explained/figure-19.png' | relative_url }})

- Representation based similarity is very fast
- All to all interaction concatenats query and document and sends it through a network, hard to precompute and is more complicated and slow
- Later interaction will pass the query and the document through the generator like an LLm seperately and then do the innter product, can get the document pre processed and just run query through the network. For each token in the query output, finds the token in the document output that matches it best (highest inner product)

![Figure 20]({{ '/assets/courses/cs329z-rag-explained/figure-20.png' | relative_url }})

## Agents and RAG

![Figure 21]({{ '/assets/courses/cs329z-rag-explained/figure-21.png' | relative_url }})

- Agents can verify/evaluate outputs of RAG

![Figure 22]({{ '/assets/courses/cs329z-rag-explained/figure-22.png' | relative_url }})

- CRAG splits the retrieved documents into correct, ambigous, incorrect, and for ambiguous and incorrects adds extra context from web search, it then passes all of these into the generator
