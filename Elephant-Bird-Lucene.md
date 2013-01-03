# Overview
Elephant-Bird has two lucene modules:
* `elephant-bird-lucene` which contains
** `LuceneIndexOutputFormat` for creating lucene indexes in HDFS from a MR job
** `LuceneIndexInputFormat` for querying lucene indexes in HDFS from a MR job
** `HdfsMergeTool` for merging lucene indexes in HDFS
* `elephant-bird-pig-lucene`
** `LuceneIndexStorage` which wraps `LuceneIndexOutputFormat`
** `LuceneIndexLoader` which wraps `LuceneIndexInputFormat`