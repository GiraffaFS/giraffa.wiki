# How to setup Giraffa build environment

#### 1. (Optional) Download and install Gradle 2.5 or later:
```
wget https://services.gradle.org/distributions/gradle-2.5-all.zip
unzip gradle-2.5-all.zip
sudo mv gradle-2.5 /usr/local
sudo ln -s /usr/local/gradle-2.5/ /usr/local/gradle
```
Configure ∼/.bashrc, make sure that you have the following section in this file:
```
GRADLE_HOME=/usr/local/gradle
export PATH=$JAVA_HOME/bin:$GRADLE_HOME/bin:$PATH
```
Check that Gradle is correctly setup
```
gradle -version
> ------------------------------------------------------------
> Gradle 2.5
> ------------------------------------------------------------

> Build time:   2015-07-08 07:38:37 UTC
> Build number: none
> Revision:     093765bccd3ee722ed5310583e5ed140688a8c2b

> Groovy:       2.3.10
> Ant:          Apache Ant(TM) version 1.9.3 compiled on December 23 2013
> JVM:          1.7.0_09 (Oracle Corporation 23.5-b02)
> OS:           Mac OS X 10.8.5 x86_64
```

#### 2. Download and install Google Protocol Buffers 2.5.0
Get the file from:<br/>
https://github.com/google/protobuf/releases/download/v2.5.0/protobuf-2.5.0.tar.gz<br/>
Refer installation guide from [Protobuf Git] (https://github.com/google/protobuf)<br/>
Please note the default install location may not working to Mac users. In that case, users need follow 
README's instruction to change install location.<br/>
Check that Protobuf compiler is correctly setup
```
protoc --version
libprotoc 2.5.0
```

#### 3 Get codes from Git repository
Using Git, clone our repository:<br/>
```
git clone https://github.com/GiraffaFS/giraffa.git
```
Check out trunk:
```
git checkout trunk
```

# Giraffa build options

Giraffa is built using Gradle as a build tool. Main build.gradle file is located in the giraffa directory. Here's a list of different options:

  * Build Giraffa distro and run all the tests:
<br/><code>./gradlew clean build tar</code> <br/><br/>
<b>Note</b>: by default all test output is redirected to files under build/test-reports. If you want tests to output to console, then edit `build.gradle` file and set `redirectTestOutputToFile=false`, or set it during your gradle command execution.
<br/> <b>Output</b>: The installation will generate the folder `giraffa/giraffa-standalone/build/distributions`. Inside there will be a tar.gz distribution of Giraffa as a standalone demo. Untar this file anywhere in your system and follow the 
[Giraffa Setup](../wiki/How-to-Setup,-Build,-and-Use-Giraffa#giraffa-setup)
instructions below to configure and run the client.<br/>
  * Build Giraffa without tests<br/>
<code>./gradlew clean build -x test</code><br/>
  * Build Giraffa jars<br/>
<code>./gradlew clean assemble -x test</code><br/>
  * Generate Eclipse projects<br/>
<code>./gradlew eclipse -x test</code><br/>
  * Build Giraffa with code coverage<br/>
<code>./gradlew clean build jacocoTestReport</code><br/>
  * Build Giraffa for standalone demo<br/>
<code>./gradlew clean assemble tar</code><br/>
  * Run Giraffa WebUI demo (port 40010)<br/>
<code>./gradlew -PmainClass=org.apache.giraffa.web.GiraffaWebDemoRunner execute</code><br/>

# Giraffa Setup

This section describes single-node Giraffa cluster setup.<br/>
Requirements. See also [Requirements](../wiki/Introduction-and-requirements-for-Giraffa#requirements) section.
* Java 7 or Java 8
* Hadoop 2.5.1
([Download here](http://archive.apache.org/dist/hadoop/common/hadoop-2.5.1/hadoop-2.5.1.tar.gz))
* HBase 1.0.1
([Download here](http://archive.apache.org/dist/hbase/hbase-1.0.1/hbase-1.0.1-bin.tar.gz))
* Giraffa 0.3.0
([Download here](https://github.com/GiraffaFS/giraffa/releases/download/release_0.3.0/giraffa-standalone-0.3.tgz))

Giraffa runs on top of HBase and HDFS. Thus, you should first set up your cluster to run HBase with HDFS as you normally would. See below for instructions on doing this:<br/>

1. Unpack Hadoop, HBase, and Giraffa into `hadoop/`, `hbase/`, and `giraffa/` directories, respectively.
   <br/>These location will be referred to as `HADOOP_HOME`, `HBASE_HOME`, and `GIRAFFA_HOME`.
    * Set variable<br/>
     `export JAVA_HOME = /usr/java/default/`
2. Configure Hadoop:
    * In `$HADOOP_HOME/etc/hadoop/core-site.xml` set<br/>
      `fs.defaultFS = hdfs://localhost:8020`
    * In `$HADOOP_HOME/etc/hadoop/hdfs-site.xml` set<br/>
      `dfs.namenode.name.dir = file:///.../data/hdfs/name`<br/>
      `dfs.datanode.data.dir = file:///.../data/hdfs/data`
3. Configure HBase:
    * In `hbase/conf/hbase-site.xml` set <br/>
      `hbase.rootdir = hdfs://localhost:8020/hbase`<br/>
      `hbase.tmp.dir = data/hbase`<br/>
      `hbase.cluster.distributed = false`<br/>
      `hbase.coprocessor.master.classes = org.apache.giraffa.web.GiraffaWebObserver`<br/>
      `hbase.zookeeper.quorum = localhost`
    * Copy `$GIRAFFA_HOME/conf/giraffa-default.xml` into `$HBASE_HOME/conf/`
    * Copy `$GIRAFFA_HOME/conf/core-site.xml` under a new name `$HBASE_HOME/conf/giraffa-site.xml`
      <br/>`giraffa-site.xml` is used by Giraffa WebUI, which is hosted by HBase
4. Configure Giraffa:
    * In `$GIRAFFA_HOME/conf/conf/giraffa-env.sh` set variables<br/>
     `export HADOOP_HOME=".../hadoop/"`<br/>
     `export HBASE_HOME=".../hbase/"`<br/>
     `export GIRAFFA_ROOT_LOGGER=INFO,RFA`
5. Format HDFS NameNode: `bin/giraffa namenode -format`
6. Start Giraffa in pseudo-distributed mode: `bin/start-giraffa.sh`. You should see the following processes running: NameNode, DataNode, HMaster.
7. Format Giraffa: `bin/giraffa format`.
8. Run Giraffa CLI commands: `bin/giraffa fs -ls /`<br/>
Giraffa CLI commands run identical to the Hadoop CLI commands`hadoop fs -[op]`, and are used to access data in Giraffa file system.
9. Check Giraffa WebUI at `http://localhost:40010`

<h1>YARN Setup</h1>
YARN is configured and run the usual way with the exception that configuration files are placed in the Giraffa configuration directory and wrappers are used to launch the daemons and client: <code>yarn-giraffa-daemon.sh</code> launches <code>yarn-daemon.sh</code> and <code>yarn-giraffa</code> launches <code>yarn</code>.<br/>
</li><li>Use bin/yarn-giraffa-daemon.sh to start the YARN daemons:

1. Launch the ResourceManager: `bin/yarn-giraffa-daemon.sh start resourcemanager`
2. Launch the NodeManager: `bin/yarn-giraffa-daemon.sh start nodemanager`. You should have the following processes running: NameNode, DataNode, HQuorumPeer, HMaster, HRegionServer, ResourceManager, NodeManager.

<li>Use bin/yarn-giraffa to run the YARN client:

1. Run TeraGen:<br/> `bin/yarn-giraffa jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.5.1.jar teragen 10000000 /teragen`<br/>
2. Run TeraSort:<br/> `bin/yarn-giraffa jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.5.1.jar terasort /teragen /terasort`<br/>
3. Run TeraValidate:<br/> `bin/yarn-giraffa jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.5.1.jar teravalidate /terasort /teravalidate`<br/>

</blockquote></li><li>Additional Notes:<br/>
<ul><li>In conf/mapred-site.xml, mapreduce.terasort.simplepartitioner is set to true. This is a configuration specific to the examples jar that ensures the distributed cache is not used. You should make sure that your jobs do not use the distributed cache as it requires currently unsupported features from Giraffa.<br/>
</li><li>In conf/yarn-site.xml, yarn.application.classpath is set to the default value, with the addition of $GIRAFFA_CLASSPATH. This ensures that Yarn jobs run with a class path that includes Giraffa. Do not remove $GIRAFFA_CLASSPATH from here.</li></ul></li></ol>

<h1>HDFS Setup</h1>
<ol><li>Navigate to your HDFS installation directory. Below, replace NAMENODE_HOST with the hostname of the NameNode and replace DATANODEX_HOST with the hostname of DataNode X.<br/>
</li><li>On all nodes, modify etc/hadoop/core-site.xml:<br/>
<pre><code>&lt;?xml version="1.0"?&gt;&lt;?xml-stylesheet type="text/xsl" href="configuration.xsl"?&gt;<br/>
&lt;configuration&gt;<br/>
  &lt;property&gt;<br/>
    &lt;name&gt;fs.defaultFS&lt;/name&gt;<br/>
    &lt;value&gt;hdfs://NAMENODE_HOST:9000&lt;/value&gt;<br/>
  &lt;/property&gt;<br/>
&lt;/configuration&gt;<br/>
</code></pre>
</li><li>On NameNode, modify etc/hadoop/slaves:<br/>
<pre><code>DATANODE1_HOST<br/>
DATANODE2_HOST<br/>
DATANODE3_HOST<br/>
...<br/>
</code></pre>
</li><li>On NameNode, format NameNode:<br/>
<blockquote><code>bin/hdfs namenode -format</code>
</blockquote></li><li>On NameNode, start HDFS services:<br/>
<blockquote><code>sbin/start-dfs.sh</code></blockquote></li></ol>

<h1>HBase Setup</h1>
<ol><li>Navigate to your HBase installation directory. Below, replace NAMENODE_HOST with the hostname of the NameNode, MASTER_HOST with the hostname of HBase Master, and REGIONSERVERX_HOST with the hostname of RegionServer X.<br/>
</li><li>On all nodes, modify conf/hbase-site.xml:<br/>
<pre><code>&lt;?xml version="1.0"?&gt;&lt;?xml-stylesheet type="text/xsl" href="configuration.xsl"?&gt;<br/>
&lt;configuration&gt;<br/>
  &lt;property&gt;<br/>
    &lt;name&gt;hbase.rootdir&lt;/name&gt;<br/>
    &lt;value&gt;hdfs://NAMENODE_HOST:9000/hbase&lt;/value&gt;<br/>
  &lt;/property&gt;<br/>
  &lt;property&gt;<br/>
    &lt;name&gt;hbase.cluster.distributed&lt;/name&gt;<br/>
    &lt;value&gt;true&lt;/value&gt; (set to 'false' to run in pseudo-distributed mode, i.e. with only one host)<br/>
  &lt;/property&gt;<br/>
  &lt;property&gt;<br/>
    &lt;name&gt;hbase.zookeeper.quorum&lt;/name&gt;<br/>
    &lt;value&gt;NAMENODE_HOST&lt;/value&gt;<br/>
  &lt;/property&gt;<br/>
&lt;/configuration&gt;<br/>
</code></pre>
</li><li>On all nodes, create conf/core-site.xml:<br/>
<pre><code>&lt;?xml version="1.0"?&gt;&lt;?xml-stylesheet type="text/xsl" href="configuration.xsl"?&gt;<br/>
&lt;configuration&gt;<br/>
&lt;/configuration&gt;<br/>
</code></pre>
</li><li>On all nodes, create conf/hdfs-site.xml:<br/>
<pre><code>&lt;?xml version="1.0"?&gt;&lt;?xml-stylesheet type="text/xsl" href="configuration.xsl"?&gt;<br/>
&lt;configuration&gt;<br/>
&lt;/configuration&gt;<br/>
</code></pre>
</li><li>On Master, modify conf/regionservers:<br/>
<pre><code>REGIONSERVER1_HOST<br/>
REGIONSERVER2_HOST<br/>
REGIONSERVER3_HOST<br/>
...<br/>
</code></pre>
</li><li>On Master, start HBase services:<br/>
<blockquote><code>bin/start-hbase.sh</code></blockquote></li></ol>

<h1>Misc. Notes</h1>

<ul><li>Running the command <code>bin/start-giraffa.sh</code> will create a 1 node Giraffa cluster. It starts up NameNode, DataNode, and then HBase, which starts a RegionServer, Master, and ZooKeeper. Run <code>bin/giraffa namenode -format</code> first to format the NameNode.