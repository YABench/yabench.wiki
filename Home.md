**YABench** is a benchmarking framework for RDF Stream Processing engines, such as [C-SPARQL](http://streamreasoning.org/download) and [CQELS](https://code.google.com/p/cqels/).

## Installing
First of all, you need to make sure that the following prerequisites are installed on your system:
* Java SE 8 or higher,
* Python 3 with the [psutil](https://github.com/giampaolo/psutil) module.

Then you're ready to download the `.zip` file from the [latest release](https://github.com/YABench/yabench/releases/latest) and unzip it.

That's it. The framework is ready to stress the engines! :)

## Visualizing results
To improve readability of the benchmarking results we built a small web application which you can run locally or use the version published [online](http://yabench.github.io/yabench-reports). The results are recorded in the `results` folder in the same folder where `config.json` is located.

After you run a test suite, the corresponding `results` folder will (among others) contain the following two files:
* `ORACLE_<name of a test>` which contains the oracle results with precision/recall metrics, etc.
* `P_<name of a test>` which contains performance metrics (memory consumption, cpu usage, etc.)

To run the web application locally, you need to open `index.html` from the `yabench-reports` folder with your favourite browser (tested on Firefox). And load these two files via the **Browse** buttons at the top-left corner.

### Examples

An example of the chart with precision and recall values per window, borders of the ideal windows calculated by the oracle:
![Precision and Recall / Window](http://yabench.github.io/yabench-one/Experiment_1/csparql/ORACLE_small_pr.png)

An example of the chart with the window and result size, and delay per window:

![Window and Result size, and Delay per Window](http://yabench.github.io/yabench-one/Experiment_1/csparql/ORACLE_small_delay.png) 

An example of the chart with the performance metrics, such as CPU, Memory, Threads:

![Performance metrics (CPU, Memory, Threads)](http://yabench.github.io/yabench-one/Experiment_1/csparql/P_small.png)

Also the application allows you to export the charts in several possible formats such as PNG, SVG, PDF, etc. More you can print each individual chart directly from the application.