# How to setup Giraffa build environment

  1. Download and install Maven:
```
wget http://apache.mesi.com.ar/maven/maven-3/3.0.4/binaries/apache-maven-3.0.4-in.tar.gz
tar -zxvf apache-maven-3.0.4-bin.tar.gz
sudo mv apache-maven-3.0.4 /usr/local
sudo mv apache-maven-3.0.4 /usr/local
sudo ln -s /usr/local/apache-maven-3.0.4/ /usr/local/maven
```
  1. Configure ∼/.bashrc, make sure that you have the following section in this file:
```
M2_HOME=/usr/local/maven
export M2=$M2_HOME/bin
export MAVEN_OPTS="-Xmx2g -XX:MaxPermSize=512m"
export PATH=$JAVA_HOME/bin:$M2_HOME/bin:$PATH
```
  1. Check that Maven is correctly setup
```
mvn -version
Apache Maven 3.0.4 (r1232337; 2012-01-17 00:44:56-0800)
```
  1. For further instructions refer to "Installation Instructions" on http://maven.apache.org/download.cgi
  1. Using Git, clone our repository: `git clone https://code.google.com/a/apache-extras.org/p/giraffa/`
  1. Check out trunk: `git checkout trunk`

# Giraffa build options

Giraffa is using using Maven as a build tool. Main pom.xml file is located in the giraffa directory. Here's a list of different options:

  * Build Giraffa and run all the tests:<br><br><code>mvn clean install</code> <br><br> <b>Note</b>: by default all test output is redirected to files under target/surefire-reports. If you want tests to output to console, then edit pom.xml file and set redirectTestOutputToFile=false, or set it during your maven command execution.<br><br>
<ul><li>Build Giraffa without tests<br><br> <code>mvn clean install -DskipTests</code><br><br>
</li><li>Build Giraffa Project site:<br><br> <code>mvn clean site</code> <br><br> When build is complete, you can access site at <code>${basedir}/target/site/index.html</code><br><br>
</li><li>Build Giraffa Site with Clover report:<br> <code>mvn -Pclover site</code><br><br>When build is complete, you can access site at <i><code>${basedir}/target/site/index.html</code></i>.<br> <b>Note:</b> You will need to place your <i><code>clover.license</code></i> file in <i><code>${user.home}/.m2/clover.license</code></i><br><b>WARNING!</b> Clover plugin instruments source files and and it should not be used for production!<br><br></li></ul>

<h1>How to run Giraffa demo (Embedded MiniCluster)</h1>

In demo mode, Giraffa will start embeded Hadoop MiniCluster, Hive, Web UI. You will be able to perform all supported operations through Giraffa Web Interface:<br>
<br>
<pre><code>mvn -Pwebdemo<br>
</code></pre>
<ul><li>Navigate to <a href='http://localhost:40010'>http://localhost:40010</a>.<br>
</li><li>Type "stop" in maven console to stop the demo server.</li></ul>

<h1>How to run Giraffa Standalone (Single-Node Cluster)</h1>

<ol><li>Copy hadoop-0.22.0 directory from unarchived download of Hadoop 0.22.0 to giraffa-standalone/target/giraffa-standalone/ directory and rename it to just "hadoop".<br>
</li><li>Copy hbase-0.94.1 directory from unarchived download of HBase 0.94.1 to giraffa-standalone/target/giraffa-standalone/ directory and rename it to just "hbase".<br>
</li><li>(The rest of the instructions assume the current directory is now giraffa-standalone/target/giraffa-standalone/)<br>
</li><li>Remove hadoop-core-<code>*</code>.jar from hbase/lib and copy hadoop/hadoop-<code>*</code>.jar files into hbase/lib.<br>
</li><li>Copy giraffa/lib/giraffa-standalone-VERSION-SNAPSHOT.jar to hbase/lib.<br>
</li><li>In hbase/conf, create an empty hdfs-site.xml and core-site.xml: <code>&lt;?xml version="1.0"?&gt;&lt;?xml-stylesheet type="text/xsl" href="configuration.xsl"?&gt;&lt;configuration&gt;&lt;/configuration&gt;</code>
</li><li>In hadoop/conf, modify hdfs-site.xml: <code>&lt;?xml version="1.0"?&gt;&lt;?xml-stylesheet type="text/xsl" href="configuration.xsl"?&gt;&lt;configuration&gt;&lt;property&gt;&lt;name&gt;fs.defaultFS&lt;/name&gt;&lt;value&gt;hdfs://localhost:9000&lt;/value&gt;&lt;/property&gt;&lt;/configuration&gt;</code>
</li><li>In hbase/conf, modify hbase-site.xml: <code>&lt;?xml version="1.0"?&gt;&lt;?xml-stylesheet type="text/xsl" href="configuration.xsl"?&gt;&lt;configuration&gt;&lt;property&gt;&lt;name&gt;hbase.rootdir&lt;/name&gt;&lt;value&gt;hdfs://localhost:9000/hbase&lt;/value&gt;&lt;/property&gt;&lt;property&gt;&lt;name&gt;hbase.coprocessor.master.classes&lt;/name&gt;&lt;value&gt;org.apache.giraffa.web.GiraffaWebObserver&lt;/value&gt;&lt;/property&gt;&lt;/configuration&gt;</code>
</li><li>Make sure environment variables HADOOP_HOME, HADOOP_COMMON_HOME, and HBASE_HOME are not set.<br>
</li><li>Do <code>giraffa/bin/giraffa namenode -format</code> command first, so NameNode and DataNode start up properly. If this is a re-attempt you want to delete all your /tmp/hadoop and /tmp/hbase directories and files.<br>
</li><li>Do <code>giraffa/bin/start-giraffa.sh</code> command.<br>
</li><li>Do <code>giraffa/bin/giraffa format</code> command to format Giraffa.<br>
</li><li>Do any <code>giraffa/bin/giraffa fs -[op]</code> command to create and access files in Giraffa, the same way as the <code>hadoop fs -[op]</code> command is used to access HDFS data.<br>
</li><li>(Optional) Run TestBlockManagement from Eclipse, which executes TestBlockManagement.main(). This will write and read file(s).<br>
</li><li>Use <code>giraffa/bin/stop-giraffa.sh</code> to stop the Giraffa cluster.</li></ol>

<h1>How to run Giraffa on a Cluster</h1>

<ol><li><b>NOTES:</b> This will set up a multinode Giraffa cluster by configuring the HDFS servers (NameNode and DataNodes), HBase servers (Master and RegionServers), and Giraffa Clients. You must know the hostnames of the nodes hosting these components, although they do not necessarily have to be unique. For example, in the Standalone Cluster, every component is hosted on the same node and therefore has the same hostname. However, there are restrictions: every component must be on the same LAN, there may be only one NameNode on the cluster, and there may be only one DataNode, RegionServer, and Master on a single node. In the following instructions, replace NAMENODE with the hostname of the node hosting the NameNode.<br>
</li><li><b>PREREQUISITES:</b> Follow steps 1 through 9 in "How to run Giraffa Standalone Cluster (Single-Node)" for every HDFS server, HBase server, and Giraffa Client. Ensure that <code>giraffa</code> is installed at the same location on each server. The rest of the instructions assume the current directory on each node is giraffa-standalone/target/giraffa-standalone.<br>
</li><li><b>CONFIGURATION:</b> The instructions below specify configuration files and map property names to values. These should be added or changed inside the <code>&lt;configuration&gt;&lt;/configuration&gt;</code> block of the files using the format: <code>&lt;property&gt;&lt;name&gt;NAME&lt;/name&gt;&lt;value&gt;VALUE&lt;/value&gt;&lt;/property&gt;</code>
<ol><li>HDFS Configuration: On every NameNode and DataNode:<br>
<ul><li>hadoop/conf/core-site.xml: fs.defaultFS => hdfs://NAMENODE:9000<br>
</li><li>hadoop/conf/hdfs-site.xml: fs.defaultFS => hdfs://NAMENODE:9000<br>
</li></ul></li><li>HDFS Configuration: On NameNode only:<br>
<ul><li>hadoop/conf/masters: (should contain just one line that says: NAMENODE)<br>
</li><li>hadoop/conf/slaves: (list each DataNode hostname, one per line)<br>
</li></ul></li><li>HBase Configuration: On every Master and RegionServer:<br>
<ul><li>hbase/conf/hbase-site.xml:<br>
<ul><li><code>hbase.rootdir =&gt; hdfs://NAMENODE:9000/hbase</code>
</li><li><code>hbase.cluster.distributed =&gt; true</code>
</li><li><code>hbase.zookeeper.quorum =&gt; NAMENODE</code>
</li></ul></li></ul></li><li>HBase Configuration: On Master only:<br>
<ul><li>hbase/conf/regionservers: (list each RegionServer hostname, one per line)<br>
</li></ul></li><li>Giraffa Configuration: On every Giraffa Client:<br>
<ul><li>giraffa/conf/core-site.xml:<br>
<ul><li><code>hbase.rootdir =&gt; hdfs://NAMENODE:9000/hbase</code>
</li><li><code>hbase.coprocessor.master.classes =&gt; org.apache.giraffa.web.GiraffaWebObserver</code>
</li><li><code>hbase.cluster.distributed =&gt; true</code>
</li><li><code>hbase.zookeeper.quorum =&gt; NAMENODE</code>
</li></ul></li></ul></li></ol></li><li><b>STARTING:</b>
<ol><li>Start HDFS. Complete the following on the NameNode:<br>
<ul><li>Run <code>giraffa/bin/giraffa namenode -format</code>. If this is a re-attempt, delete /tmp/hadoop and /tmp/hbase files first.<br>
</li><li>Run <code>hadoop/bin/start-dfs.sh</code>
</li></ul></li><li>Start HBase: Complete the following on the Master:<br>
<ul><li>Run <code>hbase/bin/start-hbase.sh</code>
</li></ul></li><li>Format Giraffa: Complete the following on the NameNode:<br>
<ul><li>Run <code>giraffa/bin/giraffa format</code>
</li></ul></li><li>Verify: To check that start-up has completed successfully, run <code>jps</code> on each HDFS and HBase server. The NameNode should have process NameNode and SecondaryNameNode. The Master should have process HMaster. Each DataNode should have process DataNode. Each RegionServer should have process HRegionServer. The SecondaryNameNode process is not necessary for Giraffa and may be killed manually.<br>
</li></ol></li><li><b>RUNNING:</b> Complete the following on a Giraffa Client:<br>
<ol><li>Do any <code>giraffa/bin/giraffa fs -[op]</code> command to create and access files in Giraffa, the same way as the <code>hadoop fs -[op]</code> command is used to access HDFS data.<br>
</li></ol></li><li><b>STOPPING:</b>
<ol><li>Run <code>hadoop/bin/stop-hbase.sh</code> on the Master<br>
</li><li>Run <code>hbase/bin/stop-dfs.sh</code> on the NameNode<br>
</li></ol></li><li><b>WEB UI:</b> Type HOSTNAME:PORT into the browser of any machine on the LAN to access the web UI of the following components (if this does not work, replace the hostname with the IP address, or alternatively, add the hostname/ip address pairs to your <code>hosts</code> file):<br>
<ul><li>NameNode: Port 50070<br>
</li><li>DataNode: Port 50075<br>
</li><li>Master: Port 60010<br>
</li><li>RegionServer: Port 60030</li></ul></li></ol>

<h1>YARN Setup</h1>
NOTE: YARN is not currently supported on any release; it is only unsupported on trunk.<br>
<br>
YARN setup in Giraffa is identical to YARN setup in HDFS, with the exception that configuration files and executables are in a different location. In giraffa/conf, notice the following files:<br>
<br>
<pre><code>yarn-env.sh<br>
yarn-site.xml<br>
mapred-env.sh<br>
mapred-site.xml<br>
</code></pre>

Edit these files as you normally would. They have been pre-configured to run Tera jobs from the mapreduce examples jar. A couple of notes:<br>
<br>
mapreduce.terasort.simplepartitioner is set to true. This is a configuration specific to the examples jar that ensures the distributed cache is not used. You should make sure that your jobs do not use the distributed cache as it requires currently unsupported features from Giraffa.<br>
<br>
yarn.application.classpath is set to the default value, with the addition of $GIRAFFA_CLASSPATH. This ensures that Yarn jobs run with a class path that includes Giraffa. Do not remove $GIRAFFA_CLASSPATH from here.<br>
<br>
Also notice the following files:<br>
<br>
<pre><code>capacity-scheduler.xml<br>
configuration.xsl<br>
container-executer.cfg<br>
</code></pre>

These files are identical to the ones normally found in the hadoop configuration directory. If it turns out you need any additional configuration files, drop them in this directory.<br>
<br>
In giraffa/bin, notice the following files:<br>
<br>
<pre><code>yarn-giraffa<br>
yarn-giraffa-daemon.sh<br>
</code></pre>

These are the Giraffa equivalents of the yarn and yarn-daemon.sh scripts you normally use to start jobs. For example, to start the resource manager and node manager, run:<br>
<br>
<pre><code>yarn-giraffa-daemon.sh start resourcemanager<br>
yarn-giraffa-daemon.sh start nodemanager<br>
</code></pre>

Then to run a teragen job from the examples jar, generating 10,000,000 rows in the directory “input”<br>
<br>
<pre><code>yarn-giraffa jar $HADOOP_HOME/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.0.5-alpha.jar teragen 10000000 input<br>
</code></pre>

<h1>Misc. Notes</h1>

<ul><li>Running the command <code>giraffa/bin/start-giraffa.sh</code> will create a 1 node Giraffa cluster. It starts up NameNode, DataNode, and then HBase, which starts a RegionServer, Master, and ZooKeeper.<br>
</li><li>Run hadoop/bin/hadoop-daemon.sh start namenode or hadoop/bin/hadoop-daemon start datanode to manually start a NameNode or DataNode on a server. Likewise, run hbase/bin/hbase start master or hbase/bin/hbase start RegionServer to manually start an HBase Master or Region Server.