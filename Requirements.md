## 1. Introduction

### 1.1 Purpose

This document explains the software requirements of the automation system for Boun Food Cooperative. 

### 1.2 Product Scope

Boun Food Coop is a nonprofit organization that collects and sells regional nish food from various producers in Turkey. The cooperative is runned on a voluntary basis by its members who do the purchasing, stocking, packaging and selling of the goods.
The automation system keeps track all of the data of the cooperative and makes it accesible to its members and to some extent to the guests via the Web. The system provides a product catalog, producer pages, selling, inventory access, voluntary work management, announcements and statistics. E-commerce is out of the scope of this project, purchasing (and payment) will be done on site.

### 1.3 Operating Environment

This project will be developed as a web application using Java and Tomcat. MySql will be used as the DBMS.

### 1.4 Definitions

* **Non-members**: They can browse the products and the producer pages. They can purchase items on-site.
* **Members**: They can browse the products and the producer pages, comment and rate products, volunteer for any work, see the announcements, see the items they bought so far. Also some foods may be sold on a discount to members. Also if they are granted the corresponding permissions from the admins, they can sell items, change inventory levels, define new producers, define new items.
* **Admin**: Admins can approve memberships, dismiss any misbehaving members from the cooperative. They can also grant some members permission to sell, change inventory levels, define new producers, define new items. 
* **Visitor**: Any person (member, or non-member) that visits the website of the cooperative.

## 2. Requirements

### 2.1 Registration/Membership

* Req 2.1.1: Non-members shall be able to register to become a member. E-mail address shall be used as username.
* Req 2.1.2: Membership shall become valid only after an admin approves the membership.
* Req 2.1.3: Members will login to the system by providing their user name and password. 
* Req 2.1.4: Members shall be able to create a profile page where they can display personal information.
* Req 2.1.5: Members shall be able to hide some parts of their profile for public access.
* Req 2.1.6: Non-members shall be able to see the products, producers and announcements. Other functionality shall be restricted to members only.

### 2.2 Products
* Req 2.2.1: The system shall be provide a product catalog where the user can see the list of products offered by the cooperative.
* Req 2.2.2: The product catalog shall provide filtering of products by their category.
* Req 2.2.3: The product catalog shall provide search facility.
* Req 2.2.4: For each product, there shall be a page that includes a description of the product, a photo, information about its producer and how it is produced, its category, price and stock information, and ratings and comments made by members.
* Req 2.2.5: Members shall be able to make comments about products.
* Req 2.2.6: Members shall be able to rate products they have purchased.
* Req 2.2.7: Members who are granted special permission by an admin shall be able to define new products.

### 2.3 Producers 
* Req 2.3.1: For each producer there shall be a page that includes a description and some photos of the producer.
* Req 2.3.2: Members who are granted special permission by an admin shall be able to define new producers.

### 2.4 Shopping
* Req 2.4.1: Members shall be able to create a dummy shopping cart just to calculate the total price of the products they plan to buy later on the shop.
* Req 2.4.2: Members who are granted special permission by an admin shall be able to create a shopping session to sell items to a customer. 
* Req 2.4.3: The seller shall start the shopping session either by entering the member id of the customer, or alternatively he can start an anonymous shopping session for a non-member. 
* Req 2.4.4: The shopping session (shopping cart) contains a list of products, where each product has a weight/quantity so that the total price can be computed.
* Req 2.4.5: The seller can remove items from the shopping session.
* Req 2.4.6: When the shopping session is committed, the system shall deduct the purchased quantities from the stock.
* Req 2.4.7: The system shall be able to offer a discount to members.
* Req 2.4.8: A member shall be able to see all his past purchasing history.

### 2.5 Inventory
* Req 2.5.1: Members who are granted special permission by an admin shall be able to add/remove items to stock.
* Req 2.5.2: The system shall give a warning to the admins if the stock of an item falls below a specific threshold.

### 2.6 Announcements
* Req 2.6.1: All visitors shall be able to see the anouncements (messages).
* Req 2.6.2: Admins shall be able to create announcements about events, newly arrived products, discounts, etc....
* Req 2.6.3: Announcements shall have a validity interval. After the end of this interval they shall be automatically be removed by the system.

### 2.7 Voluntary Activities
* Req 2.7.1: Members shall be able to see the list of voluntary activities pending.
* Req 2.7.2: A voluntary activity shall include the following features: A description, number of people requested, start and end date, and deadline for application.
* Req 2.7.3: Members shall be able to apply to any activity they choose and later be informed by the system if they were selected.
* Req 2.7.4: Admins shall be able to define voluntary activities.
* Req 2.7.5: Admins shall be able to select suitable applicants for any voluntary work among the candidates. 

### 2.8 Statistics
* Req 2.8.1: The system shall be able to create reports/graphs of sales of various products/product categories/producers over a user defined time range.
* Req 2.8.2: The graphs and reports shall only be accessible by the members.
