**YABench** is a benchmarking framework for RDF Stream Processing engines, such as [C-SPARQL](http://streamreasoning.org/download) and [CQELS](https://code.google.com/p/cqels/).

## Installing

At this moment to use the framework you need to build it from source code and install additional Python modules in your system. _(Later we want to publish pre-build .jar files)_

First of all, you need to clone the repository and make sure that the following software are installed in your system:
* [Maven](https://maven.apache.org/),
* Java 8 or higher,
* Python 3 with [psutil](https://github.com/giampaolo/psutil) module.

Now you should be ready to build the framework from source code.

In the folder where you've cloned the repository execute Maven command:
```
mvn clean install -DskipTests=true
```
That's it. The framework is ready to stress the engines! :)
