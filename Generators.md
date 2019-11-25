Generators extend Keras Sequence. Batch creation is done by **Batch Strategies**. Each strategy exposes a single method, **getBatch(generator, batchIndex)**. This methods returns a batch of data.

## Architecture
![](https://github.com/adhocmaster/DoodleForPicStory/raw/master/resources/generator.PNG)

## Batch Strategies:
We implemented two strategies. One chooses a set of random classes with item frequency. The other one restricts number of classes per batch to 3, to reduce data file access. Generators also cache some data.