**YABench** uses configuration files (`config.json`) to define experiments. Based on defined parameters in `config.json` an experiment is executed. The following paragraph describes all currently supported parameters which can be used in a configuration file. See an example [here](https://github.com/YABench/yabench-one/blob/master/Experiment_1/csparql/config.json).

Parameters can be divided into two groups: First, there are [overall parameters](https://github.com/YABench/yabench/wiki/Experiment-configuration-file#overall-parameters), which manage the general flow of an experiment. Second, there are [stream generator specific parameters](https://github.com/YABench/yabench/wiki/Experiment-configuration-file#stream-generator-dependent-parameters), which influence the way streams are generated. Customized stream generators can be implemented, which make use of their own parameters.

# Overall parameters

* `generator`: Defines which stream generator to use. The name is the class name of an extension of the [Stream Generator Abstract Class](https://github.com/YABench/yabench/blob/master/yabench-generator/src/main/java/io/github/yabench/streams/AbstractStreamGenerator.java) which we provide. Example value: _SG1_ (see implementation [here](https://github.com/YABench/yabench/blob/master/yabench-generator/src/main/java/io/github/yabench/streams/SG1.java))

* `vars`: This section in the configuration file contains key-value pairs which are used to fill placeholders in the [query templates](https://github.com/YABench/yabench-one/blob/master/Experiment_1/csparql/engine.query) with the defined actual values when running an experiment. This is used primarily to place _FILTER_, _WINDOW SIZE_, or _WINDOW SLIDE_ parameters in a query. An exception is the key _WPOLICY_. Currently its value can be either _onwindowclose_ or _oncontentchange_. This value is used by the oracle in order to know which report strategy to apply.

* `boxplots` [_true | false_ (default)]: If set to _true_, the oracle will produce boxplots for precision, recall, and delay measurements in a separate file named `BOXPLOTS_<testname>`. The boxplots can be visualized in the [reporting application](http://yabench.github.io/yabench-reports/#/). This parameter only works if the number of defined runs (see next parameter) is greater than one. Else it does not make sense to generate boxplots.

* `runs` [_integer number_ (default = 1)]: This parameter defines how many runs of each test shall be made. Having multiple runs of the same test increases the validity of the resulting measurements and reduces the influence of random effects on the measurements.

* `enginename` [_string_ (default = unknown)]: This parameter is used to provide the engine name in the first line of result files. Consecutively, this name is used for labelling output graphs when using the yabench-reports web application to visualize the results.

* `graceful` [_true | false_ (default)]: If set to _true_, the oracle becomes aware of window border shifts which occur due to slight delays during run time. Applying this mode results in higher precision and recall values and may reveal unknown issues of examined engines. More info [here](https://github.com/YABench/yabench-one/blob/master/Experiment_4/README.md).

* `duration` [_integer number_ + _s_ | _m_ | _h_]: This parameter defines how long one run of a test should last.

* `tests`: This section of the file contains separate test definitions. Hence, each experiment consists of different (at least one) test definitions. Each test definition can redeclare parameters, which were defined previously in the upper level of the file. If this is done, the previously defined parameters are overridden by the definitions in the test. 

  * `name` [_arbitrary string_]: Each test has a name. The name is used for naming the output files, i.e., `ORACLE_<testname><run>` (oracle results), `P_<testname><run>` (performance measurements), and `BOXPLOTS_<testname>` (`<run>` declares which testrun the output file corresponds to, if the run parameter is greater than one).



# Stream generator dependent parameters

The following parameters are specific to our custom implementation of a stream generator, namely _SG1_, which can be seen [here](https://github.com/YABench/yabench/blob/master/yabench-generator/src/main/java/io/github/yabench/streams/SG1.java).

* `seed`: A seed number which is used to generate a random normal distribution. The distribution is responsible for varying the time of the initial observation of a sensor. This ensures that not all sensors take their first measurements at time t = 0. Using the same seed, always produces the same random distribution, which makes an experiment reproducible.

* `interval` [_integer number_ + _s_ | _m_ | _h_]: This parameter defines the duration between two measurements of one sensor.

* `stations` [_integer number_]: This parameter defines how many stations shall be simulated in the streaming scenario.

* `min_temp` [_integer number_]: This parameter defines the minimum temperature of generated temperature observations.

* `max_temp` [_integer number_]: This parameter defines the maximum temperature of generated temperature observations.