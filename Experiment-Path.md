* Get an understanding of the components available by going through the [paper](https://svn.aksw.org/papers/2014/ISWC_REX/public.pdf). (You can keep this optional, and chose to learn by going through the execution of code as well. But go through the diagram in the paper at least.)
* Import the project in your IDE as a maven project.
* The dependencies will be retrieved automatically.
* Build the content of local Lucene index by running `org.aksw.rex.crawler.URLCrawlerController`. This contains the hardcoded values for the positive examples that are being fetched from the DBPedia. (If no pages in the index matches the positive examples, we will get _only_ the logs **...got 0 documents.** while running `RexController`).
* Once the index is built, run `RexController` to generate the triplets.

**Note:** Currently the tool is not stable yet and the fixing path is being tracked [here](https://github.com/kannangce/REX/wiki/Fixes-to-stabilize-REX(In-progress)).