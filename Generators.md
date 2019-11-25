Generators extend Keras Sequence. Batch creation is done by **Batch Strategies**. Each strategy exposes a single method, **getBatch(generator, batchIndex)**. This methods returns a batch of data.

## Architecture
![](resources/generator.PNG)