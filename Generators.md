Generators extend Keras Sequence. Batch creation is done by **Batch Strategies**. Each strategy exposes a single method, **getBatch(generator, batchIndex)**. This methods returns a batch of data.

## Architecture
![](https://github.com/adhocmaster/DoodleForPicStory/raw/master/resources/generator.PNG)