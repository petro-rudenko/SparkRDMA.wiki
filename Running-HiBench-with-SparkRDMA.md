[HiBench](https://github.com/intel-hadoop/HiBench) is a big data benchmark suite.

1. [Build HiBench.](https://github.com/intel-hadoop/HiBench/blob/master/docs/build-hibench.md)
2. [Configure hadoop and spark](https://github.com/intel-hadoop/HiBench/blob/master/docs/run-sparkbench.md).
3. Add to `spark.conf`:
```
spark.driver.extraClassPath /PATH/TO/spark-rdma-2.0-for-spark-SPARK_VERSION-jar-with-dependencies.jar
spark.executor.extraClassPath /PATH/TO/spark-rdma-2.0-for-spark-SPARK_VERSION-jar-with-dependencies.jar
spark.shuffle.manager org.apache.spark.shuffle.rdma.RdmaShuffleManager
spark.shuffle.compress false
spark.shuffle.spill.compress false
```
4. To get the best performance for both vanilla spark and SparkRDMA on Terasort workload set:
```
hibench.default.map.parallelism 1000
hibench.default.shuffle.parallelism 7000
```
