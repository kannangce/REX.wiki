This contains the fixes that are tried in the effort to stabilize the REX. Part of it is documented [here](https://github.com/dice-group/REX/issues/2). 

- For the SPARQL error mentioned in the issue, tried if it is possible to load the required data to local SPARQL server. That doesn't seems simple. So removed the [offset](https://github.com/kannangce/REX/commit/6fe06f1e51e810470bdcbd2b643558f57d5e4e6a#diff-e2a79e866db032a7b65bf22e5c92035c). This is a temporary patch and need to be fixed once having the flow ready.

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