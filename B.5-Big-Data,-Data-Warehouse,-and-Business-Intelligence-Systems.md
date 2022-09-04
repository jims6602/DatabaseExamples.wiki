B.5 Big Data, Data Warehouse, and Business Intelligence Systems

# Topic 
* Understand the basic concepts of data warehouses and data marts
* Understand the basics concepts of the dimensional database
* Learn about business intelligence (BI) systems 
* Understand the basic concepts of data mining.
* Learn about Big Data, the NoSQL movement, structured storage, and the MapReduce process.

# Why study these topics?    
Why study Big Data, Data Warehouse, and Business Intelligence Systems so essential? These topics help managers make decisions that support business actions. I argue that manager should not rely on their intuition when making crucial managerial decisions, but rather should rely on data.  If you look at the miles per gallon illusion, you will see how people’s mathematics intuition is commonly incorrect.  
 

### What is the Miles Per Gallon (MPG) Illusion?
Test your understanding of fuel efficiency with this interactive quiz.

The Problem with MPG

What is the problem with MPG? Consider a decision between two cars--a current vehicle and a new vehicle that is more efficient. Which improvement will save the most gas over 10,000 miles?

A) An improvement from 10 to 11 MPG
B) An improvement from 16.5 to 20 MPG
C) An improvement from 33 to 50 MPG

Surprisingly, all save about the same amount of gas over 10,000 miles: About 100 gallons.

The way to calculate the amount of gas used is to divide the distance by MPG. A quick check of the numbers above will confirm the following gas usage over 10,000 miles:

10 MPG = 1000 gallons
11 MPG = 900 gallons
16.5 MPG = 600 gallons
20 MPG = 500 gallons
33 MPG = 300 gallons
50 MPG = 200 gallons

We want to emphasize that a higher MPG car is always more efficient than a lower MPG car for a given distance. We are not saying that a car that gets 11 MPG is somehow better than a car that gets 50 MPG -- to the contrary, we encourage all drivers to buy the most efficient vehicle they can. What we are saying is that MPG can be confusing when thinking about the benefits of improving MPG. The bottom line is that equal increases in MPG are not equal in gas savings.

As the examples above shows, small MPG improvements on inefficient cars can save a lot of gas. _**Of course, most people look at an improvement from 10 to 11, or 16 to 20, and think, why bother?**_ But replacing an inefficient car with a car that is more efficient -- even by just a few miles per gallon -- is valuable in both gas savings and greenhouse gas reductions. Every 100 gallons saved reduces carbon dioxide emissions by 1 ton. 

# Business Intelligence (BI) Systems  
BI systems are information systems that assist managers analysis current and past activities and help predict futures events. These systems help managers capitalize on company data. BI systems do not directly support operational activities, such as the recording and processing of orders.  Recording and processing activities are supported by transaction processing systems. 

We can categories BI systems into two groups Reporting and Data Mining Application. Reporting systems that sort, filter group, and make elementary calculations on operations data. Data Mining Application that performs sophisticated analyses and on data; analyses that usually involve complex statistical and mathematical processing.

 <img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.5.1_relaionships_between_BI_and_oper.png" 
alt="Relaionships Between BI and_operations" 
height="300px"/>   

# Data Warehouse (DWs)

In computing, a data warehouse (DW or DWH), also known as an enterprise data warehouse (EDW), is a system used for reporting and data analysis and is considered a core component of business intelligence. DWs are central repositories of integrated data from one or more disparate sources. They store current and historical data in one single place that are used for creating analytical reports for workers throughout the enterprise.

The typical extract, transform, load (ETL)-based data warehouse uses staging, data integration, and access layers to house its key functions.

Microsoft Azures and Amazon Web Service are the two most common vendors. 

## Dimensional Databases
A non-normalized database structure for data warehouses. Used to track historical data with data or time dimension. 

# Data Mart   
A data mart is a structure/access pattern specific to data warehouse environments, used to retrieve client-facing data. The data mart is a subset of the data warehouse and is usually oriented to a specific business line or team. Whereas data warehouses have an enterprise-wide depth, the information in data marts pertains to a single department.     

# Big Data 
Big Data refers to the rapidly expanding amount of data being stored and used by organizations. Big data presents many challenges of capturing, maintenance, search, transfer, and analyzing data.  

### MongoDB  
NoSQL like MongoDB is a movement toward using non-relational databases. 

A collection is a group of MongoDB documents. It is the equivalent of an RDBMS table. A collection exists within a single database. Collections do not enforce a schema. Documents within a collection can have different fields. Typically, all documents in a collection are of similar or related purpose.

A document is a set of key-value pairs. Documents have a dynamic schema. Dynamic schema means that documents in the same collection do not need to have the same set of fields or structure, and common fields in a collection's documents may hold different types of data.

### MapReduce Process 
MapReduce is a programming model that relies on parallelization to perform data processing on a huge data set.  Conceptually MapReduce involves two types of nodes a main/ and worker nodes. The main/ node divides the problem into a series of sub-problems, which are then assigned to and carried out by the worker nodes. After completing their assigned tasks, the worker node passes their results back to the main/ node. The main/ node then processes these results in order to produce the final answer to the processing problem.

### Apache Hadoop
Apache Hadoop is a collection of open-source software utilities that facilitate using a network of many computers to solve problems involving massive amounts of data and computation. It provides a software framework for distributed storage and processing of big data using the MapReduce programming model. Originally designed for computer clusters built from commodity hardware—still the common use—it has also found use on clusters of higher-end hardware.[4][5] All the modules in Hadoop are designed with a fundamental assumption that hardware failures are common occurrences and should be automatically handled by the framework.

### Hadoop additional software packages   
* Apache Pig - The language for this platform is called Pig Latin. Apache Pig is an abstraction over MapReduce. It is a tool/platform which is used to analyze larger sets of data representing them as data flows. 
* Apache Hive - is a popular data warehouse software that enables you to easily and quickly write SQL-like queries to efficiently extract data from Apache Hadoop.
* Apache HBase - is a distributed column-oriented database built on top of the Hadoop file system. It is an open-source project and is horizontally scalable. HBase is a data model that is similar to Google’s big table designed to provide quick random access to huge amounts of structured data. It leverages the fault tolerance provided by the Hadoop File System (HDFS).
* Apache Phoenix - is a SQL layer on top of HBase to support the most common SQL-like operations such as CREATE TABLE, SELECT, UPSERT, DELETE, etc. 
* Apache Spark - is a lightning-fast cluster computing designed for fast computation. It was built on top of Hadoop MapReduce and it extends the MapReduce model to efficiently use more types of computations which includes Interactive Queries and Stream Processing.
* Apache ZooKeeper - is a centralized service for maintaining configuration information, naming, providing distributed synchronization, and providing group services. All of these kinds of services are used in some form or another by distributed applications. Each time they are implemented there is a lot of work that goes into fixing the bugs and race conditions that are inevitable. Because of the difficulty of implementing these kinds of services, applications initially usually skimp on them, which make them brittle in the presence of change and difficult to manage. Even when done correctly, different implementations of these services lead to management complexity when the applications are deployed.
* Cloudera Impala - is a MPP (Massive Parallel Processing) SQL query engine for processing huge volumes of data that is stored in Hadoop cluster. It is an open source software which is written in C++ and Java. It provides high performance and low latency compared to other SQL engines for Hadoop.
* Apache Flume - is a tool/service/data ingestion mechanism for collecting aggregating and transporting large amounts of streaming data such as log files, events (etc...) from various sources to a centralized data store. Flume is a highly reliable, distributed, and configurable tool. It is principally designed to copy streaming data (log data) from various web servers to HDFS.
* Apache Sqoop - is a tool designed to transfer data between Hadoop and relational database servers. It is used to import data from relational databases such as MySQL, Oracle to Hadoop HDFS, and export from Hadoop file system to relational databases. It is provided by the Apache Software Foundation.  
* Apache Oozie - is a scheduler system to run and manage Hadoop jobs in a distributed environment. It allows combining multiple complex jobs to be run in a sequential order to achieve a bigger task. Within a sequence of the task, two or more jobs can also be programmed to run parallel to each other. One of the main advantages of Oozie is that it is tightly integrated with Hadoop stack supporting various Hadoop jobs like Hive, Pig, Sqoop as well as system-specific jobs like Java and Shell.
* Apache Storm - is a distributed real-time big data-processing system. Storm is designed to process vast amount of data in a fault-tolerant and horizontal scalable method. It is a streaming data framework that has the capability of highest ingestion rates. Though Storm is stateless, it manages distributed environment and cluster state via Apache ZooKeeper. It is simple and you can execute all kinds of manipulations on real-time data in parallel.

