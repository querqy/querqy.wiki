**The below information is outdated. Querqy versions for older Solr versions used to be distributed via Bintray, who have changed their services. As migrating packages for old Solr versions didn't seem worth the effort for us, old Querqy packages can no longer be downloaded.**

**We still keep available the information below to give you an idea what Solr versions used to be covered by Querqy. If required, you should still be able to build a package from the corresponding Git tag or branch.**


The Querqy versions listed below are *no longer maintained*.

General: Querqy versions 1.x.x work with Solr 4.10.x, while Querqy versions 2.x.x require Solr 5, and Querqy versions 3.x.x map to Solr 6.

Starting from Querqy v4 / Solr/Lucene 7 the naming scheme is ``<Querqy major.minor version>.<Lucene/Solr version>.<bugfix version>``.


Detailed Solr version mapping:


|Solr version|Querqy version    |  |
|----|-----------|-------------|
|7.1.0| 4.1.lucene700.0||
|7.0.x| 4.1.lucene700.0||
|6.6.x| 3.5.x||
|6.5.x| 3.4.x||
|6.4.1, 6.4.2| 3.4.x||
|6.4.0| 3.3.x||
|6.3.x| 3.2.x||
|6.2.x| 3.2.x||
|6.1.x| 3.1.x||
|6.0.x| 3.0.x||
|5.5.x| 2.10.x||
|5.4.x| 2.9.x||
|5.3.x| 2.8.x||
|5.2.x| - |no release version, but see version branch solr_5_2_1 |
|5.1.0| 2.6.x to 2.7.x||
|5.0.0| 2.0.x to 2.5.x||

You can download a .jar file that includes Querqy and all required dependencies from Bintray: [https://bintray.com/renekrie/maven/querqy-for-lucene](https://bintray.com/renekrie/maven/querqy-for-lucene) (Files - querqy/querqy-solr/\<version\>/querqy-solr-\<version\>-jar-with-dependencies.jar) and simply put it into [Solr's lib folder](https://cwiki.apache.org/confluence/display/solr/Lib+Directives+in+SolrConfig).

Please check the Bintray package [https://bintray.com/renekrie/maven/querqy](https://bintray.com/renekrie/maven/querqy) for Querqy core artifacts and Querqy versions prior to 2.7.4 (Solr 5.1), 2.8.4 (Solr 5.3), 2.9.5 (Solr 5.4), 2.10.4 (Solr 5.5), 3.0.3 (Solr 6.0).



