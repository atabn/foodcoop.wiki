### System Architecture

The application server is Glassfish.
The DBMS is Java DB (aka Apache Derby).

The web interface is implemented by using Java Server Faces (JSF) technology. Web pages are xhtml files containing JSF tags.

A general web page template is designed to give the website a consistent look and feel by using JSF ui:define and ui:composition tags. All web pages are structured around this template.This provides duplicating HTML and Javascript code on different pages over and over again.

Web pages are supported by 'JSF backed beans'. These beans are Java classes with 'sesssion scope' and provide all background code to handle user actions.

JSF backed beans don't access the database directly, instead they access Enterprise Java Beans (EJB) which handle all database access.

JPA is used for Object Relational Mapping (ORM). All major objects in the project are annotated as 'entities',  so JPA automatically handles database access via its entity manager.

### Data Model

  
  
  

![ER Diagram](https://github.com/atabn/foodcoop/blob/master/Diagrams/ER%20Diagram.png)

  
  
  



![Activity Diagram for Selling Items](https://github.com/atabn/foodcoop/blob/master/Diagrams/SellingActivityDiagram.png)