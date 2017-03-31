Welcome to the StormOnClouderaVM wiki!
This page explains steps on how to install Storm on Cloudera VM. 

Setup requirements:
* Cloudera VM v5.8.0
* Apache Storm v1.1 (Download link: http://storm.apache.org/downloads.html)

***

Steps for installing Storm:
* Create folder /opt/storm
* Move and untar apache-storm-1.1.0(1).tar.gz into /opt/storm
* Open 3 different terminal windows at /opt/storm:

     + Launch nimbus:     ./storm nimbus
     + Launch supervisor: ./storm supervisor
     + Launch storm UI server: ./storm ui
* Open browser and enter below URL to see Storm UI:
     + http://localhost:8080
       This will show cluster summary along with Nimbus configuration.

With above steps Storm is up and running on Cloudera VM.

***

Now its time to test it... 
* Create _StormTest_ folder
* Checkout Storm source code. No need to build the entire code. 
    + `git clone https://github.com/apache/storm.git`
* Navigate to StormTest/apache-storm-x.x.0/examples/storm-starter
* Issue below commands to build storm-starter example:
    + mvn package
* Submit topology by adding storm-started-*.jar file to the storm cluster:
    + `./storm jar StormTest/apache-storm-x.x.0/examples/storm-starter/target/storm-starter-*.jar org.apache.storm.starter.ExclamationTopology -local`
* Run the test
    + mvn test
* Following test results should be seen:

- - - - - - - - - - - - - - - - - - - - - - - - - - - - 
T E S T S
- - - - - - - - - - - - - - - - - - - - - - - - - - - - 
Running TestSuite
Tests run: 226, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 3.374 sec - in TestSuite

Results :

Tests run: 226, Failures: 0, Errors: 0, Skipped: 0




***
Other useful links:

http://www.thecloudavenue.com/2013/11/InstallingAndConfiguringStormOnUbuntu.html

https://github.com/apache/storm/tree/master/examples/storm-starter



 