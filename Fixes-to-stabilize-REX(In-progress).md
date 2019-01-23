This contains the fixes that are tried in the effort to stabilize the REX. 

I am playing around with REX, I see a series of issue in following [this instruction](https://github.com/dice-group/REX/wiki/4---Run). Or while running `RexController`.

- I got the below error,
>org.h2.jdbc.JdbcSQLException: A file path that is implicitly relative to the current working directory is not allowed in the database URL "jdbc:h2:cache/sparql/sparql-cache;AUTO_RECONNECT=TRUE;AUTO_SERVER=TRUE". Use an absolute path, ~/name, ./name, or the baseDir setting instead. [90011-181]

  To fix the above issue, I had to add the prefix `./` for the values of member variables `org.aksw.rex.examplegenerator.SimpleExampleGenerator.cacheDirectory` and `org.aksw.rex.consistency.ConsistencyCheckerImpl.cacheDirectory`.

- After fixing the above, getting the below exception,

> Exception in thread "main" java.lang.RuntimeException: Deprecated; do not use
> 	at org.aksw.jena_sparql_api.cache.h2.CacheCoreH2._lookup(CacheCoreH2.java:235)
> 	at org.aksw.jena_sparql_api.cache.h2.CacheCoreH2.lookup(CacheCoreH2.java:205)
> 	at org.aksw.jena_sparql_api.cache.extra.CacheCoreExCompressor.lookup(CacheCoreExCompressor.java:56)
> 	at org.aksw.jena_sparql_api.cache.extra.CacheFrontendImpl.lookup(CacheFrontendImpl.java:96)
> 	at org.aksw.jena_sparql_api.cache.core.QueryExecutionCacheEx.doCacheResultSet(QueryExecutionCacheEx.java:97)
> 	at org.aksw.jena_sparql_api.cache.core.QueryExecutionCacheEx.execSelect(QueryExecutionCacheEx.java:204)
> 	at org.aksw.rex.examplegenerator.SimpleExampleGenerator.executeSelectQuery(SimpleExampleGenerator.java:421)
> 	at org.aksw.rex.examplegenerator.SimpleExampleGenerator.getMostProminentPositiveExamples(SimpleExampleGenerator.java:149)
> 	at org.aksw.rex.examplegenerator.SimpleExampleGenerator.getPositiveExamples(SimpleExampleGenerator.java:98)
> 	at org.aksw.rex.controller.RexController.run(RexController.java:144)
> 	at org.aksw.rex.controller.RexController.main(RexController.java:112)

It turns out to be that the class used by the existing code is deprecated. So made [this fix](https://github.com/kannangce/REX/commit/6d627f11caf6ff65c71bb75214337ebc6982ed0c) to get beyond this issue.

- Once the above issue is fixed, getting the below exception,
> Virtuoso 42000 Error The estimated execution time 278 (sec) exceeds the limit of 240 (sec).
To get around that error setup a [Virtuoso server](https://github.com/tenforce/docker-virtuoso) in my local and trying.

- Tried if it is possible to load the required data to local SPARQL server. That doesn't seems simple. So removed the [offset](https://github.com/kannangce/REX/commit/6fe06f1e51e810470bdcbd2b643558f57d5e4e6a#diff-e2a79e866db032a7b65bf22e5c92035c). This is a temporary patch and need to be fixed once having the flow ready.

- When running "RexController", it seemed like the lucene index(`org.aksw.rex.crawler.CrawlIndex.searchHTML(String)`) is not containing any data. Yet to analyze the unzipped file(`imdb-title-index.7z`).

- Tried running `org.aksw.rex.crawler.URLCrawlerController` to build the index of imdb. Got the error `Scheme 'https' not registered.` Fixed that by adding `config.setIncludeHttpsPages(true);`  in `URLCrawlerController`.

- To have the positive examples available in the lucene index, hardcoded the movies and director to the crawler and added those to index. Updated the imdb urls to `https` and tried running `RexController`, getting the issue,

> Caused by: java.lang.ClassNotFoundException: org.cyberneko.html.parsers.DOMParser

> 	at java.net.URLClassLoader.findClass(URLClassLoader.java:381)

> 	at java.lang.ClassLoader.loadClass(ClassLoader.java:424)

> 	at sun.misc.Launcher$AppClassLoader.loadClass(Launcher.java:349)

> 	at java.lang.ClassLoader.loadClass(ClassLoader.java:357)

> 	... 12 more

- Fixed the above issue by adding `nekohtml` dependency. Still, after running the `RexController` the output file `output.quad` is empty.

- As investigated further, the _Xpath Learnings_ given by `ALFREDXPathLearner` doesn't matches the Xpath of the any of the documents that have been stored.