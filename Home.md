**YABench** is a benchmarking framework for RDF Stream Processing engines, such as [C-SPARQL](http://streamreasoning.org/download) and [CQELS](https://code.google.com/p/cqels/).

## Installing
First of all, you need to make sure that the following software are installed in your system:
* Java SE 8 or higher,
* Python 3 with [psutil](https://github.com/giampaolo/psutil) module.

Then you're ready to download the `.zip` file from the [latest release](https://github.com/YABench/yabench/releases/latest) and unzip it.

That's it. The framework is ready to stress the engines! :)

## Visualisation the results
To improve the readability of the benchmarking results we built a small web application which you can run locally. The results are recorded in `results` folder in the same folder where `config.json` is located.

After you run a test suite, the corresponding `results` folder will contains the following two files:
* `ORACLE_<name of a test>` which is the oracle results with precision/recall and etc,
* `P_<name of a test>` which is the performance results with the consumption of the memory, CPU and etc.

To run the web application, you need to open `index.html` from `yabench-reports` folder with your favourite browser. And load these two files through **Browse** buttons at the top-left corner.