# Introduction

Giraffa is a distributed, highly scalable file system, which is aimed to be able to:

  * Support millions of concurrent clients
  * Store hundreds of billions of objects
  * Maintain Exabyte total storage capacity

Giraffa is utilizing features of HDFS and HBase in order to scale both the data storage and its metadata.
Giraffa keeps directories, files, and blocks in a single HBase table distributed across Region Servers, while file data are stored in blocks on HDFS DataNodes.

# Requirements

In order to use and develop Giraffa, you will need to install Java 7 (Java 8 has not been tested).
  * Java can be downloaded from: http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html

Giraffa is using Maven 3.2.3 as a build system:

  * Maven can be downloaded from: http://maven.apache.org/download.cgi
  * Please follow "Installation Instructions" on download page to setup Maven on your environment.

Giraffa currently runs using hbase-0.95.2-hadoop2 and hadoop-2.0.5-alpha. The links below are Apache mirror links to places to download them.
  * HBase 0.95.2-hadoop2 can be downloaded from: http://archive.apache.org/dist/hbase/hbase-0.95.2/hbase-0.95.2-hadoop2-bin.tar.gz
  * Hadoop 2.0.5-alpha can be downloaded from: http://archive.apache.org/dist/hadoop/common/hadoop-2.0.5-alpha/hadoop-2.0.5-alpha.tar.gz

Like Hadoop, Giraffa uses Google Protocol Buffers to generate some intermediate java file.<br>
Please refer to [Protobuf Git](https://github.com/google/protobuf) for installation guidance.
  * Currently Giraffa uses Google Protocol Buffers 2.5.0, which can be downloaded from: https://github.com/google/protobuf/releases/download/v2.5.0/protobuf-2.5.0.tar.gz

It is recommended you run Giraffa on a Linux distribution. Windows with Cygwin, and Mac, are also working.

# Optional Extras

It is highly recommended that you use Eclipse to work on Giraffa because it comes with Maven and Git, which you will need in order to build Giraffa and to contribute source code.
  * Eclipse can be downloaded from: http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/junor
  * Importing Maven Project in Eclipse: http://books.sonatype.com/m2eclipse-book/reference/creating-sect-importing-projects.html

If you choose not to use Eclipse, you may need to download Git separately. You will need to follow their own installation directions, however.
  * Git can be downloaded from: http://git-scm.com/downloads

For some people, it may be better to run Giraffa on a virtual machine with a Linux distribution. (Note: you may need to create an account with VMware in order to download from them).
  * VMware can be downloaded from:  https://my.vmware.com/web/vmware/downloads
  * Ubuntu can be downloaded from: http://www.ubuntu.com/download/desktop

You will need to install either the VMware Player, Fusion, or Workstation to start. It is recommended to just download the VMware Player. It is also recommended to use Ubuntu for the operating system of the virtual machine, but you may choose to use another distribution. Any version should work.

If you want a quick-start with a VM that already has Ubuntu 11.04 and Giraffa with HBase 0.94.1 and Hadoop 0.22.0, you can also our ready-to-go Ubuntu VM.
  * Quick-start VM can be downloaded from: https://dl.dropbox.com/u/42476456/GiraffaVM.rar

Just extract it to your "My Virtual Machines" folder and use the VMware Player to start it. It may be out-dated by the time you begin using it. Make sure to do a `git pull` or possibly re-clone in order to get the latest source code.
