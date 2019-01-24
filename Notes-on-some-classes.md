The design mentioned in the [tutorial](https://github.com/dice-group/REX/wiki) gives a decent overview. Still, it is worth noting which classes represent what. Though added the Javadoc comments in the respective classes, trying to mention the important interfaces/classes and their responsibilities,

- `ExampleGenerator` - Implementations expected to generate postive/negative examples. Primary implementation that generates example from IMDB is SimpleExampleGenerator.
- `CrawlIndex` - Represent the Lucene index meant to store the unstructured data(Crawled webpages) of the REX.
- `XPathLearner` - Interface that represents the XPath learner, which learns Xpaths from the saved pages in the index based on the positive examples provided. The primary implementation for REX is ALFREDXPathLearner.
- `URLCrawlerController` - One of the main classes, that crawls imdb and store the pages to CrawlIndex.