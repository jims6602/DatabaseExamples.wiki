# B.1 Toad Data Modeler   
Toad Data Modeler Guide    
by John jims6602   
January 13, 2019   
 
1       | CONTENTS   
--------| --------------------------------------------------------------------------------
2	|Introduction	  
3	|Setting up Project  	
3.1	|How to create a project   	
4	|Building the model	  
4.1.1	|How to create a model   	
4.1.2	|Adding an Entities   	
4.1.3	|Add Foreign Key	   
5	|Exporting and Importing Files	   
6	|Grouping entity together   	
7	|Generating DDL Script	  

[Toad Data Modeler Download](https://www.quest.com/products/toad-data-modeler/)

# 2 INTRODUCTION   
 
Easily create high-quality data models. Toad Data Modeler enables you to rapidly deploy accurate changes to data structures across more than 20 different platforms. It allows you to construct logical and physical data models, compare and synchronize models, quickly generate complex SQL/DDL, create and modify scripts, as well as reverse and forward engineer both databases and data warehouse systems. Toad's data modeling software simplifies database design, maintenance, and documentation.     

# 3	SETTING UP PROJECT   
## 3.1	How to create a project   

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Add%20Category%20Name.png" 
alt="Creating a New Project" 
height="150px"/>  
 
A project is a container that holds all of your physical elements like entities, relationships, and views.  When you create a new model, then you’ll see the Physical Model Explorer appear at the vertical left-hand-side of this tool.     
 
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Assign%20project%20name.png" 
alt="Assign Project Name" 
height="150px"/>  
  
When creating a new project, you will have to specify the project name, the path to the project and project settings.  In the project path, you’ll notice part of the path I have a “standard insulation 2” this is because I initially installed the wrong version of TDM and had to reinstall the software.  The freeware version of TDM is 6.5.5.   
 
```
C:\Users\john_\Documents\Toad Data Modeler\Standard Installation 2\Projects\  
```   

# 4 BUILDING THE MODEL 

4.1.1 How to create a model

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Creating%20new%20model.png" 
alt="Creating a New Model" 
height="150px"/>  

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Assigning%20model%20name%20and%20database%20type.png" 
alt="Assigning a model name and database type" 
height="150px"/> 

4.1.2	Adding an Entities  
 
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Adding%20Entity.png" 
alt="Adding Entity" 
height="150px"/> 


Right click on the Entities Folder in the Physical Model Explorer to select the add entity option.

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Empty%20entity.png" 
alt="Empty entity" 
height="150px"/>  


An empty entity will appear in your workspace.  You have to double click the entity to open the Entity Property dialog box so you can assign the entity a name and add attributes.          
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Assign%20Entity%20Properties.png" 
alt="Assign Entity Properties" 
height="150px"/>  


I typed in the Caption Box to assign “Word” as the name of this entity. Then clicked on the Attribute Tab to show the Attribute Table. Just click on the Add Button at the bottom of the dialog box to add an entity to the Entity Table. 
 
<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Changing%20attributes.png" 
alt="Changing attributes" 
height="150px"/> 


Just single click on the Attribute Row in the table you want a change that row.

 <img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Double%20click%20open%20Attribute%20Properties.png"
alt="Double click open Attribute Properties" 
height="150px"/> 


You can double click on the Attribute Row to open up the Attribute Properties Dialog Box to set this row is the Primary Key.

4.1.3	Add Foreign Key

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Identifying%20Relationship.png" 
alt="Identifying Relationship" 
height="150px"/>  


Pick the relationship between the two entities.  Click on one entity then click on the other entity which you what makes the relationship.   
  
Relationship strength is derived on how the primary key of a related entity is defined. A weak, or non-identifying, a relationship exists if the primary key of the related entity does not contain a primary key component of the parent entity.  

A strong, or identifying, a relationship exists when the primary key of the related entity contains the primary key component of the parent entity. 

# 5 EXPORTING AND IMPORTING FILES  
To start exporting and importing files with Toad Data Modeler, you have to go to the main menu and select Files → Import or Files → Export to import and export files.   

# 6 GROUPING ENTITY TOGETHER   
To help organize you can put tables together into a category of tables and assigning them mutual color. I have taken any table containing data about the bank branch into one table group. This table category contains the employees who work at that branch and the hours the branch.  The other categories I used are ways the customer can provide interaction with the branch, customer information, and bank branch details. When I add a new table to this model, I will determine what table grouping the table data should go.     
 

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Add%20Category%20Name.png" 
alt="Add Category Name" 
height="150px"/> 

Then you need to select the color you want to assign to this table category.    

 <img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Name%20and%20Color%20the%20Category.png" 
alt="Name and Color the Category" 
height="150px"/> 

When having the Category Properties Dialog Box open, you can assign which table you want to put in this table category.  This option is under the objects tab.    

<img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Adding%20Objects%20to%20Category.png" 
alt="Adding Objects to Category" 
height="150px"/>  


# 7 GENERATING DDL SCRIPT 
DDL (Data Definition Language) is a language used by a database management system that allows users to define the database and specify data types, structures, and constraints on the data. Examples DDL statements are: CREATE TABLE, CREATE INDEX, ALTER, and DROP.  

From the main menu select Model → Generate DDL Script then click the Generate Button at the bottom of the window.    

 <img 
src="https://github.com/jims6602/ImageForWiki/blob/main/DatabaseExamples/Generating%20DDL%20Script.png" 
alt="Generating DDL Script" 
height="150px"/> 



