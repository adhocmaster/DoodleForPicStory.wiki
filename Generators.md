## Purpose
We created generators so that doogle training can be done in machines which cannot hold the whole dataset in memory. So, we partially cache the data. We also wanted to implement different types of batch generator strategies. The quickdraw dataset comes in files and each file has data for a single class only. So, data shuffling techniques get complex. Our generators abstracts away the shuffling techniques to strategies.

Generators extend Keras Sequence. Batch creation is done by **Batch Strategies**. Each strategy exposes a single method, **getBatch(generator, batchIndex)**. This methods returns a batch of data.


## Architecture
![](https://github.com/adhocmaster/DoodleForPicStory/raw/master/resources/generator.PNG)

## Batch Strategies:
We implemented two strategies. One chooses a set of random classes with item frequency. The other one restricts number of classes per batch to 3, to reduce data file access. Generators also cache some data.