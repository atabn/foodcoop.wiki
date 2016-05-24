## Software Delivery Document for FoodCoop v1.0


### 1. Introduction:

This document provides a general overview about v1.0 release of FoodCoop. 
Platform requirements, installation and deployment instructions, implemented and missing features are described in detail  by giving references to Requirements document.

### 2. Environment:

FoodCoop is a web application developed with Java EE-7 technology. Oracle’s Glassfish is the chosen application server, and Java DB (aka Apache Derby) is the DBMS. Java DB is already included in JDK and also on Glassfish, so no special installation or configuration is necessary.
Development was initiated on a 64 bit Windows machine, then late phases of the development were done on 32 bit Ubuntu Linux. Deployment and final testing are done on Amazon 64 bit Linux.

### 3. Dependencies

No 3rd party libraries or toolkits are used in this project.

The visual design of the web pages is heavily inspired by a sample application (Duke’s Forest) included in Oracle’s Glassfish tutorial. The code for uploading images is also copied from that application.

Database access is achieved by using Java Persistence API (JPA) which is a standard Glassfish component implemented by EclipseLink.

For presentation layer, Java Server Faces (JSF) technology was used.

### 4.	Deployment

The application is deployed on Amazon 64 bit Linux server. There is no strict dependency on Linux distribution, so any Linux version could be used theoretically.

As no 3rd party libraries are used, deployment has been very straightforward. The following steps are necessary for deployment on Linux OS:

* Download JDK from Oracle website and extract it to any folder.
* Download Java EE 7 SDK (Glassfish is included) from Oracle website and extract to any folder.
* Set the correct JDK path in glassfish/config/asenv.conf file.
* Allow TCP port 8080 for incoming traffic.
* To start Glassfish, the following commands are necessary:  
	`asadmin start-database`  
	`asadmin start-domain –verbose`  

Add these commands to a script in /etc/init.d folder, so Glassfish will be started immediately after boot.
Type the following command to deploy the application (war file) on Glasfish:
asadmin deploy foodcoop.war

### 5. Features

The following requirements are satisfied in this release:
* Req 2.1.1: Non-members shall be able to register to become a member. E-mail address shall be used as username.
* Req 2.1.2: Membership shall become valid only after an admin approves the membership.
* Req 2.1.3: Members will login to the system by providing their user name and password.
* Req 2.1.6: Non-members shall be able to see the products, producers and announcements. Other functionality shall be restricted to members only.
* Req 2.2.1: The system shall provide a product catalog where the user can see the list of products offered by the cooperative.
* Req 2.2.2: The product catalog shall provide filtering of products by their category.
* Req 2.2.6: Members shall be able to rate products they have purchased.
* Req 2.2.7: Members who are granted special permission by an admin shall be able to define new products.
* Req 2.3.2: Members who are granted special permission by an admin shall be able to define new producers.
* Req 2.4.2: Members who are granted special permission by an admin shall be able to create a shopping session to sell items to a customer.
* Req 2.4.3: The seller shall start the shopping session either by entering the member id of the customer, or alternatively he can start an anonymous shopping session for a non-member.
* Req 2.4.4: The shopping session (shopping cart) contains a list of products, where each product has a weight/quantity so that the total price can be computed.
* Req 2.4.5: The seller can remove items from the shopping session.
* Req 2.4.6: When the shopping session is committed, the system shall deduct the purchased quantities from the stock.
* Req 2.6.1: All visitors shall be able to see the anouncements (messages).
* Req 2.6.2: Admins shall be able to create announcements about events, newly arrived products, discounts, etc....
* Req 2.7.1: Members shall be able to see the list of voluntary activities pending.
* Req 2.7.2: A voluntary activity shall include the following features: A description, number of people requested, start and end date, and deadline for application. (Red parts excluded)
* Req 2.7.3: Members shall be able to apply to any activity they choose and later be informed by the system if they were selected. (Red parts excluded)
* Req 2.7.4: Admins shall be able to define voluntary activities.


### 6. Missing Features

The following requirements are not implemented in this release due to time constraints: 

* Req 2.1.4: Members shall be able to create a profile page where they can display personal information.
* Req 2.1.5: Members shall be able to hide some parts of their profile for public access.
* Req 2.2.3: The product catalog shall provide search facility.
* Req 2.2.4: For each product, there shall be a page that includes a description of the product, a photo, information about its producer and how it is produced, its category, price and stock information, and ratings and comments made by members.
* Req 2.2.5: Members shall be able to make comments about products.
* Req 2.3.1: For each producer there shall be a page that includes a description and some photos of the producer.
* Req 2.4.1: Members shall be able to create a dummy shopping cart just to calculate the total price of the products they plan to buy later on the shop.
* Req 2.4.7: The system shall be able to offer a discount to members.
* Req 2.4.8: A member shall be able to see all his past purchasing history.
* Req 2.5.2: The system shall give a warning to the admins if the stock of an item falls below a specific threshold.
* Req 2.6.3: Announcements shall have a validity interval. After the end of this interval they shall be automatically be removed by the system.
* Req 2.7.3: Members shall be able to apply to any activity they choose and later be informed by the system if they were selected.
* Req 2.7.5: Admins shall be able to select suitable applicants for any voluntary work among the candidates.
* Req 2.8.1: The system shall be able to create reports/graphs of sales of various products/product categories/producers over a user defined time range.
* Req 2.8.2: The graphs and reports shall only be accessible by the members.


### 7. Limitations

* Security is weak because authorisation and authentication routines are primitively hand coded. Instead, standard Java EE 7 security mechanisms should be used in later releases.
* When designing ‘entities’, performance is not taken into consideration. The performance of  the system will degrade badly when database size increases.
* It is not possible to delete producers.


### 8. Known Bugs

* The system shall not allow to buy fractional pieces of products. (For example currently the user can buy 0.3 eggs.)
* Unauthorized users can access restricted web pages by typing their address directly on browser window.
