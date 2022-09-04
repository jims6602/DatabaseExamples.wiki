# A.1 Definitions

### Terminology Synonyms         
* Table - File (rarely) - Relation   
* Row - Record - Tuple (rarely)
* Column - Field - Attribute  

## CRUD
The acronym CRUD refers to all of the major functions that are implemented in relational database applications which is create, read, update, and delete.

## CRUD  Rest RESTful ws, SQL, and HTTP   
### Structured Query Language (SQL)  

SQL is a domain-specific language used in programming and designed for managing data held in a relational database management system (RDBMS), or for stream processing in a relational data stream management system (RDSMS). It is particularly useful in handling structured data where there are relations between different entities/variables of the data. SQL offers two main advantages over older read/write APIs like ISAM or VSAM: first, it introduced the concept of accessing many records with one single command; and second, it eliminates the need to specify how to reach a record, e.g. with or without an index.   

### HyperTest Transfer Protocol (HTTP)     
HTTP is the underlying protocol used by the World Wide Web and this protocol defines how messages are formatted and transmitted, and what actions Web servers and browsers should take in response to various commands.  
   
### Representational State Transfer Web Services (RESTful ws)  
An architectural style called REST (Representational State Transfer) advocates that web applications should use HTTP as it was originally envisioned. Lookups should use GET requests. PUT, POST, and DELETE requests should be used for mutation, creation, and deletion respectively.       

REST proponents tend to favor URLs, such as      
```
http://myserver.com/catalog/item/1729
```
but the REST architecture does not require these "pretty URLs". A GET request with a parameter    
```
http://myserver.com/catalog?item=1729
```
is every bit as RESTful.        

Keep in mind that GET requests should never be used for updating information. For example, a GET request for adding an item to a cart       
```
http://myserver.com/addToCart?cart=314159&item=1729
```
would not be appropriate. GET requests should be idempotent. That is, issuing a request twice should be no different from issuing it once. That's what makes the requests cacheable. An "add to cart" request is not idempotent—issuing it twice adds two copies of the item to the cart. A POST request is clearly appropriate in this context. Thus, even a RESTful web application needs its share of POST requests.
 
### Data Distribution Service (DDS)  
The Data Distribution Service for real-time systems (DDS) is an Object Management Group (OMG) machine-to-machine (sometimes called middleware or connectivity framework) standard that aims to enable scalable, real-time, dependable, high-performance and interoperable data exchanges using a publish–subscribe pattern. DDS addresses the needs of applications like air-traffic control, smart grid management, autonomous vehicles, robotics, transportation systems, power generation, medical devices, simulation and testing, aerospace and defense, and other applications that require real-time data exchange. A list of applications is listed in the Object Management Group Data Distribution Service portal.      
 
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.2.1_crud.PNG" 
alt="crud" 
height="150px"/>  

## Entity    
An entity represents one theme, topic, or business concept. In the entity-relationship model, entities are restricted to things that can be using a single table. 

## Relation   
A relation is a two-dimensional table that has a specific characteristic like rows and columns.

## Characteristics of Relation      
* Rows contain data about an instance of an entity   
* Columns contain data about attributes of the entity   
* Cells of table hold a single value    
* All values in a column are of the same kind ( data type )  
* Each column has a unique name  
* The order of the columns in unimportant    
* No two rows can be identical  

## Referential Integrity Constraints      
Referential Integrity Constraints ensure that the values of the column in one table are valid based on the values in another table. For example, if a 5 was entered as a CustomerID in the PROJECT table, a Customer having a CustomerID value of 5 must exist in the CUSTOMER table.   

## Cardinality    
Cardinality also sometimes refers to the relationships between tables. Cardinality between tables can be one-to-one, many-to-one or many-to-many. An example is a relationship between students and teacher tables. Let's say every student has exactly one teacher, and teachers can have many students but must have at least one student. So number students the teacher can have is one too many students. And the number teachers the students can have in one and only one.   

In this example the data would take this form.       
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.1_cardinality_exmple_tables.png" 
alt="cardinality_exmple_of_table" 
height="150px"/>  

Find the minimum and maximun numbers of columns for each table.   
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.2_cardinality_determine.PNG" 
alt="cardinality_determine" 
height="150px"/>  
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.3_cardinality_drawing_relationship.PNG" 
alt="cardinality_drawing_relationship" 
height="150px"/>  

Drawing Crow Notation    
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.4_cardinality_crow.PNG" 
alt="cardinality_crow" 
height="150px"/>  

### Crow's Foot Notation      
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.9_crow_foot.PNG" 
alt="cardinality_crow" 
height="200px"/>  

## Database Keys      
### Unique Key   
The data value is unique for each row.   
1) Candidate Key - A candidate key is called "candidate" because it has the potential to become the primary key
2) Composited Key - A composite key is a that is composed of two or more attribute. 
3) Primary Key - A primary key is the main key in the table.
4) Surrogate Key -  A surrogate key numeric value that is added to a table to serve as the primary key. The surrogate key has no meaning to the users and usually hidden on forms, queries, and reports. A surrogate key is often used in place a composite primary key.
 
### Nonunique Key     
Nonunique Key the data value may be shared among several rows. Nonunique Key is used to categorize rows into groups. For example, if you have EMPLOYEE table with four columns EmployeeID, Name, PhoneNumber, and DepartmentID. The Department would appear in many rows. The rows with the same value would be grouped together.  
1) Foreign Key - The foreign key is a primary key from one table that is placed into another table.

 
### Null Value 
In databases, a common issue is what value or placeholder do you use to represent missing values.
Problems with Null is often is ambiguous. If there are many null values in the table could mean that the column is not appropriate for that table. 
   
### Functional Dependency  
A relationship between attributes in which one attribute determines the value of another attribute in the same table. Example the price of one cookie can by determine the price of a box of cookies. So take the price of cookie times the quality of box of cookie equals the price of the box of cookies. The price of the box of cookies would not be stored in the database.

### Anomalies
Anomalies are an inconvenient or error-prone situation arising when we process the tables.   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.5%20Anomalies.PNG" 
alt="Anomalies" 
height="200px"/> 

1) Update Anomalies   
An Update Anomaly exists when one or more instances of duplicated data are updated, but not all. For example, consider Jones moving address - you need to update all instances of Jones's address.   

2) Delete Anomalies    
A Delete Anomaly exists when certain attributes are lost because of the deletion of other attributes. For example, consider what happens if Student S30 is the last student to leave the course - All information about the course is lost.  

3) Insert Anomalies    
An Insert Anomaly occurs when certain attributes cannot be inserted into the database without the presence of other attributes. For example, this is the converse of delete anomaly - we can't add a new course unless we have at least one student enrolled on the course.

### Well-Formed databases
With well-formed database will not have the deletion, update, or insertion anomalies. 

### Transitive dependency   
If (A → B) and (B → C) then (A → C) is called transitive dependency.

### Spurious Relationship      
A spurious relationship is commonly used in statistics and in particular in experimental research techniques, both of which attempt to understand and predict direct causal relationships (X → Y)     

### Tuple
Most of the answers here are on the right track. However, a row is not a tuple. Tuples are unordered sets of known values with names. Thus, the following tuples are the same thing (I'm using an imaginary tuple syntax since a relational tuple is largely a theoretical construct):    

```
(x=1, y=2, z=3)
(z=3, y=2, x=1)
(y=2, z=3, x=1)
```
...assuming of course that x, y, and z are all integers. Also note that there is no such thing as a "duplicate" tuple. Thus, not only are the above equal, they're the same thing. Lastly, tuples can only contain known values (thus, no nulls). 

### Normalization   
Normalization is the process of minimizing redundancy from a relation or set of relations. Redundancy in relation may cause insertion, deletion and updation anomalies. So, it helps to minimize the redundancy in relations. Normal forms are used to eliminate or reduce redundancy in database tables.   

1) First Normal Form  (1FN)   
If a relation contains the composite or multi-valued attribute, it violates first normal form or relation is in first normal form if it does not contain any composite or multi-valued attribute. A relation is in first normal form if every attribute in that relation is singled valued attribute.    

2) Second Normal Form  (2FN)     
To be in second normal form, a relation must be in first normal form and relation must not contain any partial dependency. A relation is in 2NF iff it has No Partial Dependency, i.e., no non-prime attribute (attributes which are not part of any candidate key) is dependent on any proper subset of any candidate key of the table.    

3) Third Normal Form  (3FN)       
A relation is in third normal form if there is no transitive dependency for non-prime attributes is it is in second normal form.    

4) Fourth Normal Norm (4NF)   
Fourth normal form (4NF) is a level of database normalization where there are no non-trivial multivalued dependencies other than a candidate key. It builds on the first three normal forms (1NF, 2NF and 3NF) and the Boyce-Codd Normal Form (BCNF). It states that, in addition to a database meeting the requirements of BCNF, it must not contain more than one multivalued dependency.

Example – Consider the database table of a class which has two relations R1 contains student ID(SID) and student name (SNAME) and R2 contains course id(CID) and course name (CNAME).     

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.6_example_4FN.PNG" 
alt="example_4FN" 
height="250px"/>  


When their cross product is done it resulted in multivalued dependencies:     

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.7_multivalued.PNG" 
alt="multivalued" 
height="200px"/> 

5) Fifth Normal Form / Projected Normal Form (5NF)    
A relation R is in 5NF if and only if every join dependency in R is implied by the candidate keys of R. A relation decomposed into two relations must have loss-less join Property, which ensures that no spurious or extra tuples are generated, when relations are reunited through a natural join.
  
6) Sixth Normal Form / Proposed (6NF)     
6th Normal Form is not standardized, yet however, it is being discussed by database experts for some time. Hopefully, we would have a clear & standardized definition for 6th Normal Form in the near future...  

### ID Dependent (strong entity)   
A strong entity is complete by itself and is not dependent on any other entity type. It possess a primary key which describes each instance in the strong entity set uniquely. That means any element in the strong entity set can be uniquely identified.     

### Non-ID Dependent (weak entity)      
In a relational database, a weak entity is an entity that cannot be uniquely identified by its attributes alone; therefore, it must use a foreign key in conjunction with its attributes to create a primary key. The foreign key is typically a primary key of an entity it is related to.    

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.8_id_dependent.png" 
alt="Non-Id Dependent and Id Dependent" 
height="350px"/> 


###  Supertype and Subtype Entities 
A supertype is a generic entity type that has a relationship with one or more subtypes.

A subtype is a sub-grouping of the entities in an entity type that is meaningful to the organization and that shares common attributes or relationships distinct from other subgroups.

* Subtypes inherit all supertype attributes
* Subtypes have attributes that are different from other subtypes

Create separate tables for the supertype and all subtype entities for the following reasons:

* Data integrity enforced at the database level. (using NOT NULL column constraints)
* Relationships can be accurately modeled and enforced including those which apply to only one subtype
* Physical model closely resembles the logical data model.
* It is easier to correlate the logical data model with the physical data model and support the logical data model enhancements and changes.
* Physical data model reflects true business rules (for example, if there are some attributes or relationships mandatory for only one subtype.)

### Recursive Relationships   
A relationship between two entities of similar entity type is called a recursive relationship. Here the same entity type participates more than once in a relationship type with a different role for each instance. In other words, a relationship has always been between occurrences in two different entities. However, it is possible for the same entity to participate in the relationship. This is termed a recursive relationship.

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.10_recursive_relationships.png" 
alt="recursive_relationships" 
height="200px"/> 

#### Example
Let us suppose that we have an employee table. A manager supervises a subordinate. Every employee can have a supervisor except the CEO and there can be at most one boss for each employee. One employee may be the boss of more than one employee. Let’s suppose that REPORTS_TO is a recursive relationship on the Employee entity type where each Employee plays two roles

* Supervisor
* Subordinate

Supervisor and Subordinate are called “Role Names”. Here the degree of the REPORTS_TO relationship is 2 i.e. a binary relationship.

* The minimum cardinality of Supervisor entity is ZERO since the lowest level employee may not be a manager for anyone.   
* The maximum cardinality of Supervisor entity is N since an employee can manage many employees.   
* Similarly the Subordinate entity has a minimum cardinality of ZERO to account for the case where CEO can never be a subordinate.    
* It maximum cardinality is ONE since a subordinate employee can have at most one supervisor.   

 <img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/A.1.1.10_recursive_relationships_example.png" 
alt="recursive_relationships example" 
height="300px"/>    

## Database Index   
A database index is a data structure that improves the speed of data retrieval operations on a database table at the cost of additional writes and storage space to maintain the index data structure. Indexes are used to quickly locate data without having to search every row in a database table every time a database table is accessed. Indexes can be created using one or more columns of a database table, providing the basis for both rapid random lookups and efficient access of ordered records.      








