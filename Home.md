Welcome to the demoWebApplication wiki!
GO to https://start.spring.io/
and create spring boot application skeleton
Prerequisite is to have local maven setup and JAVA_HOME path set properly.
If incorrect you might get few error while bringing up the spring boot application.
All such errors are due to trivial errors and can be easily resolved.

Before starting set up Cassandra DB in local using Docker.
Install docker first
Open terminal
Run ->
docker pull cassandra
Above will pull latest cassandra image
now run it using 
docker run -d --name cassandra-node -p 9042:9042 cassandra
Run -  docker ps for checking cassandra container health.
Run - curl -v "http://localhost:9042" or telnet to check service is up on mentioned port 9042
DO configurations or code as mentioned and run the spring boot app.

If you face error something like - 'No Node available*'

Run below command on terminal to enter container
docker exec -it cassandra-node bash
the run
cqlsh
It will take you to cassandra commandline, just like sql commandline.
Here you can run sql commnds to create table /drop table /alter table or insert data
But we are here to fix the 'No Node available ' issue
Run - 'nodetool status' command after entering cqlsh. It will prompt like below
_root@156f5214532c:/# nodetool status_
_Datacenter: datacenter1_
_=======================_
_Status=Up/Down_
_|/ State=Normal/Leaving/Joining/Moving_
_--  Address     Load        Tokens  Owns (effective)  Host ID                               Rack _

WE have to see what value of Datacenter is here and put same in out config property 'spring.data.cassandra.local-datacenter'
 You can now start playing with crud operations.
Checkout below links for data types in cassandra and its equivalent java datatype
https://cassandra.apache.org/doc/latest/cassandra/cql/types.html
https://docs.datastax.com/en/developer/java-driver/3.1/manual/#cql-to-java-type-mapping
