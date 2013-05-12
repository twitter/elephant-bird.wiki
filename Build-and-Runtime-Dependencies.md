
Starting with version 4.0 Elephant-Bird defines majority of its dependencies in maven [provided scope](http://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#Dependency_Scope). As a result these dependencies are not trasitively pulled by application that depend on Elephant-Bird modules.
Almost all the time, projects define their dependencies for Hadoop, Pig, etc and end up exluding these libraries from Elephant-Bird transitive dependencies. These libraries are normally provided by by execution environment. E.g. `pig` command sets up all the libraries for Pig.

The following are some of the libraries required by Elephant-Bird moduled at runtime. [`pom.xml`](/kevinweil/elephant-bird/blob/master/pom.xml) lists actual versions, though Elephant-bird does not have strict dependency on specific versions.

1. hadooop-client
1. hadoop-lzo
1. pig (for _elephant-bird-pig_)
1. cascading (for _elephant-bird-cascading_)
1. hive (for _elephant-bird-hive_)
1. hcatalog (for _elephant-bird-hive_)


