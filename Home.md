# Release notes

## 21 April 2020 - Querqy 4.8.lucene810.0, 4.8.lucene800.0 and 4.8.lucene720.0, Querqy Core 3.6.0

- Add Number Unit Rewriter ([#72](https://github.com/renekrie/querqy/issues/72))
- Add suffix matching to Replace Rewriter ([#86](https://github.com/renekrie/querqy/issues/86))
 
## 27/29 February 2020 - Querqy 4.7.lucene810.0, 4.7.lucene800.0 and 4.7.lucene720.0

- First release to Maven Central [https://search.maven.org/search?q=querqy](https://search.maven.org/search?q=querqy)
- Allow configurations (rules.txt, ...) to be gzipped ([#77](https://github.com/renekrie/querqy/issues/77))

## 24 February 2020 - Querqy 4.6.lucene810.0

- Preparations for Maven Central repository:
    - group ID changed to `org.querqy` ([#73](https://github.com/renekrie/querqy/issues/73)) 
    - Removed deprecated `querqy-antlr`([#30](https://github.com/renekrie/querqy/issues/30))
- New `FieldAwareWhiteSpaceQuerqyParser`, which can handle field names in query strings

## 7 December - Querqy 4.5.lucene810.2 and 4.5.lucene800.1

- Bugfix: Purely negative queries not boosted ([#69](https://github.com/renekrie/querqy/issues/69)) 

## 23 November - Querqy 4.5.lucene800.0

Porting the changes from Querqy 4.5.lucene810.1 and 4.5.lucene810.0 (Solr 8.1) to Solr 8.0

## 18 November - Querqy 4.5.lucene810.1

- Bugfix: adding more than one `boost` parameter causes exception. (Fixed for Solr/Lucene 8.1.0 and later, but not for 8.0.0 yet).

## 12 November - Querqy 4.5.lucene810.0

- Adding a replace rewriter that allows to replace input terms ([#64](https://github.com/renekrie/querqy/issues/64)) 
- Rule selection now supports 'levels' when sorting/limiting rules.([#53](https://github.com/renekrie/querqy/issues/53)) 

## 5 August 2019 - Querqy 4.4.lucene810.1 and 4.4.lucene800.1

This release fixes a bug that could lead to no results for multi-term queries with 'minimum should match' set to 100%. ([#60](https://github.com/renekrie/querqy/issues/60))  

## 16 June 2019 - Querqy 4.4.lucene810.0

Querqy 4.4.lucene810.0 is compatible with Solr/Lucene 8.1.0 and 8.1.1. 

**If you are migrating from a Solr/Lucene version < 8.0.0, you will to re-test your search result orders. See [release note for Querqy 4.4.lucene800.0](https://github.com/renekrie/querqy/wiki#15-june-2019---querqy-44lucene8000) for details.**

* [#55](https://github.com/renekrie/querqy/issues/55): This Querqy version no longer includes com.jayway.jsonpath:json-path as part of the jar-with-dependency artefact as it is now provided by Solr.

## 15 June 2019 - Querqy 4.4.lucene800.0

Querqy 4.4.lucene800.0 is compatible with Solr/Lucene 8.0.0 only. 

**If you migrate from an earlier Solr/Lucene version, you will have to re-test your search result orders and possibly have to adjust boost factors in Querqy's common rules.** 

This is due to two changes in Lucene:

### Change in Lucene's BM25 Similarity scoring

By default, Lucene uses the BM25 similarity for scoring. As of version 8.0, Lucene now fully implements term index statistics, such as 'average field length', and uses them in BM25. That means that even if you were not using Querqy, you would have to retest your search result orders when migrating to Lucene/Solr 8. 

For example, the following change can be observed for the Edismax query parser:


```
Indexed documents (using WhitespaceTokenizer):

doc 1 { f1: "a" }
doc 2 { f1: "a" }
doc 3 { f2: "a" }
doc 4 { f3: "k a" }
doc 5 { f1: "a" }
doc 6 { f2: "y" }

query: q=a
       qf=f1 f2 f3
       defType=edismax

Search result
- prior to Solr 8: 
  doc 3, doc 1, doc 2, doc 5, doc 4

- from Solr 8:
  doc 3, doc 4, doc 1, doc 2, doc 5
  

```

### Negative scores not allowed in Lucene/Solr 8.0
 
The Lucene/Solr developers decided to no longer allow negative scores. This has been prerequisite for implementing a speedup of queries that don't need document counts (such as result counts or facets). All out-of-the-box scorers are now guaranteed to return a positive value and using negative boosts in custom scorers has become impossible by design. 

As a consequence, we had to change the implementation of UP/DOWN boosts in the Common Rules query rewriter. While the implementation prior to Solr/Lucene 8 just multiplied the positive or negative boost with the boost query score, the new implementation looks like this:

```
if (boost < 0):

   score = abs(boost) * (1f - (1f - 1f/(boost query score + 1f)))

else:

   score = abs(boost) * (1f - (1f/(boost query score + 1f)));
                        

```
where *boost* is the positive or negative boost factor and *boost query score* is the similarity score (default: BM25) of the boost query.

For negative boosts, this will add a positive score to documents that don't match the boost query. 

Given the same boost factor, the boosting effect will be weaker in the new Common Rules UP/DOWN implementation. 

The new implementation guarantees the following:

```
Given 

rules
  a =>
    DOWN(factor f1): x
    UP(factor f2 = f1): y
   
two documents
  doc 1: "a x y"
  doc 2: "a k l"

and 
  query=a

then the scores of doc 1 and doc 2 will be the same: UP and DOWN equal each
other out in doc 1, whereas for doc 2, these rules are not applicable as the
document contains neither x nor y.

```

 
 


