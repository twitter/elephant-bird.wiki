This page documents how to use Elephant-Bird with Hive.

# Overview

Elephant bird supports reading thrift structs stored as LZO B64 lines, or the binary file format. There are two classes you should be aware of:

* [HiveMultiInputFormat.java](https://github.com/kevinweil/elephant-bird/blob/master/src/java/com/twitter/elephantbird/mapred/input/HiveMultiInputFormat.java) - handles setting the TypeRef from metadata stored in the job conf, and provides an input format in the `mapred` namespace (core functionality is implemented in the `mapreduce` namespace, then wrapped).
* [ThriftSerDe.java](https://github.com/kevinweil/elephant-bird/blob/master/src/java/com/twitter/elephantbird/hive/serde/ThriftSerDe.java) - primarily extracts the actual thrift object from its Writable container.

# Hive Configuration

The following `hive-site.xml` property must be set for Elephant-Bird to work correctly.

    <property>
      <name>hive.input.format</name>
      <value>org.apache.hadoop.hive.ql.io.HiveInputFormat</value>
      <description>Hive uses a wrapping input format so each partition can be handled differently.
        The default CombineHiveInputFormat does not actually ask input formats for their splits,
        instead looks at the files themselves and attempts to optimize based on file size and
        location. We use HiveInputFormat to disable this optimization as we want our loaders
        to report their splits.
      </description>
    </property>

# Useful Hive DDL commands

The following assumes you already have a table created with a schema matching the serialization class. Making this easy is a possible future improvement.

Specify the input and output formats to use for the table. At this time only reading is supported.

    alter table alpaca
        set fileformat inputformat "com.twitter.elephantbird.mapred.input.HiveMultiInputFormat"
        outputformat "org.apache.hadoop.hive.ql.io.HiveIgnoreKeyTextOutputFormat";

Specify the SerDe and thrift class to deserialize records as.

    alter table alpaca
        set serde "com.twitter.elephantbird.hive.serde.ThriftSerDe"
        with serdeproperties ("serialization.class"="com.twitter.alpaca.gen.AlpacaEvent");

Now you can add partitions and run queries over your data readable by elephant bird.